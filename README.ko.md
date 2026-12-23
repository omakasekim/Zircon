# Zircon (자립형 RISC-V RV32I 마이크로 에뮬레이터 & 양방향 파이프라인 스텝퍼)

[English](README.md) · [라이선스](LICENSE) · [라이브 워크벤치](https://omakasekim.github.io/zircon/)

Zircon은 libc 임포트가 일체 없는 베어메탈 RISC-V (RV32IM) 유저 모드 명령어 에뮬레이터이자 양방향 파이프라인 스텝퍼입니다. 약 26 KB 크기의 단일 자립형 WebAssembly 아티팩트(`wasm32-freestanding`, `ReleaseSmall`)로 직접 컴파일됩니다.

## 아키텍처 개요

- **Libc 제로 임포트**: 외부 런타임 종속성 없이 자립형 선형 메모리 내에서 100% 독립 실행됩니다.
- **통합 메모리 레이아웃**: 단일 선형 메모리가 RAM (64 KiB), 32개 범용 레지스터 파일(x0~x31, PC) 및 실행 상태 머신 역할을 겸합니다.
- **양방향 스텝퍼 (Time-Travel Debugging)**: 원형 스냅샷 링 버퍼를 통해 사이클 단위의 이전 실행 상태를 보존하여, 즉각적인 앞뒤 스크러빙 및 디버깅을 지원합니다.
- **공유 명령어 테이블**: `src/isa.zig` 하나가 RV32IM, Zicsr, Zifencei 명령어를 분류하고 인코딩하며, 에뮬레이터·디스어셈블러·어셈블러가 모두 이를 사용합니다.
- **고정 크기 메모리 보장**: 사전 할당된 정적 버퍼 내에서만 동작하여 실행 중 OOM(Out of Memory) 결함이 발생하지 않습니다.

## WebAssembly C-ABI 인터페이스

```c
void zircon_init(void);
void zircon_reset(void);
int32_t zircon_load_byte(uint32_t offset, uint8_t byte);
int32_t zircon_step(void);
int32_t zircon_step_back(void);
uint32_t zircon_get_pc(void);
void zircon_set_pc(uint32_t new_pc);
uint32_t zircon_get_reg(uint32_t idx);
```

## 빌드 및 검증

Zig 0.17.1이 필요합니다 (CI와 동일한 버전):

```bash
# 단위 테스트 실행
zig build test

# 네이티브 CLI(zig-out/bin/zircon)와 WebAssembly 아티팩트(zig-out/bin/zircon.wasm, 약 26 KB) 빌드
# WebAssembly 모듈은 항상 wasm32-freestanding / ReleaseSmall로 컴파일됩니다
zig build -Doptimize=ReleaseSmall
```

## 다음 릴리스(미출시)

- 코드 안의 정렬 패딩을 `nop`으로 채웁니다. 전에는 `.align`을 지나 실행하면 0 워드에서 불법 명령어로 멈췄습니다. `.data`나 `.text*`가 아닌 `.section` 뒤에서는 그대로 0입니다.
- 0으로 시작하는 숫자는 GNU as와 LLVM처럼 8진수입니다(`010` = 8).
- `zircon asm`은 소스 파일이나 `.s` 파일 위에 결과를 쓰지 않습니다. `--reg`는 `fp`와 음수를 받습니다. 출력 쓰기 실패는 한 줄 메시지와 종료 코드 2로 끝납니다.
- `zircon_init` 전에 부른 `zircon_set_pc`가 첫 스텝에서 지워지지 않습니다.

## 0.2.0 변경 사항

- RV32M 곱셈/나눗셈 확장, 읽기 전용 Zicntr 카운터(cycle, time, instret), FENCE 계열 명령어를 지원하고, 예약된 인코딩은 불법 명령어 트랩으로 처리합니다. 결함(fault)은 아키텍처 상태를 바꾸지 않고 트랩 코드와 함께 정지합니다.
- 5단 파이프라인 타이밍 모델(load-use 스톨, 분기/점프 플러시, 포워딩 통계)이 사이클 수를 계산하며, 역방향 스텝은 레지스터뿐 아니라 store로 덮어쓴 메모리와 통계까지 복원합니다.
- 공유 명령어 테이블 기반의 어셈블러와 디스어셈블러를 추가했고, `zircon run|asm|disasm` CLI(`--json`, `--trace` 지원)와 새 WebAssembly 익스포트(`zircon_assemble`, `zircon_disasm`, `zircon_run`, `zircon_get_stat` 등)를 제공합니다. 기존 익스포트의 이름과 시그니처는 그대로입니다.

```bash
zig build test
zig build -Doptimize=ReleaseSmall
./zig-out/bin/zircon run examples/sort.s --json
```

## 0.4.0 변경 사항

- 각 명령어가 레지스터 파일 전체 대신 자신이 쓴 레지스터 하나의 이전 값만 기록하고, 히스토리 항목을 링 버퍼에 바로 기록합니다. 결과, 사이클 수, 통계는 그대로입니다.
- Node에서 실행한 `wasm32` 빌드 기준 초당 1630만 → 2520만 명령어 (Apple M 시리즈, 로드/덧셈/저장/곱셈/분기 루프).
- 스텝 백은 명령어가 바꾼 것만 되돌립니다. 스텝 사이에 `zircon_set_reg`로 바꾼 레지스터는 (`zircon_load_byte`로 쓴 메모리처럼) 수정한 값을 유지합니다.

## 0.3.0 변경 사항

- PC 브레이크포인트(최대 16개): `zircon run --break ADDR`(반복 지정 가능, 브레이크포인트에서 정지하면 종료 코드 `4`, JSON `"status":"breakpoint"`)와 `--reg NAME=VALUE`(`x0..x31` 및 `a0`, `t0`, `sp`, `ra` 같은 ABI 이름)로 레지스터 초기값을 지정할 수 있습니다.
- 새 WebAssembly 익스포트: `zircon_set_reg`, `zircon_add_breakpoint`, `zircon_remove_breakpoint`, `zircon_clear_breakpoints`, `zircon_hit_breakpoint`. `zircon_run`은 브레이크포인트 PC의 명령어를 실행하기 전에 멈추므로, 이어서 실행하려면 브레이크포인트를 제거하거나 `zircon_step`으로 한 명령어를 먼저 실행하세요.

## 라이선스

MIT License. Copyright (c) 2026 Jeong Hoon Kim (Aether Systems & Research Lab).
