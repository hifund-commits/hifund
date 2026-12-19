# Magnitude(매그니튜드) 로컬 AI 추론 엔진 분석

> **한 줄 요약** — 내 PC의 GPU(VRAM)·RAM·SSD를 함께 써서, 16GB 램 수준의 일반 PC에서도 Qwen·Gemma 같은 대형 AI 모델을 로컬(내 컴퓨터)에서 무료로 돌리는 오픈소스 추론 엔진. 클릭 한 번으로 Claude Code·Codex 같은 코딩 에이전트에 연결해 토큰 비용 없이 쓸 수 있다.

- **원본 영상**: "내 컴퓨터에서 무료 AI 모델 돌리기 #Shorts"
  <https://youtube.com/shorts/SaG6h7_SFgU>
- **채널**: 파인튜닝 제작소
- **정리일**: 2026-12-18

## 1. 무엇인가 (공식 확인)

- **이름**: Magnitude
- **제작**: Magnitude AI Inc.
- **GitHub**: <https://github.com/magnitudedev/magnitude>
- **공식 사이트**: <https://magnitude.dev>
- **라이선스**: Apache 2.0 (무료 오픈소스)
- **GitHub 스타**: 약 22,110개 (2026-12-18 확인, 포크 1,831, 저장소 생성 2026-06-12)
- **지원 OS**: macOS(Apple Silicon·Intel), Windows(x64·ARM), Linux(x64·ARM64)
- **사용 형태**: 데스크톱 앱, 헤드리스 CLI, Docker
- **지원 하드웨어**: Apple Silicon, NVIDIA, AMD, Intel GPU 또는 CPU만으로도 동작

> 영상에서 말한 "GitHub 스타 2만+"는 공식 저장소 수치와 일치.

## 2. 동작 원리 (영상 + 공식 FAQ 일치)

- 요즘 큰 공개 모델은 대부분 '초희소 MoE(전문가 혼합)' 구조다. 모델이 수백 개의 작은 '전문가' 조각으로 나뉘고, 토큰 하나를 처리할 때 약 5%의 전문가만 활성화된다.
- Magnitude는 모델을 3단계로 나눠 올린다.
  1. **GPU VRAM**: 공유 레이어 + 가장 자주 쓰는 전문가 (가장 빠름)
  2. **시스템 RAM**: 다음으로 자주 쓰는 전문가
  3. **NVMe SSD**: 나머지 전체 (가장 느림)
- 토큰을 만들 때마다 곧 쓸 전문가를 예측해 SSD → RAM → VRAM으로 미리 불러(prefetch) 놓는다. 그래서 내 메모리보다 큰 모델도 돌아간다.
- 그 밖에:
  - 내 CPU/GPU에 맞춰 커널을 자동 컴파일·최적화
  - 모델별 최적의 투기적 디코딩(speculative decoding) 드래프터를 함께 씀
  - 동시 작업(에이전트)을 위해 KV 메모리를 유연하게 운용, 접두사 캐시 공유
  - SSD 스트리밍은 읽기 전용이라 SSD 수명(쓰기 마모)에 영향 없음
  - OS 스왑 대신 캐시를 거치지 않는 직접 읽기를 사용하고, 세션이 놀면 KV 메모리를 줄여 PC가 느려지지 않게 함

## 3. 설치 방법 (공식 README 기준)

- **데스크톱 앱**: magnitude.dev/download 또는 GitHub Releases에서 설치 파일 다운로드
  - macOS(Apple Silicon / Intel), Windows(x64 / ARM), Linux x64(.deb/.rpm/.pkg.tar.zst), Linux ARM64(.deb/.rpm)
- **서버용 CLI 설치(맥/리눅스)**:

  ```bash
  curl -fsSL https://magnitude.dev/install.sh | sh
  ```

  **윈도우 PowerShell**:

  ```powershell
  irm https://magnitude.dev/install.ps1 | iex
  ```

