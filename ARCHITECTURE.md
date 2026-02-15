# Prop AMM Challenge — Architecture

## Directory Structure

```
prop-amm-challenge/
├── Cargo.toml                    # Workspace root
├── README.md
│
├── crates/
│   ├── shared/                   # Common types, config, instruction encoding
│   │   └── src/
│   │       ├── config.rs         #   SimulationConfig & hyperparameter variance
│   │       ├── instruction.rs    #   Binary encode/decode for swap instructions
│   │       ├── normalizer.rs     #   Benchmark constant-product AMM (30-80 bps)
│   │       ├── nano.rs           #   f64 <-> u64 (1e9 scale) conversions
│   │       └── result.rs         #   SimResult { seed, submission_edge }
│   │
│   ├── executor/                 # Program execution backends
│   │   └── src/
│   │       ├── loader.rs         #   ELF/BPF binary loader (solana_rbpf)
│   │       ├── native.rs         #   Native dynamic library executor
│   │       ├── vm.rs             #   RBPF virtual machine runtime
│   │       └── syscalls.rs       #   Solana syscall handlers
│   │
│   ├── sim/                      # Simulation engine & market agents
│   │   └── src/
│   │       ├── engine.rs         #   Main simulation loop (10k steps/sim)
│   │       ├── amm.rs            #   BpfAmm: dual-mode AMM abstraction
│   │       ├── price_process.rs  #   Geometric Brownian Motion fair price
│   │       ├── retail.rs         #   Retail order generator (Poisson/LogNormal)
│   │       ├── arbitrageur.rs    #   Arb bot (golden-section search)
│   │       ├── router.rs         #   Order router (split between pools)
│   │       └── curve_checks.rs   #   Monotonicity & concavity validation
│   │
│   ├── cli/                      # Command-line interface
│   │   └── src/
│   │       ├── main.rs           #   Entry point: build | validate | run
│   │       └── commands/
│   │           ├── build.rs      #     Compile native & BPF targets
│   │           ├── compile.rs    #     Source sanitization & cargo setup
│   │           ├── run.rs        #     Batch execution (1000 sims, 8 threads)
│   │           └── validate.rs   #     Parity, monotonicity, concavity checks
│   │
│   └── submission-sdk/           # Lightweight helpers for user programs
│       └── src/lib.rs            #   Return data & storage utilities
│
└── programs/
    ├── starter/src/lib.rs        # Template: constant-product AMM (500 bps)
    └── normalizer/src/lib.rs     # Benchmark: constant-product AMM (30 bps)
```

## System Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           CLI  (crates/cli)                              │
│                                                                          │
│    ┌────────────┐      ┌──────────────┐      ┌────────────────────┐     │
│    │   build    │      │   validate   │      │       run          │     │
│    │            │      │              │      │  (1000 sims × 8t)  │     │
│    └─────┬──────┘      └──────┬───────┘      └─────────┬──────────┘     │
└──────────┼─────────────────────┼────────────────────────┼────────────────┘
           │                     │                        │
           v                     v                        v
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────────┐
│    Compiler      │  │    Validator     │  │     Simulation Engine        │
│  (compile.rs)    │  │ (curve_checks)   │  │       (crates/sim)           │
│                  │  │                  │  │                              │
│  Source → .so    │  │  • Monotonicity  │  │  Per simulation (10k steps): │
│  (native + BPF)  │  │  • Concavity    │  │                              │
└──────────────────┘  │  • BPF parity   │  │  ┌────────────────────────┐  │
                      └──────────────────┘  │  │ 1. GBM Price Process   │  │
                                            │  │    S(t+1) = S(t)·e^Z   │  │
                                            │  ├────────────────────────┤  │
                                            │  │ 2. Arbitrageur         │  │
                                            │  │    golden-section →    │  │
                                            │  │    optimal arb size    │  │
                                            │  ├────────────────────────┤  │
                                            │  │ 3. Retail Orders       │  │
                                            │  │    Poisson count ×     │  │
                                            │  │    LogNormal size      │  │
                                            │  ├────────────────────────┤  │
                                            │  │ 4. Order Router        │  │
                                            │  │    golden-section →    │  │
                                            │  │    split across pools  │  │
                                            │  ├────────────────────────┤  │
                                            │  │ 5. Edge Accumulation   │  │
                                            │  │    Σ (value vs fair)   │  │
                                            │  └────────────────────────┘  │
                                            └──────────────┬───────────────┘
                                                           │
                              ┌─────────────────────────────┤
                              │                             │
                              v                             v
                  ┌────────────────────┐      ┌────────────────────────┐
                  │   Submission AMM   │      │   Normalizer AMM       │
                  │   (user program)   │      │   (benchmark, 30-80bp) │
                  │                    │      │                        │
                  │  ┌──────────────┐  │      │  constant-product      │
                  │  │ compute_swap │  │      │  w/ sampled fee & liq  │
                  │  │ after_swap   │  │      └────────────────────────┘
                  │  │ 1024B store  │  │
                  │  └──────┬───────┘  │
                  └─────────┼──────────┘
                            │
                            v
                ┌──────────────────────┐
                │  Executor Backend    │
                │  (crates/executor)   │
                │                      │
                │  ┌────────────────┐  │
                │  │ Native  (~5s)  │  │
                │  │ libloading .so │  │
                │  ├────────────────┤  │
                │  │ BPF   (~15min) │  │
                │  │ solana_rbpf VM │  │
                │  └────────────────┘  │
                └──────────────────────┘
