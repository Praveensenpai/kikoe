# CODEBASE.md: kikoe Semantic Digest

> **Notice**: AI-optimized semantic index. Do not write narrative prose. Keep token density high.

## 1. System Topology & Data Flow
```text
Entrypoint ──> CLI/Parser ──> Domain Logic ──> Infra/IO
```

## 2. Global Constraints & Architecture Patterns
- **Primary Language**: Rust 2021 edition
- **Architectural Paradigm**: Role-based (domain/, infra/, api/cli/, tui/)
- **Hard Constraints**: <400 lines/file, <60 lines/fn, zero production unwrap(), 0 warnings.
- **Target Distribution**: Linux x86_64 standalone binary

## 3. Module & Interface Skeleton

### `src/cli/args.rs` (Role: cli, Lines: 66)
- **Responsibility**: Core cli logic in src/cli/args.rs
- **Imports**: use clap :: { Args , Parser , Subcommand } , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub struct Cli
  pub enum Commands
  pub struct DetectArgs
  pub struct InspectArgs
  ```

### `src/cli.rs` (Role: cli, Lines: 5)
- **Responsibility**: Core cli logic in src/cli.rs
- **Imports**: pub use args :: { Cli , Commands , DetectArgs , InspectArgs } 

### `src/domain/config.rs` (Role: domain, Lines: 30)
- **Responsibility**: Core domain logic in src/domain/config.rs
- **Imports**: use serde :: { Deserialize , Serialize } 
- **Types & Enums**:
  ```rust
  pub struct LidConfig
  ```

### `src/domain/models.rs` (Role: domain, Lines: 78)
- **Responsibility**: Core domain logic in src/domain/models.rs
- **Imports**: use serde :: { Deserialize , Serialize } 
- **Types & Enums**:
  ```rust
  pub struct StreamInfo
  pub struct AudioSample
  pub struct LanguageScore
  pub struct SlicePrediction
  pub struct LidResult
  ```

### `src/domain.rs` (Role: domain, Lines: 7)
- **Responsibility**: Core domain logic in src/domain.rs
- **Imports**: pub use config :: LidConfig , pub use models :: { AudioSample , LanguageScore , LidResult , SlicePrediction , StreamInfo } 

### `src/error.rs` (Role: general, Lines: 34)
- **Responsibility**: Core general logic in src/error.rs
- **Imports**: use thiserror :: Error 
- **Types & Enums**:
  ```rust
  pub enum KikoeError
  ```

### `src/infra/engine.rs` (Role: infra, Lines: 235)
- **Responsibility**: Core infra logic in src/infra/engine.rs
- **Imports**: use std :: collections :: HashMap , use std :: path :: { Path , PathBuf } , use std :: sync :: { LazyLock , Mutex } , use ort :: session :: Session , use ort :: value :: Tensor , use serde :: Deserialize , use crate :: domain :: { AudioSample , LanguageScore , SlicePrediction } , use crate :: error :: { KikoeError , Result } 
- **Types & Enums**:
  ```rust
  pub struct LanguageRegistry
  pub struct LidModelEngine
  ```
- **Public Functions & Signatures**:
  ```rust
  fn name_for_code (code : & str) -> String
  fn new () -> Result < Self >
  fn from_file < P : AsRef < Path > > (path : P) -> Result < Self >
  fn resolve_model_path () -> Result < PathBuf >
  fn predict_slice (& self , sample : & AudioSample) -> Result < SlicePrediction >
  ```

### `src/infra/probe.rs` (Role: infra, Lines: 112)
- **Responsibility**: Core infra logic in src/infra/probe.rs
- **Imports**: use std :: path :: Path , use std :: process :: Command , use serde_json :: Value , use crate :: domain :: StreamInfo , use crate :: error :: { KikoeError , Result } 
- **Types & Enums**:
  ```rust
  pub struct MediaProbe
  ```
- **Public Functions & Signatures**:
  ```rust
  fn probe_duration < P : AsRef < Path > > (path : P) -> Result < f64 >
  fn probe_audio_streams < P : AsRef < Path > > (path : P) -> Result < Vec < StreamInfo > >
  ```

### `src/infra/sampler.rs` (Role: infra, Lines: 83)
- **Responsibility**: Core infra logic in src/infra/sampler.rs
- **Imports**: use std :: path :: Path , use std :: process :: Command , use crate :: domain :: AudioSample , use crate :: error :: { KikoeError , Result } 
- **Types & Enums**:
  ```rust
  pub struct AudioSampler
  ```
- **Public Functions & Signatures**:
  ```rust
  fn extract_slice < P : AsRef < Path > > (path : P , audio_stream_idx : usize , timestamp_secs : f64 , duration_secs : f64 , silence_threshold_rms : f32 ,) -> Result < AudioSample >
  ```

### `src/infra.rs` (Role: infra, Lines: 9)
- **Responsibility**: Core infra logic in src/infra.rs
- **Imports**: pub use engine :: { LanguageRegistry , LidModelEngine } , pub use probe :: MediaProbe , pub use sampler :: AudioSampler 

### `src/lib.rs` (Role: general, Lines: 305)
- **Responsibility**: Core general logic in src/lib.rs
- **Imports**: use std :: collections :: HashMap , use std :: path :: Path , pub use domain :: { LanguageScore , LidConfig , LidResult , SlicePrediction , StreamInfo } , pub use error :: { KikoeError , Result } , pub use infra :: LanguageRegistry , use infra :: { AudioSampler , LidModelEngine , MediaProbe } 
- **Types & Enums**:
  ```rust
  pub struct KikoeEngine
  ```
- **Public Functions & Signatures**:
  ```rust
  fn new () -> Result < Self >
  fn with_config (config : LidConfig) -> Result < Self >
  fn inspect_streams < P : AsRef < Path > > (path : P) -> Result < Vec < StreamInfo > >
  fn detect_stream_language < P : AsRef < Path > > (& self , path : P , stream_index : usize ,) -> Result < LidResult >
  fn detect_all_streams < P : AsRef < Path > > (& self , path : P) -> Result < Vec < LidResult > >
  fn calculate_sampling_timestamps (duration_secs : f64 , count : usize) -> Vec < f64 >
  ```

### `src/main.rs` (Role: general, Lines: 194)
- **Responsibility**: Core general logic in src/main.rs
- **Imports**: use std :: process :: ExitCode , use clap :: Parser , use kikoe :: cli :: { Cli , Commands , DetectArgs , InspectArgs } , use kikoe :: domain :: LidConfig , use kikoe :: { KikoeEngine , LanguageRegistry , Result } 

### `src/self_update/json.rs` (Role: general, Lines: 108)
- **Responsibility**: Core general logic in src/self_update/json.rs

### `src/self_update/tests.rs` (Role: general, Lines: 82)
- **Responsibility**: Core general logic in src/self_update/tests.rs
- **Imports**: use super :: * 

### `src/self_update.rs` (Role: general, Lines: 370)
- **Responsibility**: Core general logic in src/self_update.rs
- **Imports**: use std :: env , use std :: fs , use std :: io :: { self , IsTerminal , Write } , use std :: path :: { Path , PathBuf } , use std :: process :: Command , use std :: sync :: mpsc :: { self , Receiver } , use std :: thread , use std :: time :: { SystemTime , UNIX_EPOCH } , use json :: { extract_assets , extract_json_bool , extract_json_string , extract_json_u64 } 
- **Types & Enums**:
  ```rust
  pub struct UpdateState
  pub struct ReleaseInfo
  ```
- **Public Functions & Signatures**:
  ```rust
  fn current_version () -> & 'static str
  fn parse_semver (raw : & str) -> Option < (u64 , u64 , u64) >
  fn is_newer_version (current : & str , candidate : & str) -> bool
  fn update_state_path () -> PathBuf
  fn load_update_state (path : & Path) -> UpdateState
  fn save_update_state (path : & Path , state : & UpdateState) -> Result < () , String >
  fn should_check_for_update (state : & UpdateState , now : u64) -> bool
  fn parse_release_json (raw : & str , os : & str , arch : & str) -> Result < ReleaseInfo , String >
  fn fetch_latest_release () -> Result < ReleaseInfo , String >
  fn check_update_if_due () -> Option < ReleaseInfo >
  fn spawn_background_check () -> Option < Receiver < ReleaseInfo > >
  fn report_if_ready (rx : Option < Receiver < ReleaseInfo > >)
  fn install_release_to (release : & ReleaseInfo , target_exe : & Path) -> Result < () , String >
  fn run_update_cli (auto_yes : bool) -> Result < () , String >
  ```

## 4. Execution Lifecycle Trace
1. **Startup**: Entrypoint parses CLI flags & dispatches command.
2. **Execution**: Core domain logic processes inputs and evaluates rules.
3. **Persistence / I/O**: Domain logic calls infra for disk/terminal I/O.
4. **Exit**: Graceful termination with standard exit codes.

## 5. Build, Test & Lint Gates (Not Runtime Verification)
```bash
cargo build --release --target x86_64-unknown-linux-gnu
cargo test --all-targets
cargo clippy --all-targets -- -D warnings && cargo fmt --check
# Gates only; verify changed behavior by running the app/binary/UI.
```