- **주의**: 데스크톱 0.3.21 / 0.3.22 버전에서 업데이트하면 앱 내 업데이트가 실패함. 해당 버전에서 올라올 때는 최신 설치 파일을 받아 실행하면 모델·대화·설정을 유지한 채 덮어쓰기 업그레이드된다.

## 4. 어떤 모델을 돌릴 수 있나 (공식 추천 목록, 2026-12-18 확인)

공식 사이트는 '프론티어 모델 대비 지능 %'(Epoch AI 기준, 현재 GPT-6.2 Astra=100%)를 함께 표시한다. 주요 모델:

| 모델 | 크기 · 활성 | 문맥 | 최소 용량 | 프론티어 대비 |
| --- | --- | --- | --- | --- |
| DeepSeek V4.1 Flash | 552B · 16B 활성 | 1M | 258GB부터 | 67% |
| Qwen3.8 Flash Next | 180B · 6B 활성 | 256K | 70.1GB부터 | 53% |
| GLM-5.3 Flash | 321B · 18B 활성 | 1M | 103GB부터 | 52% |
| Inkling 2 Small | 594B · 17B 활성 | 1M | 195GB부터 | 52% |
| Qwen3.8 27B (dense) | 27B | 256K | 12.2GB부터 | 48% |
| Qwen4 35B-A3B | 35B · 3B 활성 | 1M | 29.4GB부터 | 48% |
| Nemotron 3.5 Super VL | 120B · 12B 활성 | — | 60.9GB부터 | 40% |
| Muse Glimmer 30B (dense) | 30B | 128K | 19.6GB부터 | 35% |
| Inkling 2 Mini | 26B · 5.4B 활성 | 1M | 11.4GB부터 | 33% |
| Nemotron 3.5 Bolt 74B | 74B · 9B 활성 | 256K | 24.8GB부터 | 32% |
| Qwen3.6 35B-A3B | 35B · 3B 활성 | 256K | 13.9GB부터 | 32% |
| Gemma 4 12B (dense) | 12B | 256K | 7.1GB부터 | 23% |
| Qwen3.5 4B (dense) | 4B | 256K | 4.4GB부터 | 21% |
| Liquid LFM3 1.7B | 1.7B | — | 1.0GB부터 | 20% |
| Nemotron 3.5 Bolt E4B | 7.5B | 64K | 6.9GB부터 | 16% (8GB PC용) |

- Hugging Face의 GGUF 모델이면 지원 패밀리(Qwen 3.5~4, Gemma 4, LFM 2.5/3, Nemotron 3/3.5, Muse Glimmer, Inkling 2, DeepSeek V4.1, GLM-5.3 Flash) 안에서 파인튜닝·다른 사람의 양자화 버전도 앱에서 검색하거나 링크를 붙여 넣어 돌릴 수 있음.
- LM Studio, Ollama, llama.cpp에 이미 받아 둔 GGUF 파일도 찾아서 그대로 사용 가능.
- 처음에 PC 사양을 진단해 맞는 모델과 양자화 단계(quant)를 추천해 준다.

## 5. 하드웨어 요구사항과 주의점