```

## Data Flow: One Simulation Step

```
                    Fair Price (GBM)
                          │
                          v
              ┌───────────────────────┐
              │     Arbitrageur       │
              │                       │
              │  quote submission AMM ─┼──► Is arb profitable (> 1¢)?
              │  golden-section search │         │
              └───────────┬───────────┘    no   │  yes
                          │◄────────────────────┘
                          │ execute arb trade
                          v
              ┌───────────────────────┐
              │   Retail Generator    │
              │                       │
              │  n ~ Poisson(λ)       │
              │  size ~ LogNormal(μ)  │
              │  dir ~ 50/50 buy/sell │
              └───────────┬───────────┘
                          │ for each retail order
                          v
              ┌───────────────────────┐
              │     Order Router      │
              │                       │
              │  quote both AMMs      │
              │  golden-section for   │     ┌──────────────┐
              │  optimal split α      ├────►│ Submission   │
              │                       │     │ Pool         │
              │  α → submission       │     └──────────────┘
              │  (1-α) → normalizer   │     ┌──────────────┐
              │                       ├────►│ Normalizer   │
              └───────────┬───────────┘     │ Pool         │
                          │                 └──────────────┘
                          v
              ┌───────────────────────┐
              │    Edge Calculation   │
              │                       │
              │  sell X: Δx·P - Δy    │
              │  buy  X: Δy - Δx·P    │
              │                       │
              │  submission_edge += Σ  │
              └───────────────────────┘
```

## Instruction Binary Protocol

```
Compute Swap (1049 bytes):
┌──────┬───────────────┬───────────┬───────────┬─────────────────┐
│ side │ input_amount  │ reserve_x │ reserve_y │  storage (r/o)  │
│ 1B   │    8B (u64)   │  8B (u64) │  8B (u64) │   1024B         │
└──────┴───────────────┴───────────┴───────────┴─────────────────┘

After Swap (1066 bytes):
┌─────┬──────┬──────────┬───────────┬───────────┬───────────┬──────┬──────────┐
│ tag │ side │  input   │  output   │ reserve_x │ reserve_y │ step │ storage  │
│ 1B  │  1B  │ 8B (u64) │ 8B (u64) │  8B (u64) │  8B (u64) │ 8B   │ 1024B rw │
└─────┴──────┴──────────┴───────────┴───────────┴───────────┴──────┴──────────┘

All amounts use nano-scale: 1.0 = 1_000_000_000 (1e9)
```

## Per-Simulation Randomized Parameters

```
┌─────────────────────┬──────────────────┬───────────────────────┐
│ Parameter           │ Range            │ Distribution          │
├─────────────────────┼──────────────────┼───────────────────────┤
│ GBM sigma           │ [0.01%, 0.70%]   │ Uniform               │
│ Retail arrival rate │ [0.4, 1.2]       │ Uniform               │
│ Retail mean size    │ [12, 28]         │ Uniform               │
│ Normalizer fee      │ [30, 80] bps     │ Uniform (integer)     │
│ Normalizer liq mult │ [0.4, 2.0]       │ Uniform               │
└─────────────────────┴──────────────────┴───────────────────────┘

Baseline: 100 X @ price 100 → 10,000 Y initial reserves
Seeds:    deterministic (PCG64), reproducible per sim
```