- **RAM**: 16GB가 가장 작은 2비트 빌드(Qwen3.6 35B-A3B, 13.9GB 파일)를 돌리는 최소선. 8GB면 더 작은 모델을 골라야 한다.
- **저장공간**: 모델 파일 + 10GB 여유 → 최소 빌드 기준 약 25GB 확보 권장.
- **저장장치**: NVMe SSD 권장. 토큰마다 SSD에서 전문가를 스트리밍하므로 HDD는 너무 느리고, 외장 USB 드라이브도 피하는 게 좋다. PCIe 5.0 NVMe, 빠른 SSD일수록 디스크로 넘어가는 부분이 빨라진다.
- **VRAM**: 최소한 '활성 전문가'가 VRAM에 들어가야 함. 그 이상으로 VRAM·RAM에 캐시할수록 빨라짐. VRAM이 없어도 CPU만으로 동작은 하지만 느림.
- **첫 로딩**: 모델을 처음 켤 때 내 칩에 맞게 커널을 조정하므로 시간이 꽤 걸릴 수 있음. (예: RTX 5060 Ti 16GB에서 Gemma 4 26B-A4B 첫 로딩 약 86초~2.5분, 이후에도 모델을 새로 올릴 때마다 로딩 지연이 있음)
- **다운로드 용량**: 모델이 작게는 수 GB에서 크게는 수십~수백 GB. 16GB 램 PC에서는 2비트 양자화(품질 손실 조금 있음)를 쓰게 되는 경우가 많음.
- 램 16GB에서 돌릴 때는 다른 프로그램도 함께 메모리를 쓰므로 모델 풋프린트가 VRAM 뿐 아니라 RAM에도 걸친다는 점을 염두에 둘 것.
- 영상 언급 "램 16GB 일반 PC": 가능은 하지만 16GB 노트북의 공식 벤치마크 수치는 아직 없음. 속도는 더 낮을 것으로 보고 직접 측정해야 함.

## 6. 속도·품질 한계 (공식 벤치마크 및 제3자 시험)

공식 사이트 벤치마크 (2비트, 4k 프롬프트, 투기적 디코딩 켠 상태의 디코드 속도):

| 모델 | 하드웨어 | 속도 |
| --- | --- | --- |
| Qwen 4 35B-A3B | RTX 5090(32GB)+64GB RAM, PCIe 5.0 SSD | 710 tok/s |
| Qwen 4 35B-A3B | RTX 3090(24GB)+64GB RAM, PCIe 4.0 SSD | 277 tok/s |
| Qwen 4 35B-A3B | Mac mini M5 Pro 48GB 통합메모리 | 99 tok/s |
| Qwen 4 35B-A3B | RTX 3060(12GB)+32GB RAM, PCIe 4.0 SSD | 77 tok/s |
| Qwen 4 35B-A3B | Mac mini M2 Pro 32GB 통합메모리 | 49 tok/s |
| DeepSeek V4.1 Flash | RTX 5090(32GB)+64GB RAM | 31 tok/s |

> 숫자는 제작사 자체 측정치이며 독립 재현은 아직 충분히 알려지지 않음.

- **품질**: 같은 표에서 Qwen4 35B-A3B·Qwen3.8 27B가 프론티어 모델의 약 48%, Qwen3.6 35B-A3B는 약 32% 수준으로 표기됨. 즉 '무료로 쓸 수 있지만 최신 상용 모델과 같은 수준은 아님'.
- **제3자 시험**(Foundcraft, RTX 5060 Ti 16GB + 64GB RAM, Gemma 4 26B-A4B Q4): 글쓰기 약 101 tok/s, 프롬프트 처리 약 747 tok/s, 4,000토큰 프롬프트 첫 응답까지 약 1.3초, 콜드 로딩 약 86초(첫 로딩 약 2.5분). '답변 자체는 빠르지만 첫 로딩과 프롬프트 처리는 약하다'는 평가.
- 프로젝트 자체가 아직 1.0 이전(pre-1.0)이고, 테크 매체에서 '실험적'이라고 소개되는 단계. 버전별 버그·업데이트 이슈 가능성 있음.

## 7. 코딩 에이전트 연결 (영상 + 공식 FAQ 일치)

- 클릭 한 번으로 다음 에이전트에 연결:
  `Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, Cline` (공식 FAQ 기준)
- 그 외 도구는 OpenAI 호환 API로 연결 가능.
- 연결하면 외부 API 토큰 비용 없이, 내 PC에서 모델이 돌아가며 프롬프트·파일이 밖으로 나가지 않음.
- **주의**: 구독형 클로드(Claude Code)를 쓰는 경우에도 실제 답변 생성은 이 로컬 모델이 하므로, 모델 크기/성능에 따라 결과 품질이 달라짐.

## 8. FreeLLMAPI 방식과 비교

> **FreeLLMAPI**: GitHub `tashfeenahmed/freellmapi` (Mac/Windows/MS Store 앱). 대시보드에 무료 외부 모델의 API 키를 등록해 통합 API 키를 만들고, `npx freellmapi setup-claude --url http://localhost:3001 --api-key <키>`로 Claude Code에 연결한 뒤 Context Handoff를 켜는 방식. 실제 답변은 연결한 무료 외부 모델이 생성함(보조/QA 용도 적합).

| 구분 | Magnitude (로컬 실행) | FreeLLMAPI (무료 외부 API 연결) |
| --- | --- | --- |
| 연산 장소 | 내 PC의 GPU·RAM·SSD | 외부 서버(인터넷 필요) |
| 비용 | 완전 무료, 토큰 비용 없음 | 무료 API 키 사용(벤더 무료 한도에 의존) |
| 한도/제약 | 사실상 무제한(내 전기·하드웨어 한도) | 벤더별 무료 쿼터·레이트리밋·정책 변동 가능 |
| 프라이버시 | 프롬프트·파일·모델 모두 내 PC에 머묾 | 데이터가 외부 모델 제공자에게 전송됨 |
| 오프라인 | 모델 한 번 받으면 인터넷 없이 동작 | 항상 인터넷과 API 키 필요 |
| 계정/키 | API 키·계정 불필요 | 무료 모델별 API 키 등록·관리 필요 |
| 요구 사양 | 16GB+ RAM, NVMe SSD, (가급적) GPU | 일반 PC/노트북으로 충분, 고사양 불필요 |
| 품질 | 내 PC에서 돌리는 모델 수준(프론티어의 약 20~50%대 표기, 2비트는 품질 손실) | 연결한 무료 모델에 따라 다름, 일부는 상용급 품질 가능 |
| 속도 | 내 하드웨어 성능에 좌우(수십~수백 tok/s) | 외부 서버 응답, 네트워크 상태에 좌우 |
| 설치 난이도 | 앱 설치 후 사양 진단 → 모델 다운로드 (모델 용량 수 GB~수십 GB, 첫 로딩 느림) | 앱 설치 → 키 등록 → 명령어 1줄 실행 (설치·다운로드 부담 적음) |
| 유지관리 | 모델·앱 업데이트, 저장공간·발열·배터리 관리 필요 | 무료 키 갱신·벤더 정책 변경 시 대응 필요 |

- **정리**: '내 데이터를 밖으로 보내지 않고 토큰 비용 없이 오래 쓸' 목적이면 Magnitude. 'PC 사양이 낮거나 설치를 간단히 끝내고 다양한 최신 모델을 쓰고 싶다'면 FreeLLMAPI.
- 둘 다 Claude Code를 쓰는 경우 '보조/로컬 모델'로 실제 답변을 대신 생성하는 구조이므로, 복잡한 코딩 작업의 품질은 연결한 모델 성능에 따라 달라진다.
- Magnitude는 사용 전 공식 앱의 '사양 진단 → 추천 모델' 단계를 거쳐 내 PC에서 실제로 돌아가는 모델 크기를 먼저 확인하는 것이 좋다.

## 9. 출처

- 영상: <https://youtube.com/shorts/SaG6h7_SFgU> (파인튜닝 제작소)
- 공식 GitHub: <https://github.com/magnitudedev/magnitude>
- 공식 사이트: <https://magnitude.dev>
- 추천 모델 목록: <https://magnitude.dev/models>
- 벤치마크: <https://magnitude.dev/benchmarks>
- 제3자 설치 가이드: <https://www.stayhypd.com/blog/run-qwen-35b-locally-16gb-laptop-magnitude>
- 제3자 벤치마크: <https://foundcraft.net/benchmarks/models/gemma-4-26b-a4b-magnitude-rtx-5060-ti>
- FreeLLMAPI: <https://github.com/tashfeenahmed/freellmapi> (앞선 영상 정리 기준)
