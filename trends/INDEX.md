# 양자 기술 동향 인덱스

_최종 업데이트: 2026-12-28 (KST) · 기간: 대략 2025-10 ~ 2026-10 (일부 '참고 항목'은 기준 문서로 그 이전 포함) · 총 366건_

> ⭐ = 중요도(1~5). 주요 항목은 GitHub 이슈(litkhai/notes-on-quantum)로도 기록됨. 날짜가 `YYYY-MM` 또는 `YYYY`인 항목은 출처에서 정확한 일자를 확인하지 못한 경우입니다. 원본 데이터: `index.jsonl`

## 목차
- [1. 양자컴퓨팅 하드웨어·연구 돌파구](#hardware) (75건)
- [2. 기업·투자·시장 동향 (정부 프로그램 포함)](#market) (124건)
- [3. 양자내성암호(PQC)·보안](#pqc) (103건)
- [4. 양자 소프트웨어·알고리즘·클라우드](#software) (64건)

<a id="hardware"></a>
## 1. 양자컴퓨팅 하드웨어·연구 돌파구

### 핵심 시사점
- **오류정정이 '단일 시연'에서 '논리 큐비트 수십 개 운용' 단계로 이동**: 퀀티누엄 Helios 48~94 논리 큐비트([arXiv](https://arxiv.org/abs/2602.22211)), IBM 70 논리(오류검출) 큐비트 우위 주장([IBM](https://newsroom.ibm.com/2026-07-30-ibm-and-the-university-of-chicago-demonstrate-quantum-advantage,-establishing-trusted-quantum-computation-on-logical-circuits)), Infleqtion 30 논리 큐비트([Infleqtion](https://ir.infleqtion.com/news-events/press-releases/detail/212/infleqtion-achieves-30-entangled-logical-qubits-on-its-sqale-quantum-computer)). 다만 다수가 사후선택·오류검출 기반이라 완전한 내결함성과는 구분해야 함.
- **구글이 매직 스테이트 병목을 하드웨어로 돌파**(오류 약 40배 감소, 2026-10-15 Science) — 범용 FTQC 비용 추정을 끌어내리는 핵심 결과([Google](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/magic-state-cultivation-quantum-computing/)).
- **중성원자의 급부상**: 하버드 3,000큐비트 연속 운전, 칼텍 6,100원자, Pasqal 1,024원자, 그리고 구글의 중성원자 진출(2026-03)([Google](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/)). 확장성 측면에서 가장 빠르게 따라붙는 방식.
- **이온트랩 고충실도·제조화 경쟁**: IonQ 99.99% 2큐비트 충실도→256큐비트 Superion(2027 인도)([IonQ](https://www.ionq.com/news/ionq-launches-superion-product-line-industry-leading-upgradeable-platform-designed-to-scale-manufacturable-fault-tolerant-quantum-computing)), qLDPC 손익분기 시연.
- **위상(마요라나) 큐비트는 여전히 논쟁 중**: Microsoft Majorana 2(패리티 수명 ~20초, 2029 목표) 발표에도 학계 회의론 지속([Reuters](https://www.reuters.com/business/microsoft-reveals-new-quantum-chip-made-with-ai-says-it-will-have-systems-by-2026-06-02/)).
- **(10월 2주 업데이트) 확장성 기반 기술 진전**: 리켄은 마이크로파 선 하나로 실리콘 스핀 큐비트 3개를 99.99% 이상으로 동시 제어했고([RIKEN](https://www.riken.jp/en/news_pubs/research_news/pr/2026/20261015_2/index.html)), 옥스퍼드는 혼합종 이온 네트워크 얽힘을 10초 이상 보존했다([Oxford](https://www.physics.ox.ac.uk/news/quantum-network-entangles-several-atoms-different-elements)).
- **(10월 3주 업데이트) 데이터센터 배치·시뮬레이터 활용 확대**: ORCA가 상온 광자 PT-3를 런던 Digital Realty 데이터센터에서 NVIDIA GPU와 함께 가동([ORCA](https://orcacomputing.com/orca-computing-launches-pt-3-the-first-quantum-computer-built-for-commercial-quantum-advantage/)), D-Wave는 728큐비트로 3차원 고차 위상절연체의 벌크 불변량을 측정([arXiv](https://arxiv.org/abs/2610.16046)). 다만 에든버러대의 GBS 고전 에뮬레이터처럼 광자 장치의 우위 기준선도 함께 높아지는 중.
- **(10월 4주 업데이트) 논리 오류율 경쟁이 '10⁻⁶대'로 진입**: 퀀티누엄 Helios가 컬러 코드로 논리 충실도 99.9995%(자사 9월 기록 대비 10배, 거리 증가당 오류 12배 감소)를 보고했다([Quantinuum](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-breaks-error-correction-world-record-10x-validating)). IBM은 120큐비트 Nighthawk 2개를 80cm 케이블 L-커플러 4개로 연결(원거리 CZ 평균 94.75%)해 모듈형 초전도 확장의 실물을 보였고([arXiv](https://arxiv.org/abs/2610.29986)), Alice & Bob은 PROQCIMA 1단계에서 캣 큐비트 반복 코드·비클리포드 게이트를 시연했으나 아직 임계값 미달([Alice & Bob](https://alice-bob.com/newsroom/alice-bob-results/)).
- **(11월 1주 업데이트) 전체 칩 얽힘·고전 시뮬레이션 한계·측정 없는 QEC**: IQM이 54큐비트 Emerald 전체를 GHZ 상태로 얽히게 하고(충실도 0.516, 판독 오류 완화) 칩 전체를 클라우드에 개방했다([IQM](https://investors.iqm.tech/news-releases/news-release-details/iqm-demonstrates-entanglement-across-complete-54-qubit-processor)). Pasqal은 256원자 이징 퀜치에서 텐서 네트워크 방법끼리 결과가 갈리는 이완 둔화 영역을 관측했다([Pasqal](https://www.pasqal.com/newsroom/pasqals-neutral-atom-processor-uncovers-quantum-magnet-behavior-that-theory-did-not-predict/)). USTC 연구진은 측정·피드백 없는 자율 QEC로 단일 이온에서 손익분기점을 넘었다([Nature Physics](https://www.nature.com/articles/s41567-026-03486-y)). PsiQuantum은 양자용 포토닉스로 AI 데이터센터 광스위치를 내놓으며 단기 상업화 경로를 보였다([PsiQuantum](https://www.businesswire.com/news/home/20261028890054/en/PsiQuantum-Unveils-Optical-Circuit-Switch-Technology-Built-on-Advanced-Low-Loss-Silicon-Photonics-Platform)).
- **오류정정은 'QEC+HPC 공동설계' 단계로**: IBM·ORNL·AMD가 Nighthawk와 GPU HPC를 같은 위치에 둔 플랫폼을 공개하며 DOE Q 경쟁 목표(2028년 100 논리큐비트·10만 연산)까지 약 230배 격차를 제시([ORNL](https://www.ornl.gov/news/ornl-ibm-and-amd-launch-new-co-design-platform-for-quantum-error-correction/)). 유니버설 퀀텀 iQPU 등 파운드리 제조형 칩 경쟁도 계속([Universal Quantum](https://universalquantum.com/knowledge-hub/universal-quantum-launches-the-iqpu-a-chip-designed-to-take-quantum-computers-to-scale)).
- **(11월 2주 업데이트) 초전도 모듈형 로드맵 구체화**: IBM이 QDC 2026에서 520큐비트(물리 2,034개)·1만 연산 목표의 Nighthawk r3와 l-coupler 10개를 공개하고, 2027년 두 칩을 묶은 1,040큐비트 시스템을 예고했다([IBM](https://newsroom.ibm.com/2026-11-11-ibm-quantum-nighthawk-demonstrates-new-levels-of-speed-and-quality,-with-plans-to-scale-beyond-1,000-qubits-in-2027)). 리게티는 108큐비트 칩렛 시스템에서 중앙값 2큐비트 충실도 99.5%를 달성했고, 한국 플래그십 사업은 초전도 큐비트 결맞음 100μs 이상·얽힘 99%를 보고했다([연합뉴스](https://www.yna.co.kr/view/AKR20261109143700017)). RIKEN Reimei는 퀀티누엄 H2(56큐비트)로 업그레이드돼 후가쿠·GPU와 하이브리드 프로젝트를 시작했다.
- **(11월 3주 업데이트) 매직 스테이트 경쟁이 하드웨어 간으로 확산**: Q-CTRL이 공개 접근 IBM Nighthawk에서 컬티베이션+격자 수술 이스케이프로 T 상태 충실도 0.99998(구글 Willow 대비 오류 약 10배↓, 사후선택 기반)을 보고했고([Q-CTRL](https://q-ctrl.com/blog/cultivating-record-fidelity-magic-states-with-lattice-surgery-on-publicly-accessible-ibm-quantum-computers)), 구글은 105큐비트 규모 맥락성 시험을 Science에 실었다([Google](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/putting-one-of-quantum-mechanics-deepest-features-to-test-at-scale/)). Alice & Bob은 2030년 논리 200개(물리 3,600개) 로드맵으로 목표를 올렸다.
- **(11월 4주 업데이트) 위상 큐비트의 첫 '동작'과 저오버헤드 QEC 설계**: QuTech이 최소 키타예프 사슬 두 개로 마요라나 패리티 큐비트의 결맞음 제어를 처음 시연했지만(수십 ns 감쇠, 보호 효과 제한) Microsoft Majorana 2 논쟁과 별개의 '단계적' 경로가 열렸다([QuTech](https://qutech.nl/2026/11/25/qutech-demonstrates-a-qubit-based-on-majorana-quasiparticles/)). 리버레인은 정사각 격자·iSWAP만으로 표면코드 대비 물리 큐비트 1/4~1/3의 qLDPC '방향성 코드'를 내놨고([Riverlane](https://www.riverlane.com/news/directional-codes-low-overhead-qldpc-on-a-square-grid)), 서섹스·Universal Quantum은 레이저·기저상태 냉각 없는 이온 얽힘 게이트를 보고했다([arXiv](https://arxiv.org/abs/2611.31534)).
- **(12월 1주 업데이트) 초전도 논리 연산·실시간 디코딩 경쟁**: USTC가 107큐비트 칩에서 표면 코드 논리 CNOT·H·S를 사후선택 없이 구현했지만 CNOT 충실도는 약 55%에 그쳤다([Science](https://www.science.org/doi/10.1126/science.aek2102)). 퀀티누엄은 Helios에서 NVQLink로 연결한 GPU 실시간 디코딩으로 범용 내결함성 연산을 시연했고([Quantinuum](https://www.quantinuum.com/press-releases/quantinuum-demonstrates-first-fault-tolerant-quantum-computation-enabled-by-real-time-gpu-decoding)), Alice & Bob·리게티–Riverlane도 디코더 지연 경쟁에 가세.
- **(12월 2주 업데이트) 양자우위 주장과 오류 억제 기법의 다변화**: BlueQubit·리켄이 Helios에서 전하 보존 OTOC로 '휴리스틱' 양자우위를 주장했고(핵심 아이디어 상당수를 AI 에이전트가 도출)([arXiv](https://arxiv.org/abs/2612.10163)), MIT는 상태 정화 프로토콜 QPA로 IBM 프로세서에서 충실도를 최대 약 10%p 높였다([MIT](https://news.mit.edu/2026/new-protocol-purifies-qubits-to-preserve-their-fragile-states-1209)). 고전 기법의 반격 여부를 함께 지켜봐야 함.
- **(12월 3주 업데이트) 색 코드 매직 게이트 임계값 돌파와 BB 코드 첫 논리 게이트**: JPMorganChase가 퀀티누엄 Helios에서 거리-5 색 코드 T 게이트의 임계값 이하 오류 억제(비충실도 3.5×10⁻⁴, Λ=1.8)와 최대 1,000개 T 게이트·6분 연속 가동을 실증했고([arXiv](https://arxiv.org/abs/2612.27134)), 저장대·칭화대·허페이 국립연구소는 36큐비트 초전도 칩에서 이변량 자전거(BB) qLDPC 코드의 첫 논리 게이트를 시연했다([Quantum.world](https://quantum.world/news/bivariate-bicycle-code-logical-gates-superconducting-processor)). JPMorganChase·Infleqtion은 중성원자 Sqale 30 논리 큐비트로 모기지 풀링(MBS) 문제를 시험했고([QCR](https://quantumcomputingreport.com/jpmorganchase-and-infleqtion-test-30-logical-qubits-on-a-mortgage-pooling-problem/)), 국방과학연구소(ADD)는 국내 최초 10km급 차량형 무선 양자암호통신 야외 실증에 성공했다([정책브리핑](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156794029)).
- **(12월 4주 업데이트) 실리콘 스핀도 '다중 코드 QEC' 경쟁에 합류**: IBM 실리콘 스핀 팀이 교환 전용 실리콘 프로세서에서 표면·컬러·연접 코드 3종 다회 오류정정과 반복 코드 기준 100만 라운드당 1회 미만 논리 오류를 보고했다([arXiv](https://arxiv.org/abs/2612.31343)). 네트워크 측면에서는 QuTech가 공진기 없이 칩 도파로 속 다이아몬드 SnV 큐비트 간 원격 얽힘을 실증했고([QuTech](https://qutech.nl/2026/12/24/quantum-network-link-on-chip-qubits/)), MIT는 폴라리톤으로 원자 상태를 100배 이상 빠르게 비파괴 판독해([MIT](https://news.mit.edu/2026/physicists-use-light-to-see-atom-without-illuminating-it-1223)) 중성원자 판독 병목 해소 가능성을 보였다.

### 항목 (최신순)
- **2026-12-24** [Quantum network link demonstrated between scalable on-chip qubits](https://qutech.nl/2026/12/24/quantum-network-link-on-chip-qubits/) — QuTech ⭐⭐⭐  
  델프트공대(QuTech) 핸슨 그룹이 칩 위 광대역 도파로에 집적된 두 다이아몬드 주석-공공(SnV) 큐비트 사이에 원격 얽힘을 생성했다고 Science에 발표했다.
- **2026-12-23** [Physicists use light to “see” an atom, without actually illuminating it](https://news.mit.edu/2026/physicists-use-light-to-see-atom-without-illuminating-it-1223) — MIT News ⭐⭐⭐  
  MIT·하버드 연구진이 리드베리 원자 구름을 통과하는 광자를 폴라리톤으로 바꿔, 빔 밖에 있는 단일 리드베리 원자의 양자 상태를 직접 비추지 않고 수십 마이크로초 안에 비파괴적으로 판독했다고 Physical Review X에 발표했다.
- **2026-12-23** [Researchers Connect More Than 100 Atoms to a Single Optical Fiber in Step Toward Quantum Networks](https://thequantuminsider.com/2026/12/23/researchers-connect-more-than-100-atoms-to-a-single-optical-fiber-in-step-toward-quantum-networks/) — The Quantum Insider ⭐⭐  
  와세다대·리켄 연구진이 두께 310nm 광 나노파이버를 따라 200개 광집게를 배치해 평균 155개의 세슘 원자를 포획하고, 100개 이상의 개별 주소 지정 가능한 원자를 단일 파이버에 연결했다(Science Advances).
- **2026-12-21** [Andhra CM unveils Amaravati Quantum Valley logo, launches indigenous 10-qubit processor](https://www.ptinews.com/story/national/andhra-cm-unveils-amaravati-quantum-valley-logo-launches-indigenous-10-qubit-processor/4380379) — PTI ⭐⭐  
  인도 안드라프라데시주가 'Quantum Leap Day' 행사에서 Srsti(Srishti) Quantum과 SRM-IST가 공동 개발한 국산 10큐비트 초전도 프로세서를 공개하고, 아마라바티 소재 기업들의 극저온 장비 등 양자 제품의 미국·유럽 수출을 시작했다.
- **2026-12-18** [Flexible quantum error correction in silicon (arXiv:2612.31343)](https://arxiv.org/abs/2612.31343) — arXiv / IBM Silicon Spin Qubit Team ⭐⭐⭐⭐ · [이슈 #92](https://github.com/litkhai/notes-on-quantum/issues/92)  
  IBM 실리콘 스핀 큐비트 팀이 극저온 제어 교환 전용(exchange-only) 실리콘 프로세서에서 표면·컬러·연접(concatenated) 코드 3종으로 다회 양자 오류정정을 실증했다.
- **2026-12-17** [Three New Studies Cap a Breakthrough Year for Quantinuum](https://www.quantinuum.com/blog/three-new-studies-cap-a-breakthrough-year-for-quantinuum) — Quantinuum ⭐⭐⭐  
  퀀티누엄이 Helios 이온트랩 프로세서에서 수행한 연말 연구 3편을 공개했다.
- **2026-12-16** [Magic gates below the color code threshold](https://arxiv.org/abs/2612.27134) — arXiv (JPMorganChase / Quantinuum Helios) ⭐⭐⭐⭐⭐ · [이슈 #81](https://github.com/litkhai/notes-on-quantum/issues/81)  
  JPMorganChase 연구진이 퀀티누엄 Helios에서 4.8.8·6.6.6 격자 기반 거리-3·거리-5 색 코드의 스틴형 메모리 사이클과 비-클리퍼드 매직(T) 게이트를 실증했다.
- **2026-12-16** [[국과연] 국내 최초 '10km급 무선 양자암호통신' 야외 실증 성공](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156794029) — 대한민국 정책브리핑 (국방과학연구소) ⭐⭐⭐  
  국방과학연구소(ADD)가 차량형 이동식 시스템을 이용해 국내 최초로 10km급 자유공간(무선) 양자암호통신 야외 실증에 성공했다.
- **2026-12-14** [Researchers report logical gates on bivariate bicycle code](https://quantum.world/news/bivariate-bicycle-code-logical-gates-superconducting-processor) — Quantum.world ⭐⭐⭐⭐ · [이슈 #80](https://github.com/litkhai/notes-on-quantum/issues/80)  
  저장대·칭화대·허페이 국립연구소 공동 연구진이 36큐비트 초전도 프로세서에서 [[18, 4, 4]] 거리-4 이변량 자전거(BB) 코드로 인코딩된 4개 논리 큐비트에 대해 횡단 클리퍼드·시프트 자기동형사상·폴드-아다마르 논리 게이트를 세계 최초로 구현했다.
- **2026-12-12** [JPMorganChase and Infleqtion Test 30 Logical Qubits on a Mortgage Pooling Problem](https://quantumcomputingreport.com/jpmorganchase-and-infleqtion-test-30-logical-qubits-on-a-mortgage-pooling-problem/) — Quantum Computing Report ⭐⭐⭐  
  JPMorganChase와 Infleqtion이 세슘-133 물리 원자 80개에 인코딩한 30개 논리 큐비트(Sqale 중성원자 프로세서)에서 논리 IQP 회로 샘플링을 시연했다.
- **2026-12-11** [Quandela completes Phase 1 of the PROQCIMA program](https://www.quandela.com/about-us/newsroom/global-dual-use-innovation-forum-2026/) — Quandela ⭐⭐⭐  
  콴델라가 프랑스 국방조달청(DGA)·국방혁신청(AID)이 운영하는 PROQCIMA 1단계(2024~2026)를 마치고 2단계에 진입했다고 발표했다.
- **2026-12-11** [Study Offers Estimates on When Linked Quantum Processors Could Match a Single Machine](https://thequantuminsider.com/2026/12/11/study-offers-estimates-on-when-linked-quantum-processors-could-match-a-single-machine/) — The Quantum Insider ⭐⭐  
  IonQ 연구진이 418 논리 큐비트 이온트랩 시스템을 모델링해, 19개 모듈을 연결하면 모듈당 초당 약 2,100개 얽힘 쌍(충실도 97.6%)에서 단일 프로세서와 같은 속도를 낸다고 추정했다.
- **2026-12-09** [A new protocol “purifies” qubits to preserve their fragile states](https://news.mit.edu/2026/new-protocol-purifies-qubits-to-preserve-their-fragile-states-1209) — MIT News ⭐⭐⭐  
  MIT 연구진이 같은 상태의 여러 사본에서 공통 성분을 증폭해 잡음을 줄이는 'QPA' 정화 프로토콜을 제안했다.
- **2026-12-08** [Heuristic Quantum Advantage from the Butterfly Effect: OTOCs of Charge-Conserving Circuits on a Trapped-Ion Processor](https://arxiv.org/abs/2612.10163) — arXiv (BlueQubit·RIKEN) ⭐⭐⭐⭐ · [이슈 #70](https://github.com/litkhai/notes-on-quantum/issues/70)  
  BlueQubit과 리켄이 퀀티누엄의 98큐비트 Helios에서 전하 보존 무작위 회로의 4차 OTOC(양자 나비효과)를 측정해, Pauli-path·텐서네트워크 등 최신 고전 시뮬레이션이 따라오지 못하는 정확도를 얻었다며 '휴리스틱' 양자우위를 주장했다.
- **2026-12-06** [Real-Time Controller-Decoder Demonstration for Early Logical Non-Clifford Circuits](https://arxiv.org/abs/2612.10090) — arXiv (Quantum Machines) ⭐⭐  
  Quantum Machines가 통합 제어기-디코더로 거리 3 표면 코드 위 논리 반복 위상추정(QPE)을 실행하며, 헤럴드 방식 상태 준비의 중단·재시도와 디코딩 결과 기반 피드포워드를 한 실행 흐름에서 처리했다.
- **2026-12-03** [Surface-code logical operations on a superconducting quantum processor](https://www.science.org/doi/10.1126/science.aek2102) — Science (USTC, Lin et al.) ⭐⭐⭐⭐ · [이슈 #65](https://github.com/litkhai/notes-on-quantum/issues/65)  
  중국과기대(USTC, 판젠웨이 연구팀)가 107큐비트 초전도 프로세서에서 거리-3 표면 코드 패치에 격자 수술·코드 변형을 적용해 논리 CNOT·H·S(클리퍼드 생성 집합) 게이트와 논리 상태 라우팅을 사후선택 없이 구현했다고 Science에 발표했다.
- **2026-12-02** [Quantinuum Demonstrates First Fault-Tolerant Quantum Computation Enabled by Real-Time GPU Decoding](https://www.quantinuum.com/press-releases/quantinuum-demonstrates-first-fault-tolerant-quantum-computation-enabled-by-real-time-gpu-decoding) — Quantinuum ⭐⭐⭐⭐ · [이슈 #66](https://github.com/litkhai/notes-on-quantum/issues/66)  
  퀀티누엄이 Helios에서 NVIDIA NVQLink로 연결한 Grace Hopper GPU 실시간 디코딩으로 범용 내결함성 논리 연산을 수행했다고 발표했다(프리프린트).
- **2026-12-01** [Infleqtion to Install First Neutral Atom Quantum Computer at NVIDIA Accelerated Quantum Research Center](https://infleqtion.com/newsroom/announcements/infleqtion-neutral-atom-quantum-computer-at-nvidia-nvaqc/) — Infleqtion ⭐⭐⭐  
  Infleqtion이 중성원자 양자컴퓨터 Sqale을 NVIDIA 가속 양자연구센터(NVAQC)에 설치해 GB200 NVL72와 NVQLink로 연결한다고 발표했다.
- **2026-12** [GPU decoder keeps pace with a superconducting qubit clock on a continuous stream, with NVIDIA NVQLink interconnect](https://alice-bob.com/blog/gpu-decoding-ldpc-cat-codes-nvidia-nvqlink/) — Alice & Bob ⭐⭐  
  Alice & Bob이 NVQLink 기반 제어기–GPU 왕복 지연을 2.7마이크로초로 줄이고, LDPC-캣 코드를 라운드당 0.38~0.96마이크로초(물리 오류율 10⁻³, 최대 26 논리 큐비트)로 연속 디코딩했다고 밝혔다.
- **2026-11-26** [Directional codes: low-overhead qLDPC on a square grid](https://www.riverlane.com/news/directional-codes-low-overhead-qldpc-on-a-square-grid) — Riverlane ⭐⭐⭐  
  리버레인이 iSWAP 게이트의 스왑 성질을 이용해 장거리 연결 없이 정사각(일부 육각) 격자 초전도 칩에서 돌아가는 qLDPC '방향성 코드'를 Nature Communications에 발표했다.
- **2026-11-25** [QuTech demonstrates a qubit based on Majorana quasiparticles](https://qutech.nl/2026/11/25/qutech-demonstrates-a-qubit-based-on-majorana-quasiparticles/) — QuTech ⭐⭐⭐⭐ · [이슈 #61](https://github.com/litkhai/notes-on-quantum/issues/61)  
  QuTech이 양자점 2개짜리 최소 키타예프 사슬 두 개(마요라나 모드 4개)로 패리티 큐비트를 만들고 처음으로 결맞음 제어(코히런트 진동)를 시연해 Nature(11/25)에 발표했다.
- **2026-11-24** [Canadian Researchers Piece Together a Million-Qubit Quantum Chip](https://thequantuminsider.com/2026/11/24/canadian-researchers-piece-together-a-million-qubit-quantum-chip/) — The Quantum Insider ⭐⭐  
  캐나다 NRC와 워릭대가 한 칩에 100만 큐비트까지 확장하는 것을 겨냥한 변형 저마늄-온-실리콘(Ge-on-Si) 소재 플랫폼을 동료심사 논문으로 제시했다.
- **2026-11-23** [All-electronic geometric phase gate on Doppler-cooled trapped ions using an axial mode](https://arxiv.org/abs/2611.31534) — arXiv (Univ. of Sussex · Universal Quantum) ⭐⭐⭐  
  서섹스대와 Universal Quantum이 레이저 없이 칩 내장 전류선의 진동 자기장 기울기로 도플러 냉각만 한 171Yb+ 이온 2개를 얽는 게이트를 시연했다(평균 포논 50개 상태).
- **2026-11-19** [Testing quantum contextuality at scale on Google processors](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/putting-one-of-quantum-mechanics-deepest-features-to-test-at-scale/) — Google Blog ⭐⭐⭐  
  구글 퀀텀 AI가 Science 표지 논문에서 양자 알고리즘의 힘의 원천으로 여겨지는 '맥락성(contextuality)'이 대규모 프로세서에서도 유지됨을 보였다.
- **2026-11-18** [Cultivating record-fidelity magic states with lattice surgery on publicly accessible IBM quantum computers](https://q-ctrl.com/blog/cultivating-record-fidelity-magic-states-with-lattice-surgery-on-publicly-accessible-ibm-quantum-computers) — Q-CTRL Blog ⭐⭐⭐⭐ · [이슈 #56](https://github.com/litkhai/notes-on-quantum/issues/56)  
  Q-CTRL이 공개 접근 가능한 IBM Quantum Nighthawk에서 매직 스테이트 컬티베이션과 격자 수술(lattice surgery) 이스케이프를 처음으로 실험 시연했다.
- **2026-11-18** [QuEra Computing and Lawrence Berkeley National Laboratory Publish Nature Study of Quantum Dynamics on Up to 180 Qubits](https://www.prnewswire.com/news-releases/quera-computing-and-lawrence-berkeley-national-laboratory-publish-nature-study-of-quantum-dynamics-on-up-to-180-qubits-302943182.html) — PR Newswire (QuEra) ⭐⭐⭐  
  QuEra와 버클리연구소 NERSC가 아날로그 중성원자 장치 Aquila(최대 180큐비트 2차원 배열)와 Perlmutter 슈퍼컴퓨터의 정확 계산을 결합해 Nature에 논문을 실었다.
- **2026-11-18** [Alice & Bob's Updated Roadmap Targets 200 Logical Qubits From 3,600 Physical Qubits by 2030](https://thequantuminsider.com/2026/11/18/alice-bobs-updated-roadmap-targets-200-logical-qubits-from-3600-physical-qubits-by-2030/) — The Quantum Insider ⭐⭐⭐  
  Alice & Bob이 모듈형 로드맵을 갱신해 2030년 Carbon 시스템(AB-400 9개 연결)에서 물리 캣 큐비트 3,600개로 논리 큐비트 200개를 목표로 제시했다.
- **2026-11-16** [IBM, Fermilab, and NVIDIA Announce Plans for New Co-Design Platform to Accelerate the Development of Next-Generation, Modular Quantum Computers](https://newsroom.ibm.com/2026-11-16-ibm,-fermilab,-and-nvidia-announce-plans-for-new-co-design-platform-to-accelerate-the-development-of-next-generation,-modular-quantum-computers) — IBM Newsroom ⭐⭐⭐  
  SC26에서 IBM·페르미랩·NVIDIA가 NVIDIA DGX B200을 IBM Nighthawk 기반 양자컴퓨터와 같은 장소에 두는 모듈형 양자 공동설계 플랫폼 계획을 발표했다.
- **2026-11-11** [IBM Quantum Nighthawk Demonstrates New Levels of Speed and Quality, with Plans to Scale Beyond 1,000 Qubits in 2027](https://newsroom.ibm.com/2026-11-11-ibm-quantum-nighthawk-demonstrates-new-levels-of-speed-and-quality,-with-plans-to-scale-beyond-1,000-qubits-in-2027) — IBM Newsroom ⭐⭐⭐⭐ · [이슈 #50](https://github.com/litkhai/notes-on-quantum/issues/50)  
  IBM이 QDC 2026에서 차세대 프로세서 Nighthawk r3를 발표했다.
- **2026-11-10** [양자컴퓨터 개발 속도…큐비트 정보 유지시간 목표 조기 달성 (양자과학기술 플래그십 프로젝트 연례회의)](https://www.yna.co.kr/view/AKR20261109143700017) — 연합뉴스 / 과학기술정보통신부 ⭐⭐⭐  
  과기정통부가 양자 플래그십 프로젝트(3대 분야 26개 과제) 첫해 성과를 공유하는 연례회의를 열었다.
- **2026-11-10** [Reimei Powers Up to Help Japan Lead the Next Era of Discovery](https://www.quantinuum.com/blog/quantinuum-and-riken-announcement) — Quantinuum Blog ⭐⭐⭐  
  RIKEN과 퀀티누엄이 RIKEN의 양자컴퓨터 Reimei를 56큐비트 System Model H2로 업그레이드했다.
- **2026-11-06** [IBM Unveils Its Most Advanced Quantum Computer in Chicago](https://newsroom.ibm.com/2026-11-06-ibm-unveils-its-most-advanced-quantum-computer-in-chicago,-marking-a-milestone-for-illinoiss-quantum-future) — IBM Newsroom ⭐⭐⭐  
  IBM이 시카고대 Hyde Park Labs에 일리노이주 최초의 IBM Quantum System Two(Nighthawk 칩 기반)를 공개해 가동에 들어갔다.
- **2026-11-05** [ORNL, IBM and AMD launch new co-design platform for quantum error correction](https://www.ornl.gov/news/ornl-ibm-and-amd-launch-new-co-design-platform-for-quantum-error-correction/) — Oak Ridge National Laboratory ⭐⭐⭐  
  IBM·ORNL(양자과학센터)·AMD가 IBM 120큐비트 Nighthawk를 AMD GPU 기반 Umbra HPC와 같은 위치에 두는 오류정정 공동설계 플랫폼을 공개했다.
- **2026-11-03** [Universal Quantum launches the iQPU, a chip designed to take quantum computers to scale](https://universalquantum.com/knowledge-hub/universal-quantum-launches-the-iqpu-a-chip-designed-to-take-quantum-computers-to-scale) — Universal Quantum ⭐⭐⭐  
  유니버설 퀀텀이 400mm² 이상의 활성 영역을 가진 트랩드이온 집적 프로세서 iQPU를 공개했다.
- **2026-11-03** [Breakthrough at COMIQC: NVision Quantum succeeds in controlling molecular qubits](https://qci.dlr.de/en/breakthrough-at-comiqc-nvision-quantum-succeeds-in-controlling-molecular-qubits/) — DLR Quantum Computing Initiative ⭐⭐⭐  
  독일 NVision Quantum이 단일 유기 분자를 큐비트로 지정·결맞음 제어하고 빛과의 광학 인터페이스를 시연한 결과를 Nature에 발표했다(DLR QCI의 COMIQC 프로젝트).
- **2026-10-29** [IQM demonstrates entanglement across complete 54-qubit processor](https://investors.iqm.tech/news-releases/news-release-details/iqm-demonstrates-entanglement-across-complete-54-qubit-processor) — IQM ⭐⭐⭐  
  IQM이 54큐비트 Emerald 프로세서의 전체 큐비트를 GHZ 상태로 얽히게 했다고 발표했다.
- **2026-10-28** [A single-molecule spin–photon interface (Nature)](https://www.nature.com/articles/s41586-026-11147-6) — Nature / NVision ⭐⭐  
  NVision 연구진이 결정 호스트에 넣은 삼중항 바닥상태 카벤 분자로 개별 주소지정 가능한 단일 유기 분자 스핀-광자 인터페이스를 구현했다고 Nature에 발표했다.
- **2026-10-28** [PsiQuantum Unveils Optical Circuit Switch Technology Built on Advanced, Low-Loss Silicon Photonics Platform](https://www.businesswire.com/news/home/20261028890054/en/PsiQuantum-Unveils-Optical-Circuit-Switch-Technology-Built-on-Advanced-Low-Loss-Silicon-Photonics-Platform) — PsiQuantum (Business Wire) ⭐⭐  
  PsiQuantum이 양자컴퓨터용 저손실 실리콘 포토닉스 플랫폼으로 만든 8×8 광회로 스위치 시연품을 AI 데이터센터 GPU 네트워크용으로 공개했다.
- **2026-10-27** [Pasqal's neutral-atom processor uncovers quantum magnet behavior that theory did not predict](https://www.pasqal.com/newsroom/pasqals-neutral-atom-processor-uncovers-quantum-magnet-behavior-that-theory-did-not-predict/) — Pasqal ⭐⭐⭐  
  Pasqal이 256개(16×16) 루비듐 원자 배열로 2차원 횡장 이징 모델의 퀜치 동역학을 연구해 세 가지 이완 영역을 관측했다.
- **2026-10-23** [Fast but accurate – a new speed record for quantum gates](https://www.fz-juelich.de/en/news/archive/highlights/2026/speed-record-for-quantum-gates) — Forschungszentrum Jülich ⭐⭐  
  율리히연구소·아헨공대·쾰른대 연구진이 초전도 트랜스몬 큐비트에서 6.8나노초 단일 큐비트 게이트를 99.981%·99.989% 정확도로 구현했다(Nature Communications).
- **2026-10-23** [Beating the break-even point with autonomous quantum error correction (Nature Physics)](https://www.nature.com/articles/s41567-026-03486-y) — Nature Physics / USTC ⭐⭐⭐  
  중국과학기술대(USTC)·저장대 연구진이 단일 포획 이온의 다준위 스핀 상태와 공감 냉각을 이용해, 측정·피드백 없이 오류를 스스로 고치는 자율 양자 오류정정으로 손익분기점(break-even)을 넘었다고 Nature Physics에 발표했다.
- **2026-10-21** [Meter-scale quantum interconnects between large quantum processors (arXiv:2610.29986)](https://arxiv.org/abs/2610.29986) — arXiv / IBM Research ⭐⭐⭐  
  IBM이 120큐비트 Nighthawk R1 프로세서 2개를 80cm 초전도 알루미늄 동축 케이블 기반 L-커플러 4개로 연결해, 상태 전송 평균 충실도 99.00%(최고 99.29%)와 모듈 간 원거리 CZ 게이트 평균 94.75%(최고 96.42%)를 보고했다.
- **2026-10-20** [Alice & Bob shares first results from France's PROQCIMA quantum programme](https://alice-bob.com/newsroom/alice-bob-results/) — Alice & Bob ⭐⭐⭐  
  Alice & Bob이 프랑스 국방 양자 프로그램 PROQCIMA 1단계 결과로 캣 큐비트 시연기 3대(6큐비트 칩 2개·12큐비트 칩 1개)를 구축·운용했다고 밝혔다.
- **2026-10-19** [Quantinuum breaks error correction world record by 10x, validating path to fault tolerance](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-breaks-error-correction-world-record-10x-validating) — Quantinuum ⭐⭐⭐⭐ · [이슈 #37](https://github.com/litkhai/notes-on-quantum/issues/37)  
  퀀티누엄이 Helios에서 컬러 코드(거리 3·5·7, 논리 큐비트당 최대 37개 물리 큐비트)로 논리 충실도 99.9995%(신드롬 라운드당 논리 오류 5×10⁻⁶)를 달성해 자사 9월 기록보다 10배, 타 방식 최고치(구글 2024)보다 100배 낮은 오류를 보고했다.
- **2026-10-15** [Bringing the magic: Google breaks open a bottleneck in quantum computing](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/magic-state-cultivation-quantum-computing/) — Google (blog.google) ⭐⭐⭐⭐⭐ · [이슈 #14](https://github.com/litkhai/notes-on-quantum/issues/14)  
  구글 퀀텀 AI가 Willow 프로세서에서 '매직 스테이트 컬티베이션'을 실제 하드웨어로 구현해, 컬티베이션 없을 때 대비 오류를 약 40배 줄였다고 Science에 발표했다.
- **2026-10-15** [A path toward larger quantum processors (simultaneous high-fidelity single-qubit gates in a spin qubit array)](https://www.riken.jp/en/news_pubs/research_news/pr/2026/20261015_2/index.html) — RIKEN / Nature Physics ⭐⭐⭐  
  리켄 연구진이 마이크로파 선 하나를 공유하는 5큐비트 실리콘 스핀 배열에서, 최대 3개 큐비트를 동시에 구동해도 99.99% 이상의 단일 큐비트 게이트 충실도를 달성했다(5개 동시 구동 시 약 99.9%).
- **2026-10-15** [Quantum network entangles several atoms of different elements](https://www.physics.ox.ac.uk/news/quantum-network-entangles-several-atoms-different-elements) — University of Oxford (Physics) ⭐⭐⭐  
  옥스퍼드대가 두 원격 노드의 스트론튬·칼슘 이온을 이용해 최대 4개 원자에 걸친 혼합종 얽힘을 만들고, 자기장 잡음에 둔감한 칼슘 큐비트로 옮겨 얽힘을 10초 이상 보존했다(PRL 게재).
- **2026-10-15** [ORCA Computing launches PT-3, the first quantum computer built for commercial quantum advantage](https://orcacomputing.com/orca-computing-launches-pt-3-the-first-quantum-computer-built-for-commercial-quantum-advantage/) — ORCA Computing ⭐⭐⭐  
  영국 ORCA Computing이 상온 동작 광자 양자컴퓨터 PT-3를 출시하고 첫 시스템을 런던 Digital Realty 혁신랩에서 NVIDIA GPU와 함께 가동했다.
- **2026-10** [IonQ Achieves Record 1 kHz Quantum Interconnect Speed](https://www.ionq.com/news/ionq-demonstrates-world-first-quantum-memory-enhanced-interconnect-for-distributed-quantum-applications) — IonQ ⭐⭐⭐  
  IonQ가 Lightsynq 인수로 확보한 다이아몬드 SiV 양자메모리와 바륨 이온을 광자로 연결해 약 1.03kHz 속도로 벨 쌍(충실도 약 87.9%)을 생성했다.
- **2026-10** [Measuring higher-order bulk topology in a programmable quantum simulator (arXiv:2610.16046)](https://arxiv.org/abs/2610.16046) — arXiv / D-Wave ⭐⭐⭐  
  D-Wave 연구진이 Advantage2 초전도 어닐링 프로세서를 아날로그-디지털 방식으로 제어해 최대 728큐비트로 1·2·3차원 고차 위상절연체를 구현했다.
- **2026-09-24** [Infleqtion Achieves 30 Entangled Logical Qubits on Its Sqale Quantum Computer](https://ir.infleqtion.com/news-events/press-releases/detail/212/infleqtion-achieves-30-entangled-logical-qubits-on-its-sqale-quantum-computer) — Infleqtion IR ⭐⭐⭐⭐  
  Infleqtion이 중성원자 Sqale 시스템에서 물리 원자 80개(8개씩 10블록)로 논리 큐비트 30개를 얽힘 상태로 구현했다고 발표했다.
- **2026-09-14** [Breakeven demonstration of quantum low-density parity-check codes (arXiv:2606.06455)](https://arxiv.org/abs/2606.06455) — arXiv / IonQ ⭐⭐⭐⭐  
  IonQ 연구진이 40개 바륨 이온 체인 한 대에서 qLDPC·토릭·연접 코드 등 8종 오류정정 코드를 하드웨어 재구성 없이 시연했다.
- **2026-09-08** [IonQ Launches Superion Product Line (Superion 256)](https://www.ionq.com/news/ionq-launches-superion-product-line-industry-leading-upgradeable-platform-designed-to-scale-manufacturable-fault-tolerant-quantum-computing) — IonQ ⭐⭐⭐⭐  
  IonQ가 레이저 대신 칩 집적 전자제어(EQC)를 쓰는 6세대 256큐비트 플랫폼 Superion 256을 공개했다.
- **2026-09-02** [Experimental validation of a compact fault-tolerant architecture for trapped ions (C4-Helix, arXiv:2609.03194)](https://arxiv.org/pdf/2609.03194v1) — arXiv / Quantinuum ⭐⭐⭐⭐  
  퀀티누엄이 98큐비트 Helios에서 [[20,2,6]] C4-Helix 코드 기반 내결함성 아키텍처를 검증했다.
- **2026-09-02** [IBM Quantum Nighthawk r2—more circuits, faster](https://www.ibm.com/quantum/blog/nighthawk-r2) — IBM Quantum Blog ⭐⭐⭐⭐  
  IBM이 120큐비트 Nighthawk r2(ibm_phoenix)를 IBM Quantum Platform에 공개했다.
- **2026-08-31** [Xanadu Charts Path to Over 1,000 Logical Qubits by 2031](https://investors.xanadu.ai/news-releases/news-release-details/xanadu-charts-path-over-1000-logical-qubits-2031) — Xanadu IR ⭐⭐⭐  
  광자 기반 Xanadu가 2028~2029년 내결함성 달성, 2029년 최대 200 논리큐비트, 2030년 500, 2031년 1,000개 이상을 목표로 하는 로드맵을 발표했다.
- **2026-07-30** [IBM and The University of Chicago Demonstrate Quantum Advantage on Logical Circuits](https://newsroom.ibm.com/2026-07-30-ibm-and-the-university-of-chicago-demonstrate-quantum-advantage,-establishing-trusted-quantum-computation-on-logical-circuits) — IBM Newsroom ⭐⭐⭐⭐⭐ · [이슈 #15](https://github.com/litkhai/notes-on-quantum/issues/15)  
  IBM과 시카고대가 오류검출 인코딩된 70개 '논리' 큐비트로 2,415개 2큐비트 연산·468개 T게이트 회로를 약 15분 만에 실행하고, 충실도 하한을 인증하는 '도핑된 클리포드 샘플링'으로 양자우위를 주장했다.
- **2026-07-14** [PsiQuantum has a plan to make a massive quantum computer out of light](https://www.technologyreview.com/2026/07/14/1140356/psiquantum-plan-massive-quantum-computer-out-of-light/) — MIT Technology Review ⭐⭐⭐  
  MIT 테크놀로지 리뷰가 PsiQuantum의 광자 기반 대규모 양자컴퓨터 전략을 분석했다.
- **2026-06-11** [Pasqal Inaugurates Italy's First Neutral-Atom Quantum Computer (SOL)](https://www.pasqal.com/newsroom/pasqal-inaugurates-italys-first-neutral-atom-quantum-computer-third-pasqal-system-in-europe/) — Pasqal ⭐⭐⭐  
  Pasqal이 이탈리아 CINECA에 140큐비트 Orion QPU 'SOL'을 설치해 Leonardo 슈퍼컴퓨터와 통합했다.
- **2026-06-11** [Alice & Bob Unveils First Quantum System Available for Research Partners (Helium)](https://thequantuminsider.com/2026/06/11/alice-bob-unveils-first-quantum-system-available-for-research-partners/) — The Quantum Insider ⭐⭐⭐  
  Alice & Bob이 18 캣큐비트 칩 기반 온프레미스 연구용 'Helium' 시스템을 공개했다.
- **2026-06-10** [Improved quantum processor logical error rates via correction and detection](https://www.nature.com/articles/s41586-026-10628-y) — Nature ⭐⭐⭐⭐  
  마이크로소프트와 퀀티누엄이 이온트랩 QCCD 장치에서 12큐비트 코드와 16큐비트 테서랙트 컬러코드를 이용해 물리 기준 대비 논리 오류율을 11~800배 개선했다고 Nature에 발표했다.
- **2026-06-02** [Microsoft reveals new quantum chip made with AI (Majorana 2)](https://www.reuters.com/business/microsoft-reveals-new-quantum-chip-made-with-ai-says-it-will-have-systems-by-2026-06-02/) — Reuters ⭐⭐⭐⭐  
  마이크로소프트가 Build에서 납(Pb) 기반 InAs–Pb 테트론 소자를 쓴 Majorana 2를 공개하며 패리티 수명 약 20초(이전 ms 수준)를 주장하고 2029년 확장 가능한 양자컴퓨터를 목표로 제시했다.
- **2026-04-14** [Defect-Free 1024-Atom Registers: Scaling to 1000 Qubits](https://www.pasqal.com/blog/defect-free-1024-atom-registers-scaling-to-1000-qubits/) — Pasqal ⭐⭐⭐  
  Pasqal이 극저온 플랫폼에서 결함 없는 1,024원자 레지스터를 구현했다(95% 시행에서 결함 0.5% 미만).
- **2026-04-07** [Rigetti Announces General Availability of 108-Qubit System (Cepheus-1-108Q)](https://investors.rigetti.com/news-releases/news-release-details/rigetti-announces-general-availability-108-qubit-system) — Rigetti IR ⭐⭐⭐  
  Rigetti가 9큐비트 칩렛 12개를 연결한 108큐비트 Cepheus-1-108Q를 정식 출시했다.
- **2026-03-24** [Building superconducting and neutral atom quantum computers](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/) — Google (blog.google) ⭐⭐⭐⭐  
  구글 퀀텀 AI가 초전도에 더해 중성원자 양자컴퓨팅으로 연구 범위를 확장한다고 발표했다.
- **2026-03** [IBM Quantum Roadmap 2026 (updated March 2026)](https://www.ibm.com/roadmaps/quantum/2026/) — IBM ⭐⭐⭐  
  IBM이 2026년을 '첫 양자우위 사례' 해로 규정하고 Nighthawk 7,500게이트, 실시간 오류정정 디코더 시제품, Kookaburra 모듈 시연을 목표로 제시했다.
- **2026-02-25** [Computing with many encoded logical qubits beyond break-even (arXiv:2602.22211)](https://arxiv.org/abs/2602.22211) — arXiv / Quantinuum ⭐⭐⭐⭐  
  퀀티누엄이 98큐비트 Helios에서 아이스버그 코드 등 고효율 코드로 48~94개 논리 큐비트 연산을 물리 대비 우수한(손익분기 초과) 성능으로 시연했다.
- **2026** [Neutral Atom Quantum Computing: 2026's Big Leap](https://spectrum.ieee.org/neutral-atom-quantum-computing) — IEEE Spectrum ⭐⭐⭐  
  IEEE 스펙트럼은 2026년을 오류정정 '레벨2' 기계가 고객에게 전달되는 해로 전망했다.
- **2025-11-12** [IBM Delivers New Quantum Processors (Nighthawk, Loon), Software, and Algorithm Breakthroughs](https://newsroom.ibm.com/2025-11-12-ibm-delivers-new-quantum-processors,-software,-and-algorithm-breakthroughs-on-path-to-advantage-and-fault-tolerance) — IBM Newsroom ⭐⭐⭐⭐  
  IBM이 218개 튜너블 커플러를 갖춘 120큐비트 Nighthawk와 장거리 온칩 연결(c-coupler)로 내결함성 핵심 요소를 시연하는 실험용 Loon 프로세서를 공개했다.
- **2025-11-05** [Quantinuum Announces Commercial Launch of Helios](https://www.quantinuum.com/press-releases/quantinuum-announces-commercial-launch-of-new-helios-quantum-computer-that-offers-unprecedented-accuracy-to-enable-generative-quantum-ai-genqai) — Quantinuum ⭐⭐⭐⭐  
  퀀티누엄이 98큐비트 이온트랩 Helios를 상용 출시했다.
- **2025-10-22** [A verifiable quantum advantage (Quantum Echoes)](https://research.google/blog/a-verifiable-quantum-advantage/) — Google Research ⭐⭐⭐⭐⭐ · [이슈 #16](https://github.com/litkhai/notes-on-quantum/issues/16)  
  구글이 Willow에서 2차 OTOC(시간역순 상관함수)를 측정하는 'Quantum Echoes' 실험으로 검증 가능한 양자우위를 주장했다(Nature).
- **2025-10-21** [IonQ Achieves Landmark Result, Setting New World Record in Quantum Computing Performance (99.99% 2Q fidelity)](https://www.ionq.com/news/ionq-achieves-landmark-result-setting-new-world-record-in-quantum-computing) — IonQ ⭐⭐⭐⭐  
  IonQ가 전자 큐비트 제어(EQC) 시제품으로 2큐비트 게이트 충실도 99.99%를 달성했다고 발표했다.
- **2025-10-07** [Nobel Prize in Physics 2025 (macroscopic quantum tunnelling in circuits)](https://www.nobelprize.org/prizes/physics/2025/press-release/) — NobelPrize.org ⭐⭐⭐⭐  
  2025년 노벨물리학상은 전기회로에서 거시적 양자터널링과 에너지 양자화를 발견한 존 클라크, 미셸 드보레, 존 마티니스에게 돌아갔다.
- **2025-09** [Continuous operation of a coherent 3,000-qubit system](https://www.nature.com/articles/s41586-025-09596-6) — Nature (Harvard/MIT) ⭐⭐⭐⭐  
  하버드·MIT 연구진이 광격자 '컨베이어 벨트'로 원자를 초당 최대 30만 개 재장전해 3,000개 이상 큐비트를 2시간 넘게 연속 운용했다.
- **2025-09** [Caltech Team Sets Record with 6,100-Qubit Array](https://www.caltech.edu/about/news/caltech-team-sets-record-with-6100-qubit-array) — Caltech ⭐⭐⭐  
  칼텍이 광집게로 세슘 원자 큐비트 6,100개 이상 배열을 만들어 Nature에 발표했다.

<a id="market"></a>
## 2. 기업·투자·시장 동향 (정부 프로그램 포함)

### 핵심 시사점
- **2026년은 양자 '상장의 해'**: Infleqtion(NYSE, 2월)·Xanadu(3월)·Horizon(3월)·Quantinuum(나스닥 QNT, 6월, 기업가치 약 176억 달러)([Reuters](https://www.reuters.com/business/honeywells-quantinuum-valued-1763-billion-shares-rise-nasdaq-debut-2026-06-04/))·Pasqal(8월).
- **미 정부가 '지분 투자자'로 등장**: 상무부 CHIPS 20.13억 달러·9개사 지분 참여([NIST](https://www.nist.gov/news-events/news/2026/05/department-commerce-announces-letters-intent-9-companies-2-billion)), DARPA QBI Stage C 6개 팀([DARPA](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage)), DOE 2.15억 달러 Quantum Genesis Q.
- **IonQ의 공격적 M&A·자본조달**: SkyWater(약 18억 달러) 인수 완료, Elisity(최대 13억 달러) 인수 발표, 20억 달러 증자 → 매출 급증(2Q +287%)과 희석 우려가 공존([IonQ](https://ionq.com/news/ionq-to-acquire-elisity-to-accelerate-zero-trust-for-the-quantum-era)).
- **빅테크 장기 베팅 확대**: IBM 100억 달러+ 투자 약속과 2028~29년 실적 기여 전망([IBM](https://newsroom.ibm.com/2026-06-02-ibm-commits-more-than-10-billion-to-quantum-computing,-funding-its-roadmap-from-todays-leading-systems-to-the-worlds-first-fault-tolerant-quantum-computers)); 유럽에서도 OQC £2.6억·Quobly €1.15억 등 대형 라운드.
- **한국: 정책 본격화**: 2035 양자 종합계획·IonQ 공동연구센터 MOU([연합뉴스](https://en.yna.co.kr/view/AEN20260129007100320)), 서울·전남광주·부울경 양자클러스터 지정(2026-09-01)([연합뉴스](https://www.yna.co.kr/view/AKR20260901080100017)), KISTI 슈퍼컴 6호기+IonQ 하이브리드(2027 상반기).
- **(10월 2주 업데이트) 자금·정책 모두 가속**: Oratomic 누적 7.75억 달러([발표](https://www.oratomic.com/news/fundraise)), 국내 오큐티 140억원 프리A, 서울 13개국 퀀텀개발그룹(QDG) 회의, 과기정통부 '7대 SEED·K-문샷' 사업화 지원, 영국 7,800만 파운드 배정.
- **(10월 3주 업데이트) 공공 자금이 '지분·주권' 모델로**: 뉴욕시가 NYU 양자 팹(QFab)에 2,920만 달러를 대고 IP 수익 15%·이사회 자문석 확보([NYC](https://www.nyc.gov/mayors-office/news/2026/10/mayor-mamdani-announces-new-nyu-quantum-fabrication-facility--fi)), EU는 양자인터넷연합에 4,750만 유로([QuTech](https://qutech.nl/2026/10/16/qutech-coordinates-european-effort-to-build-worlds-first-full-stack-quantum-internet-prototype/)), 스페인은 인드라·SETT가 Qilimanjaro에 1,960만 유로 — 미 상무부 지분 참여에 이어 '공공이 지분을 갖는' 투자 방식이 확산.
- **(10월 4주 업데이트) 주·국가 단위 인프라 투자와 QEC 생태계 투자**: 뉴욕주가 스토니브룩 양자 허브 3억 달러 등 총 3.6억 달러를 재확인([NY](https://www.governor.ny.gov/news/governor-hochul-announces-new-study-highlighting-new-yorks-position-national-leader-quantum)), 한국은 KT·SK브로드밴드 컨소시엄으로 개방형 양자 테스트베드(QKD 전국 확대·해외 연동, 올해 74억 원)를 착수했다([연합뉴스](https://www.yna.co.kr/view/AKR20261021081600017)). NVIDIA의 Riverlane 전략 투자 계획([NVIDIA](https://blogs.nvidia.com/blog/uk-ecosystem-deployment/))과 QuantrolOx 1,200만 유로 등 제어·오류정정 '도구 계층'으로 자금이 이동.
- **(11월 1주 업데이트) 역대 최대 양자 M&A와 한국 정책금융 확대**: 인텔이 Classiq 인수를 발표했다(보도 기준 약 23억 달러, 역대 최대, 2027년 상반기 마감 예상)([Intel](https://www.intc.com/news-events/press-releases/detail/1784/intel-to-acquire-classiq-to-create-a-full-stack-quantum)). 한국은 국민성장펀드 지원 대상에 양자를 추가하는 산업은행법 시행령 개정을 입법예고했고([연합뉴스](https://www.yna.co.kr/view/AKR20261022061700002)), LG CNS·D-Wave는 서울 Qubits Asia에서 양자 최적화 협력 MOU를 맺었다([D-Wave](https://ir.dwavequantum.com/news/news-details/2026/LG-CNS-and-D-Wave-Announce-Strategic-Relationship-to-Advance-Quantum-Optimization-Adoption-in-South-Korea/default.aspx)). 이번 주 IonQ(11/5)·D-Wave·Rigetti(11/10) 3분기 실적 발표가 예정돼 있다.
- **상장 양자 기업 3분기 실적 상향**: IonQ 매출 1.738억 달러(+336%)·연 가이던스 5.05~5.15억 달러([IonQ](https://investors.ionq.com/news/news-details/2026/IonQ-Announces-Record-3Q26-Revenues-and-Raises-FY2026-Guidance-to-505---515-Million-as-Backlog-Grows-to-1-2-Billion/), SkyWater 매출 포함), 퀀티누엄 910만 달러·가이던스 3,100만~3,400만 달러([Quantinuum](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-reports-third-quarter-2026-results-and-raises-full)). 한국은 양자법 시행령 개정안 입법예고(11/4~11/9)로 11/20 시행 준비.
- **(11월 2주 업데이트) 반도체·소프트웨어 자본이 양자로 유입, 정부 지원은 본계약 단계로**: AMD가 PsiQuantum 지분 투자와 GPU·CPU·FPGA 공동설계를 발표했고([PsiQuantum/AMD](https://www.businesswire.com/news/home/20261112481657/en/PsiQuantum-and-AMD-Collaborate-to-Build-the-Computing-Foundation-for-Utility-Scale-Quantum-Computing)), Q-CTRL은 2.9억 달러 시리즈 C로 소프트웨어 양자 기업 최대 투자를 기록했다([Q-CTRL](https://q-ctrl.com/blog/q-ctrl-secures-us-290-million-series-c-funding-led-by-salesforce-ventures-to-accelerate-the-convergence-of-quantum-and-ai)). D-Wave(매출 450만 달러, 누적 수주 +611%)·리게티(매출 141만 달러, 연 2,000만 달러 전망)는 IonQ 대비 매출 규모 격차가 뚜렷했다. 상무부 CHIPS 지원은 D-Wave·Atom Computing 등 본계약으로 전환 중이며, 미 CUSP 예비 보고서와 EU 양자법 초안(EU 기업 우대·PQC 조달 의무)은 '산업·공급망 주권' 경쟁을 예고한다. 한국 양자기술산업법 개정안은 11/20 시행.
- **(11월 3주 업데이트) 법·제도 단계로 넘어간 한국, 일정이 밀린 EU**: 개정 양자기술산업법이 11월 20일 시행돼 공공기관 양자보안 전환계획 의무·우선구매·공급망·규제특례가 발효됐다([법제처](https://law.go.kr/LSW/lsRvsRsnListP.do?chrClsCd=010202&lsId=014525&lsRvsGubun=all)). EU 양자법 제안은 11월 24일로 연기됐고([MLex](https://www.mlex.com/mlex/articles/2549947/eu-quantum-act-proposal-delayed-to-nov-24)), 브라질은 중국 CETC 양자컴퓨터 2대를 들여오는 등 하드웨어 확보 경로가 지정학적으로 갈라지고 있다. 기업 측에선 SEALSQ–QuintessenceLabs 인수 의향 등 양자보안 수직통합이 이어졌다.
- **(11월 4주 업데이트) EU 양자법 공식 제안, 한국은 '국가대표 양자컴' 제조 챌린지**: EU 집행위가 11/25 양자법(COM(2026) 965)을 제안해 공급망 모니터링·PQC 전환·Sovereign Tech Equity Fund를 묶었으나 고정 예산은 없고 의회·이사회 논의가 남았다([EC](https://digital-strategy.ec.europa.eu/en/news/commission-proposes-quantum-act-and-new-sovereign-tech-equity-fund-strengthen-europes-industrial)). 한국은 민간 컨소시엄 두 팀이 3년간 풀스택 양자컴 2대를 만드는 약 990억 원 사업을 준비 중이고([한국일보](https://www.hankookilbo.com/news/article/A2026112515120001453)), IQM 54큐비트가 QAI 서울 데이터센터에 들어간다([TQI](https://thequantuminsider.com/2026/11/25/iqm-deploy-54-qubit-quantum-computer-south-korea-data-centre/)). 미국은 Diraq CHIPS 3,800만 달러 확정 등 실리콘 스핀 진영 지원이 이어졌다.
- **(12월 1주 업데이트) 국가 조달형 프로그램과 대형 투자**: 영국 ProQure 1단계가 11개사에 1.4억 파운드를 배정했고(IonQ 256큐비트·Infleqtion 1,000큐비트 등)([GOV.UK](https://www.gov.uk/government/news/britains-quantum-pioneers-backed-to-kickstart-new-era-of-reindustrialisation)), 콴델라가 1.3억 유로를 유치해 한국 공급 확대를 예고([전자신문](https://www.etnews.com/20261202000284)). 한국은 '국산 양자컴퓨터 그랜드 제조 챌린지'(3년 427.9억원, 5개 과제 내외)를 공식 공고([과기정통부](https://www.msit.go.kr/bbs/view.do?bbsSeqNo=100&mId=311&mPid=121&nttSeqNo=3186918&sCode=user)).
- **(12월 2주 업데이트) 대형 투자·상용 납품과 함께 '수출통제'가 새 변수로**: Atom Computing 3.55억 달러 시리즈 D(기업가치 약 60억 달러)([Business Wire](https://www.businesswire.com/news/home/20261208853186/en/Atom-Computing-Raises-%24355-Million-Series-D-at-a-%246-Billion-Post-Money-Valuation-Following-Record-Year-of-Commercial-and-Technical-Milestones)), 구글의 첫 상용 온프레미스 계약(MIT)([Google](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/google-quantum-computer-mit/)), D-Wave의 국방 기업 Davidson 인수가 이어졌다. 동시에 미 BIS가 대형 헬륨 냉동기·Cryo-ECAD 등에 전 세계 수출허가를 의무화(12/15 시행)해 공급망 리스크가 커졌다([Federal Register](https://www.federalregister.gov/public-inspection/2026-25447/implementation-of-certain-controls-on-critical-quantum-and-semiconductor-technologies)).
- **(12월 3주 업데이트) 한국 '국산 양자컴 완제품' 챌린지·미국 광자 공급망 투자**: 과기정통부가 기업 주도 '국산 양자컴퓨터 그랜드 제조챌린지'에 2027~2029년 국비 866억 원(총 990억 원)을 투입하고 내년 상반기 양자 클러스터 2곳을 추가 지정하기로 했다([연합뉴스](https://www.yna.co.kr/view/AKR20261216174851017)). 퀀티누엄은 2029년 Apollo·2030년대 Lumos용 미국 집적 광자 공급망 확보를 위해 Monarch Quantum에 4,000만 달러(+2,000만 달러 옵션)를 전략 투자했고([Quantinuum](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-announces-strategic-investment-monarch-quantum)), IQM은 영국 ProQure 1,400만 파운드 컨소시엄 주관·에든버러 R&D 허브를 발표했으며([IQM](https://iqm.tech/press-releases/iqm-selected-to-lead-gbp-14-million-quantum-computing-consortium-as-part-of-uk-governments-proqure-program-announces-plans-to-open-a-new-rd-hub-in-edinburgh-to-support-the-project/)), 미 NSF는 3,300만 달러 Quantum+X 챌린지를 출범했다([QCR](https://quantumcomputingreport.com/u-s-national-science-foundation-launches-33-million-quantumx-grand-research-challenge-with-eight-industry-partners/)).
- **(12월 4주 업데이트) 연말 '국가 주권형' 투자와 아시아 배치 확대**: 캐나다는 퀀텀 챔피언스 2단계 최대 2억 캐나다달러([Canada](https://www.canada.ca/en/innovation-science-economic-development/news/2026/12/canada-advances-to-next-phase-of-quantum-champions-program-to-strengthen-sovereign-computing-capabilities.html)), 이스라엘은 2.5억 셰켈 규모 다중 방식 국가 양자센터(QUARC-IL)를 확정했다([Ctech](https://www.calcalistech.com/ctechnews/article/bjcufetwme)). Pasqal은 베트남 FPT에 140큐비트 시스템을 팔아 아시아 첫 상용 판매를 기록했다([Pasqal](https://www.pasqal.com/newsroom/pasqal-and-fpt-to-deploy-vietnams-first-100-qubit-quantum-computer-and-advance-the-quantum-computing-ecosystem-across-asia/)). 한국은 양자기술산업법 시행령 개정(12/23 공포·시행, 핵심기반시설 양자사업 영향평가·규제특례·국방 지원)([법령](https://www.law.go.kr/LSW/lsRvsDocListP.do?chrClsCd=010202&lsId=014760&lsRvsGubun=all))과 서울시 631억 원 QX 전략([연합뉴스](https://www.yna.co.kr/view/AKR20261221100900004))으로 제도·지역 기반을 갖췄다.

### 항목 (최신순)
- **2026-12-23** [양자과학기술 및 양자산업 육성에 관한 법률 시행령 일부개정령 공포·시행 (대통령령 제36967호)](https://www.law.go.kr/LSW/lsRvsDocListP.do?chrClsCd=010202&lsId=014760&lsRvsGubun=all) — 국가법령정보센터 ⭐⭐⭐⭐ · [이슈 #89](https://github.com/litkhai/notes-on-quantum/issues/89)  
  개정 양자기술산업법(11/20 시행)의 위임사항을 정한 시행령 일부개정령이 12월 23일 국무회의를 거쳐 공포·시행됐다.
- **2026-12-23** [Israel invests $75 million in national quantum computing center](https://www.calcalistech.com/ctechnews/article/bjcufetwme) — Ctech (Calcalist) ⭐⭐⭐  
  이스라엘 혁신청이 QUARC-IL 컨소시엄(하다사 의료원·히브리대·IAI·바일란대·QuamCore 등)을 국가 양자컴퓨팅 센터 사업자로 선정했다.
- **2026-12-22** [Infleqtion to Acquire Rydberg Technologies, Accelerating the Commercialization of Quantum RF Sensing](https://infleqtion.com/newsroom/announcements/infleqtion-to-acquire-rydberg-technologies/) — Infleqtion ⭐⭐⭐  
  Infleqtion(NYSE: INFQ)이 미시간주 앤아버의 Rydberg Technologies와 베를린 계열사 Rydberg Photonics를 인수하는 최종 계약을 체결했다.
- **2026-12-22** [448th Supply Chain Management Wing, Quantum Research Sciences and IBM Achieve Historic Milestone: Deployment of the World’s First Commercial Quantum Computing Solution](https://quantumcomputingreport.com/448th-supply-chain-management-wing-quantum-research-sciences-and-ibm-achieve-historic-milestone-deployment-of-the-worlds-first-commercial-quantum-computing-solution/) — Quantum Computing Report (USAF announcement) ⭐⭐⭐  
  미 공군 틴커 기지 제448 공급망관리비행단이 Quantum Research Sciences의 'Q-AIM'을 IBM 양자컴퓨터에서 실행해 간헐 수요 예비부품의 구매·수리 결정을 내리는 운영 배치를 발표했다.
- **2026-12-21** [신약 개발·반도체 설계에 양자기술 활용…서울시, 631억원 투입](https://www.yna.co.kr/view/AKR20261221100900004) — 연합뉴스 ⭐⭐⭐  
  서울시가 '양자기술산업 중장기 발전전략'을 발표하고 2030년까지 631억원을 투입해 바이오·금융·AI 산업에 양자기술을 접목하는 양자전환(QX)을 추진한다.
- **2026-12-21** [Canada advances to next phase of Quantum Champions Program to strengthen sovereign computing capabilities](https://www.canada.ca/en/innovation-science-economic-development/news/2026/12/canada-advances-to-next-phase-of-quantum-champions-program-to-strengthen-sovereign-computing-capabilities.html) — Government of Canada (ISED) ⭐⭐⭐  
  캐나다 정부가 국방산업전략의 일환인 '캐나다 퀀텀 챔피언스 프로그램' 2단계를 발표하고 최대 2억 캐나다달러의 기여금을 제안했다.
- **2026-12-21** [Pasqal and FPT to Deploy Vietnam’s First 100+ Qubit Quantum Computer and Advance the Quantum Computing Ecosystem Across Asia](https://www.pasqal.com/newsroom/pasqal-and-fpt-to-deploy-vietnams-first-100-qubit-quantum-computer-and-advance-the-quantum-computing-ecosystem-across-asia/) — Pasqal ⭐⭐⭐  
  Pasqal과 베트남 FPT가 7년 전략 계약을 체결해 140큐비트 중성원자 시스템 'Orion Gamma'를 FPT AI 팩토리에 배치·매각하기로 했다(2027년 가동 예정).
- **2026-12-21** [Huayi Quantum raises hundreds of millions of yuan for trapped-ion quantum computers](https://technode.com/2026/12/21/huayi-quantum-raises-hundreds-of-millions-of-yuan-for-trapped-ion-quantum-computers/) — TechNode ⭐⭐  
  칭화대 돤루밍 원사가 창업한 이온트랩 양자컴퓨터 기업 화이양자(HyQ)가 선전창업투자·화쿵기금 공동 주도로 수억 위안 규모 시리즈 B를 마쳤다.
- **2026-12-18** [Quantum Art and MegazoneCloud Establish Strategic Partnership to Bring Commercial Quantum Computing to the Republic of Korea](https://www.prnewswire.com/news-releases/quantum-art-and-megazonecloud-establish-strategic-partnership-to-bring-commercial-quantum-computing-to-the-republic-of-korea-302972357.html) — PR Newswire ⭐⭐  
  이스라엘 이온트랩 기업 Quantum Art와 메가존클라우드가 서울에서 MOU를 체결하고, 메가존클라우드의 8,000여 기업·연구·공공 고객에게 Quantum Art 하드웨어를 QaaS 형태로 제공하기로 했다.
- **2026-12-17** [2029년 '국산 양자컴' 완제품 내놓는다…정부, 866억 지원(종합)](https://www.yna.co.kr/view/AKR20261216174851017) — 연합뉴스 ⭐⭐⭐⭐ · [이슈 #79](https://github.com/litkhai/notes-on-quantum/issues/79)  
  과기정통부가 '7대 SEED 양자 산업계 간담회'(삼성전자·LG전자 등 13개 기업 참석)에서 기업 주도 '국산 양자컴퓨터 그랜드 제조챌린지'를 발표했다.
- **2026-12-17** [Google Selects Seven Research Projects to Explore Quantum Technology’s Role in Biology and Medicine](https://thequantuminsider.com/2026/12/17/google-selects-seven-research-projects-to-explore-quantum-technologys-role-in-biology-and-medicine/) — The Quantum Insider ⭐⭐  
  구글이 미국 5개 대학에 걸친 7개 연구 프로젝트를 선정해 양자컴퓨팅·양자센싱·AI가 생물학적 과정 이해와 의학·헬스케어 발전에 기여할 수 있는 응용 가능성을 탐구한다.
- **2026-12-16** [US Air Force Opens Search for Fundamentally New Qubit Designs](https://thequantuminsider.com/2026/12/16/us-air-force-opens-search-for-fundamentally-new-qubit-designs/) — The Quantum Insider ⭐⭐  
  미 공군(USAF)이 내결함성 양자컴퓨팅을 뒷받침할 근본적 신규 큐비트 설계를 발굴하기 위해 최대 8개 실험 연구 과제에 연 50만 달러(3년간)를 지원하는 공모를 개시했다.
- **2026-12-15** [Quantinuum Announces Strategic Investment in Monarch Quantum to Strengthen U.S. Supply Chain for Utility-Scale Quantum Computing](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-announces-strategic-investment-monarch-quantum) — Quantinuum IR ⭐⭐⭐⭐ · [이슈 #82](https://github.com/litkhai/notes-on-quantum/issues/82)  
  퀀티누엄이 광자 부품 기업 Monarch Quantum에 4,000만 달러 규모의 선순위 담보 전환사채(추가 2,000만 달러 옵션 포함)로 전략 투자했다.
- **2026-12-15** [IQM selected to lead GBP 14 million quantum computing consortium as part of UK Government’s ProQure program, announces plans to open a new R&D hub in Edinburgh](https://iqm.tech/press-releases/iqm-selected-to-lead-gbp-14-million-quantum-computing-consortium-as-part-of-uk-governments-proqure-program-announces-plans-to-open-a-new-rd-hub-in-edinburgh-to-support-the-project/) — IQM ⭐⭐⭐  
  핀란드 초전도 양자컴퓨터 기업 IQM이 영국 정부 ProQure 프로그램 1단계에서 1,400만 파운드 규모 컨소시엄 주관사로 선정됐으며, 프로젝트를 지원할 영국 에든버러 신규 R&D 허브 개설 계획을 발표했다.
- **2026-12-14** [Egypt Reveals National Quantum Strategy, Targets Regional Leadership by 2030](https://thequantuminsider.com/2026/12/14/egypt-reveals-national-quantum-strategy-targets-regional-leadership-by-2030/) — The Quantum Insider ⭐⭐  
  이집트가 첫 국가 양자기술 4개년 전략을 공개하고, 국가 하이브리드 양자-고전 컴퓨팅 플랫폼 구축 등 13개 이니셔티브를 통해 2030년까지 중동·아프리카 지역 양자 허브 도약을 목표로 제시했다.
- **2026-12-11** [Implementation of Certain Controls on Critical Quantum and Semiconductor Technologies](https://www.federalregister.gov/public-inspection/2026-25447/implementation-of-certain-controls-on-critical-quantum-and-semiconductor-technologies) — Federal Register (BIS) ⭐⭐⭐⭐⭐ · [이슈 #72](https://github.com/litkhai/notes-on-quantum/issues/72)  
  미 상무부 산업안보국(BIS)이 4.5K에서 1,500W 이상 냉각하는 대형 헬륨 냉동 시스템, 극저온 칩 설계 소프트웨어(Cryo-ECAD), 초안정 공진 캐비티, 후면 전력공급 소프트웨어·기술에 대해 전 세계 대상 개별 수출허가 요건을 신설하는 잠정 최종 규칙을 공개했다(12/11 공람, 12/15 관보 게재와 동시 시행, 60일 의견수렴).
- **2026-12-10** [IBM Showcases Scale of its Quantum Business; Projects Annual Revenue Potential of $30 Billion Within a Decade](https://newsroom.ibm.com/2026-12-10-ibm-showcases-scale-of-its-quantum-business-projects-annual-revenue-potential-of-30-billion-within-a-decade) — IBM Newsroom ⭐⭐⭐  
  IBM이 투자자 행사에서 2030년까지 연간 약 50억 달러 수주(book of business), 10년 내 연 300억 달러 양자 매출 잠재력을 제시했다.
- **2026-12-10** [U.S. National Science Foundation Launches $33 Million Quantum+X Grand Research Challenge With Eight Industry Partners](https://quantumcomputingreport.com/u-s-national-science-foundation-launches-33-million-quantumx-grand-research-challenge-with-eight-industry-partners/) — Quantum Computing Report ⭐⭐⭐  
  미국 국립과학재단(NSF)이 행정명령 14413에 맞춰 8개 산업 파트너와 함께 3년간 3,300만 달러 규모의 'Quantum+X' 그랜드 리서치 챌린지를 출범했다.
- **2026-12-09** [Bringing a Google quantum computer to MIT's campus](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/google-quantum-computer-mit/) — Google Blog ⭐⭐⭐⭐ · [이슈 #73](https://github.com/litkhai/notes-on-quantum/issues/73)  
  구글 퀀텀 AI가 첫 상용 온프레미스 양자컴퓨터 계약을 MIT와 체결했다.
- **2026-12-09** [PsiQuantum and GlobalFoundries expand silicon photonics partnership to advance utility-scale quantum computing](https://gf.com/news-and-events/news/psiquantum-and-globalfoundries-expand-silicon-photonics-partnership-to-advance-utility-scale-quantum-computing/) — GlobalFoundries ⭐⭐⭐  
  PsiQuantum과 GlobalFoundries가 실리콘 포토닉스 파트너십을 3년 연장·확대했다.
- **2026-12-08** [Atom Computing Raises $355 Million Series D at a $6 Billion Post-Money Valuation](https://www.businesswire.com/news/home/20261208853186/en/Atom-Computing-Raises-%24355-Million-Series-D-at-a-%246-Billion-Post-Money-Valuation-Following-Record-Year-of-Commercial-and-Technical-Milestones) — Business Wire (Atom Computing) ⭐⭐⭐⭐ · [이슈 #71](https://github.com/litkhai/notes-on-quantum/issues/71)  
  중성원자 기업 Atom Computing이 USIT 주도로 3억 5,500만 달러 시리즈 D를 유치하며 투자 후 기업가치 약 60억 달러를 인정받았다.
- **2026-12-08** [D-Wave Announces Agreement to Acquire Davidson Technologies, Inc.](https://ir.dwavequantum.com/news/news-details/2026/D-Wave-Announces-Agreement-to-Acquire-Davidson-Technologies-Inc-/default.aspx) — D-Wave ⭐⭐⭐⭐ · [이슈 #74](https://github.com/litkhai/notes-on-quantum/issues/74)  
  D-Wave가 미 국방부·항공우주 고객을 둔 헌츠빌 소재 Davidson Technologies를 인수하는 주식매매계약을 체결했다.
- **2026-12-08** [Quobly Expands Series A to €140 Million ($152 Million)](https://www.quobly.io/press-releases/quobly-expands-series-a-to-e140-million-152-million-to-accelerate-commercialization-of-its-silicon-based-quantum-computer/) — Quobly ⭐⭐⭐  
  프랑스 실리콘 스핀 큐비트 기업 Quobly가 시리즈 A를 2,500만 유로 증액해 총 1억 4,000만 유로로 확대했다.
- **2026-12-07** [Nord Quantique More Than Doubles Series A to US$64M as Additional Investors Join](https://www.nordquantique.com/articles/nord-quantique-more-than-doubles-series-a-to-us64m-as-additional-investors-join/) — Nord Quantique ⭐⭐⭐  
  캐나다 보소닉 큐비트 기업 Nord Quantique가 시리즈 A 2차 클로징으로 총 6,400만 달러(기존 3,000만 달러 포함)를 확보했다.
- **2026-12-07** [IonQ and Notch Compute Sign a Multi-Year, Multi-Product Agreement to Bring Quantum Computing, Networking, and Sensing to Utah](https://www.ionq.com/news/ionq-and-notch-compute-sign-a-multi-year-multi-product-agreement-to-bring-quantum-computing-networking-and-sensing-to-utah) — IonQ ⭐⭐⭐  
  IonQ가 Notch Compute와 3년 다제품 계약을 맺고 유타주에 100큐비트 Tempo 온프레미스 시스템, QKD 보안 연구실, Evergreen-30 광시계, 인력 양성 프로그램을 구축한다.
- **2026-12-06** [UK Government Selects Infleqtion to Advance Utility Scale Quantum Computing as Part of Flagship ProQure Programme](https://infleqtion.com/newsroom/announcements/uk-selects-infleqtion-for-proqure-quantum-computing/) — Infleqtion ⭐⭐  
  Infleqtion이 ProQure 1단계 계약 1,400만 파운드를 받아 영국에서 물리 큐비트 1,000개 규모의 차세대 Sqale 중성원자 양자컴퓨터를 구축한다.
- **2026-12-05** [Britain's quantum pioneers backed to kickstart new era of reindustrialisation (ProQure Phase 1)](https://www.gov.uk/government/news/britains-quantum-pioneers-backed-to-kickstart-new-era-of-reindustrialisation) — GOV.UK (DSIT) ⭐⭐⭐⭐ · [이슈 #67](https://github.com/litkhai/notes-on-quantum/issues/67)  
  영국 정부가 ProQure 프로그램 1단계로 영국 기반 11개 기업에 1억 4천만 파운드 이상을 배정해 차세대 양자컴퓨터 기술·설계·제조 공정 확대와 독립 평가 테스트베드 구축을 지원한다.
- **2026-12-05** [Rigetti Wins UK Government Contract to Deliver Full-Stack Quantum Computing Testbed](https://investors.rigetti.com/news-releases/news-release-details/rigetti-wins-uk-government-contract-deliver-full-stack-quantum) — Rigetti ⭐⭐  
  리게티 영국 법인이 ProQure 1단계에 선정돼 2년간 최대 850만 파운드 계약으로 칩렛 기반 108큐비트 풀스택 시스템을 테스트베드로 공급한다.
- **2026-12-04** [2027년도「국산양자컴퓨터 그랜드 제조 챌린지」사업 신규과제 공모](https://www.msit.go.kr/bbs/view.do?bbsSeqNo=100&mId=311&mPid=121&nttSeqNo=3186918&sCode=user) — 과학기술정보통신부 ⭐⭐⭐  
  과기정통부가 '국산 양자컴퓨터 그랜드 제조 챌린지' 신규과제를 공모했다(공고 제2026-1137호).
- **2026-12-03** [planqc raises Series B led by Scaleup Europe Fund to scale neutral-atom quantum computers](https://tech.eu/2026/12/03/planqc-raises-series-b-led-by-scaleup-europe-fund-to-scale-neutral-atom-quantum-computers) — Tech.eu ⭐⭐  
  독일 중성원자 기업 planqc가 Scaleup Europe Fund(EQT 운용)·Artal Group·Firgun Ventures 공동 주도로 시리즈 B 1차 마감을 발표했다.
- **2026-12-03** [Atom Computing Expands Boulder Presence to Accelerate the Commercialization of Utility-Scale Quantum Computing](https://www.businesswire.com/news/home/20261203571641/en/Atom-Computing-Expands-Boulder-Presence-to-Accelerate-the-Commercialization-of-Utility-Scale-Quantum-Computing) — Business Wire ⭐⭐  
  Atom Computing이 볼더 Flatiron Park 등에 약 7만 3천 제곱피트를 임차해 향후 5년간 볼더 사업에 약 2억 달러를 투입하고 200개 이상 일자리를 만들 계획이라고 밝혔다.
- **2026-12-02** [콴델라, 1900억원 투자 유치…한국 등 양자컴퓨터 공급 확대](https://www.etnews.com/20261202000284) — 전자신문 ⭐⭐⭐⭐ · [이슈 #68](https://github.com/litkhai/notes-on-quantum/issues/68)  
  프랑스 광자 양자컴퓨팅 기업 콴델라가 1억 3천만 유로(약 1,915억원)를 유치했다.
- **2026-12** [IonQ Selected for UK ProQure Program to Build 256-Qubit System](https://www.ionq.com/news/ionq-selected-for-uks-proqure-national-quantum-computing-programme-becomes-only-company-with-validation-from-multiple-uk-and-u-s-national-quantum-programs) — IonQ ⭐⭐⭐  
  IonQ가 ProQure 1단계에서 24개월간 1,290만 파운드를 받아 옥스퍼드에서 256큐비트 이온트랩 시스템 OCTET을 설계·구축하고 국립양자컴퓨팅센터(NQCC)에서 운영한다.
- **2026-12** [IQM to deploy Türkiye's largest quantum computer as the country builds its quantum capabilities](https://iqm.tech/press-releases/iqm-to-deploy-turkiyes-largest-quantum-computer-as-the-country-builds-its-quantum-capabilities/) — IQM ⭐⭐  
  튀르키예 TÜBİTAK이 IQM의 54큐비트 초전도 시스템 Radiance R3를 온프레미스로 도입한다.
- **2026-12** [IQM Quantum Computers raises EUR 82.5 million in its first share offering on Nasdaq Helsinki](https://iqm.tech/press-releases/iqm-quantum-computers-raises-eur-82-5-million-in-its-first-share-offering-on-nasdaq-helsinki-to-accelerate-its-path-to-fault-tolerant-quantum-computing/) — IQM ⭐⭐⭐  
  IQM이 나스닥 헬싱키 상장 후 첫 지분 발행으로 자사주 1,050만 주를 주당 7.86유로에 매각해 8,250만 유로를 조달했다.
- **2026-11-30** [Rigetti announces $15M investment in Riverlane to accelerate quantum error correction R&D](https://www.rigetti.com/news/rigetti-announces-15m-investment-in-riverlane-to-accelerate-quantum-error-correction-r-d) — Rigetti Computing ⭐⭐⭐  
  리게티가 Riverlane의 1.4억 달러 시리즈 D에 1,500만 달러를 투자해 소수 지분을 확보하고, Riverlane의 실시간 오류정정 시스템 Deltaflow를 자사 Cepheus-1-108Q에 통합한다.
- **2026-11-30** [SDT-아이온큐, 전략적 투자 추진…양자업계 초미 관심](https://zdnet.co.kr/view/?no=20261127193423) — ZDNet Korea ⭐⭐  
  SDT와 IonQ가 전략적 투자 방안을 협의 중이라고 지디넷코리아가 업계를 인용해 보도했다.
- **2026-11-27** [Equal1 Selected to Advance in EIC STEP Scale Up Program for Potential Equity Investment of up to €30 Million](https://www.equal1.com/insights/equal1-selected-to-advance-in-eic-step-scale-up-program-for-potential-equity-investment-of-up-to-eu30-million) — Equal1 ⭐⭐  
  아일랜드 실리콘 양자컴퓨팅 기업 Equal1이 EIC Fund STEP Scale Up 실사 단계에 선정돼 최대 3,000만 유로 지분투자 가능성을 얻었다(최종 투자 결정 아님).
- **2026-11-26** ['국가대표 양자컴' 만들 기업 뽑는다… 3년 내 2대 개발 추진](https://www.hankookilbo.com/news/article/A2026112515120001453) — 한국일보 ⭐⭐⭐⭐  
  과기정통부가 내년 예산 확정 후 '국산 양자컴퓨터 그랜드 제조 챌린지'를 공고해 1월 컨소시엄 1차 선정, 6월 본평가로 두 팀을 뽑아 3년 안에 풀스택(QPU·제어장치·운영SW) 양자컴퓨터 2대를 개발한다(한국일보 단독).
- **2026-11-26** [SAP and planqc: Quantum Computing in Business Processes](https://news.sap.com/2026/11/sap-planqc-bring-quantum-computing-business-processes/) — SAP News Center ⭐⭐  
  SAP와 planqc가 SAP 물류 워크플로를 클라우드 인터페이스로 planqc 중성원자 양자 환경에 연결해 음료 트럭 적재 최적화를 시뮬레이터로 라이브 시연했고, 2027년부터 실제 하드웨어에서 업무 시나리오를 시험한다(하드웨어 성능·고전 대비 결과는 아직 없음).
- **2026-11-26** [Standard Chartered expands quantum computing research programme following successful research phase](https://www.sc.com/en/press-release/standard-chartered-expands-quantum-computing-research-programme-following-successful-research-phase/) — Standard Chartered ⭐⭐  
  스탠다드차타드가 싱가포르 MAS 지원 1년차 연구를 마치고 OQC·Quantinuum·Rigetti·Qubitra와 언어모델·시계열 예측·파생상품 가격결정 양자 연구를 확대한다.
- **2026-11-25** [Commission proposes Quantum Act and new Sovereign Tech Equity Fund to strengthen Europe's industrial capacity and security](https://digital-strategy.ec.europa.eu/en/news/commission-proposes-quantum-act-and-new-sovereign-tech-equity-fund-strengthen-europes-industrial) — European Commission (Digital Strategy) ⭐⭐⭐⭐⭐ · [이슈 #58](https://github.com/litkhai/notes-on-quantum/issues/58)  
  EU 집행위원회가 11/25 양자법(Quantum Act, COM(2026) 965) 규정안을 공식 제안했다(11/18→11/24 연기 끝 발표).
- **2026-11-25** [IQM to Deploy 54-Qubit Quantum Computer at South Korean Data Centre](https://thequantuminsider.com/2026/11/25/iqm-deploy-54-qubit-quantum-computer-south-korea-data-centre/) — The Quantum Insider (IQM press release) ⭐⭐⭐  
  IQM이 한국 양자-AI 데이터센터 기업 QAI로부터 54큐비트 Radiance R3 온프레미스 시스템을 수주해 2027년 말까지 서울 데이터센터에 설치한다.
- **2026-11-25** [Atomqubic secures over 100 million yuan angel round led by Legend Star](https://eu.36kr.com/en/p/4084553221630343) — 36Kr ⭐⭐  
  중국 중성원자 기업 원자심광(Atomqubic)이 레전드스타·상하이 미래산업기금 주도로 1억 위안 이상 엔젤 투자를 유치했다.
- **2026-11-24** [Department of Commerce Announces Finalization of CHIPS R&D Award with Diraq](https://www.nist.gov/news-events/news/2026/11/department-commerce-announces-finalization-chips-rd-award-diraq) — NIST ⭐⭐⭐  
  미 상무부가 실리콘 스핀 양자컴퓨팅 기업 Diraq에 최대 3,800만 달러 CHIPS R&D 지원을 최종 확정했다(의향서→본계약).
- **2026-11-24** [QuEra Computing Joins Harvard-Led, $12 Million DOE Project to Design AI-Driven Error Correction](https://www.quera.com/press-releases/quera-computing-joins-harvard-led-12-million-doe-project-to-design-ai-driven-error-correction-for-fault-tolerant-quantum-computing) — QuEra Computing ⭐⭐⭐  
  QuEra가 DOE Genesis Mission 2단계 과제(1,200만 달러)인 하버드 주도 ASQC에 참여해, AI로 과학 응용별 맞춤 오류정정 코드·디코더를 설계하고 자사 중성원자 장비와 하버드·MIT 시스템에서 시험한다.
- **2026-11-24** [Quantum eMotion Closes Plurilock Acquisition](https://www.quantumemotion.com/press-release/149/quantum-emotion-closes-plurilock-acquisition-adding-commercial-scale-and-a-customer-base-across-can) — Quantum eMotion ⭐⭐  
  퀀텀이모션(QeM)이 사이버보안 기업 Plurilock 지분 전량 인수를 마무리했다(암묵 거래가치 약 3,198만 캐나다달러).
- **2026-11-23** [ARQUE Systems launches €35m Q-STAR.NRW initiative to develop and integrate 200 qubit quantum computer](https://www.datacenterdynamics.com/en/news/arque-systems-launches-35m-q-starnrw-initiative-to-develop-and-integrate-200-qubit-quantum-computer/) — DCD ⭐⭐⭐  
  ARQUE Systems와 율리히 연구소가 약 3,500만 유로 규모 Q-STAR.NRW 사업으로 전자 셔틀링 방식 반도체 스핀 큐비트 양자컴퓨터를 최대 200큐비트까지 개발해 JUNIQ에 통합한다(2029년 말까지).
- **2026-11-23** [planqc Expands into the UK with New Cambridge Site](https://planqc.eu/news/planqc-expands-into-the-uk-with-new-cambridge-site) — planqc ⭐⭐  
  독일 중성원자 기업 planqc가 두 자릿수 백만 유로를 투자해 영국 법인과 케임브리지 연구소를 세우고 시스템 조립·통합·시운전을 맡긴다.
- **2026-11-20** [양자과학기술 및 양자산업 육성에 관한 법률 일부개정법률(제21649호) 시행 — 양자보안체계 전환 의무·양자AI·공급망·우선구매](https://law.go.kr/LSW/lsRvsRsnListP.do?chrClsCd=010202&lsId=014525&lsRvsGubun=all) — 법제처 국가법령정보센터 ⭐⭐⭐⭐ · [이슈 #54](https://github.com/litkhai/notes-on-quantum/issues/54)  
  2026년 5월 19일 공포된 양자기술산업법 개정안(법률 제21649호)이 11월 20일 시행됐다.
- **2026-11-18** [SEALSQ Signs a LOI to Acquire QuintessenceLabs, with the Objective of Creating a World Leader in the Vertical Quantum Security Stack](https://www.sealsq.com/investors/news-releases/sealsq-signs-a-loi-to-acquire-quintessencelabs-with-the-objective-of-creating-a-world-leader-in-the-vertical-quantum-security-stack) — SEALSQ ⭐⭐⭐  
  SEALSQ가 호주 양자보안 기업 QuintessenceLabs 지분 100% 인수를 위한 비구속적 의향서(LOI)를 체결하고 60일 독점 협상에 들어갔다.
- **2026-11-17** [Qluster raises €4.7M to power the next generation of quantum computing](https://tech.eu/2026/11/17/qluster-raises-eur47m-to-power-the-next-generation-of-quantum-computing/) — Tech.eu ⭐⭐  
  카스틀러-브로셀 연구소에서 분사한 파리의 연속변수 광자 양자컴퓨팅 스타트업 Qluster가 Quantonation 주도로 470만 유로 프리시드 투자를 유치했다.
- **2026-11-16** [EU Quantum Act proposal delayed to Nov. 24](https://www.mlex.com/mlex/articles/2549947/eu-quantum-act-proposal-delayed-to-nov-24) — MLex ⭐⭐⭐  
  MLex에 따르면 EU 양자법(Quantum Act) 제안 일정이 당초 11월 18일에서 11월 24일(스트라스부르 집행위원회 회의)로 잠정 연기됐다.
- **2026-11-16** [Infleqtion Reports Third Quarter 2026 Record Revenue Results, Achieves 30-Logical-Qubit Milestone and Maintains Full-Year Revenue Guidance](https://ir.infleqtion.com/news-events/press-releases/detail/219/infleqtion-reports-third-quarter-2026-record-revenue-results-achieves-30-logical-qubit-milestone-and-maintains-full-year-revenue-guidance) — Infleqtion IR ⭐⭐⭐  
  Infleqtion의 3분기 매출은 910만 달러(전년비 25% 증가), 9개월 누적 3,260만 달러였고 연간 매출 전망 최소 4,510만 달러를 유지했다.
- **2026-11-16** [Com apoio do MCTI, computadores quânticos chegam a João Pessoa e implementação do Ciquanta avança](https://www.gov.br/mcti/pt-br/acompanhe-o-mcti/noticias/2026/11/com-apoio-do-mcti-computadores-quanticos-chegam-a-joao-pessoa-e-implementacao-do-ciquanta-avanca) — MCTI (Brazil) ⭐⭐⭐  
  브라질 과학기술혁신부(MCTI)·파라이바주와 중국 CETC 협력으로 양자컴퓨터 2대의 부품(약 8,300만 헤알)이 11월 16일 주앙페소아의 Ciquanta 센터에 도착했다.
- **2026-11-16** [DOE seeks input on partnerships for quantum computing testbeds](https://www.nextgov.com/emerging-tech/2026/11/doe-seeks-input-partnerships-quantum-computing-testbeds/417265/) — Nextgov/FCW ⭐⭐  
  미 에너지부(DOE)가 극저온 양자·고전 전자 시험 인프라와 양자-HPC 통합 테스트베드 두 가지 구상에 대한 정보요청서(RFI)를 SAM.gov에 게시했다.
- **2026-11-16** [Tri-University London Quantum Cluster awarded £12m to commercialise quantum technologies](https://www.kcl.ac.uk/news/tri-university-london-quantum-cluster-awarded-12m-to-commercialise-quantum-technologies) — King's College London ⭐⭐  
  킹스칼리지·임페리얼·UCL이 이끄는 런던 양자 클러스터가 UKRI 지역혁신파트너십기금(LIPF) 1,200만 파운드를 받았다.
- **2026-11-13** [Department of Commerce Announces Finalization of CHIPS R&D Award with Atom Computing Inc.](https://www.nist.gov/news-events/news/2026/11/department-commerce-announces-finalization-chips-rd-award-atom-computing) — NIST (U.S. Department of Commerce) ⭐⭐⭐  
  미 상무부 CHIPS R&D 사무국이 중성원자 양자컴퓨팅 기업 Atom Computing과 최대 1억 달러 규모 R&D 지원 본계약을 체결했다.
- **2026-11-12** [PsiQuantum and AMD Collaborate to Build the Computing Foundation for Utility-Scale Quantum Computing](https://www.businesswire.com/news/home/20261112481657/en/PsiQuantum-and-AMD-Collaborate-to-Build-the-Computing-Foundation-for-Utility-Scale-Quantum-Computing) — Business Wire (PsiQuantum / AMD) ⭐⭐⭐⭐ · [이슈 #51](https://github.com/litkhai/notes-on-quantum/issues/51)  
  AMD와 PsiQuantum이 유틸리티급 내결함성 양자컴퓨터 운영용 컴퓨팅 인프라를 공동 설계하는 전략적 파트너십 확대를 발표했고, AMD가 PsiQuantum에 지분 투자할 계획이다(금액 비공개).
- **2026-11-12** [Q-CTRL Secures US$290 Million Series C Funding Led by Salesforce Ventures to Accelerate the Convergence of Quantum and AI](https://q-ctrl.com/blog/q-ctrl-secures-us-290-million-series-c-funding-led-by-salesforce-ventures-to-accelerate-the-convergence-of-quantum-and-ai) — Q-CTRL ⭐⭐⭐⭐ · [이슈 #52](https://github.com/litkhai/notes-on-quantum/issues/52)  
  호주 Q-CTRL이 Salesforce Ventures 주도로 2억 9,000만 달러(4억 1,500만 호주달러) 시리즈 C를 유치해 유니콘이 됐다.
- **2026-11-10** [D-Wave Reports Third Quarter 2026 Results](https://ir.dwavequantum.com/news/news-details/2026/D-Wave-Reports-Third-Quarter-2026-Results/default.aspx) — D-Wave IR ⭐⭐⭐  
  D-Wave의 3분기 매출은 450만 달러(+21%), 순손실 4,820만 달러였고, 1~9월 누적 수주는 3,740만 달러(+611%), 잔여 이행의무(RPO)는 3,830만 달러(+1,221%)였다.
- **2026-11-10** [Rigetti Computing reports third quarter 2026 financial results](https://www.rigetti.com/news/rigetti-computing-reports-third-quarter-2026-financial-results) — Rigetti Computing ⭐⭐⭐  
  리게티의 3분기 매출은 141만 달러로 전년(195만 달러)보다 줄었고 영업손실은 3,320만 달러였다(1~9월 누적 매출 1,090만 달러, +110%).
- **2026-11-10** [Commission on U.S. Quantum Primacy Releases Preliminary Report (Defining the American Quantum Era)](https://www.scsp.ai/2026/11/commission-on-u-s-quantum-primacy-releases-preliminary-report/) — SCSP ⭐⭐⭐  
  SCSP가 소집한 미국 양자 우위 위원회(CUSP, 영·루한 상원의원 공동의장)가 예비 보고서를 내고, 연구 우위를 배치·제조 역량으로 전환해야 한다고 촉구했다.
- **2026-11-10** [Draft EU Quantum Act Would Favor European Suppliers, Set Computing and Security Targets](https://thequantuminsider.com/2026/11/10/draft-eu-quantum-act-would-favor-european-suppliers-set-computing-and-security-targets/) — The Quantum Insider ⭐⭐⭐  
  The Quantum Insider가 입수한 EU 양자법(Quantum Act) 초안에 따르면, 전략 프로젝트와 공공조달 참여를 원칙적으로 EU 통제 기업으로 제한하고(상호주의 파트너 예외), 2030년경 시스템당 오류정정 논리 큐비트 약 100개를 목표로 한다.
- **2026-11-09** [IonQ and Carahsoft Partner to Bring Quantum Solutions to Public Sector](https://ionq.com/news/ionq-and-carahsoft-partner-to-bring-quantum-solutions-to-public-sector) — IonQ ⭐⭐  
  IonQ가 미 정부 IT 조달 유통사 Carahsoft를 공공부문 총판으로 지정해 연방·주정부 기관이 리셀러를 통해 IonQ의 컴퓨팅·네트워킹·센싱·보안 제품을 구매할 수 있게 했다.
- **2026-11-05** [IonQ Announces Record 3Q26 Revenues and Raises FY2026 Guidance to $505 - $515 Million as Backlog Grows to $1.2 Billion](https://investors.ionq.com/news/news-details/2026/IonQ-Announces-Record-3Q26-Revenues-and-Raises-FY2026-Guidance-to-505---515-Million-as-Backlog-Grows-to-1-2-Billion/) — IonQ IR ⭐⭐⭐⭐ · [이슈 #45](https://github.com/litkhai/notes-on-quantum/issues/45)  
  IonQ가 3분기 매출 1억 7,380만 달러(전년 대비 +336%, 6분기 연속 최대)를 발표하고 2026년 매출 가이던스를 5.05~5.15억 달러로 상향했다.
- **2026-11-05** [Quantinuum Reports Third Quarter 2026 Results and Raises Full-Year Revenue Outlook](https://ir.quantinuum.com/news-releases/news-release-details/quantinuum-reports-third-quarter-2026-results-and-raises-full) — Quantinuum IR ⭐⭐⭐  
  퀀티누엄이 3분기 매출 910만 달러(+233%)를 발표하고 2026년 매출 전망을 3,100만~3,400만 달러로 상향했다.
- **2026-11-04** [양자과학기술 및 양자산업 육성에 관한 법률 시행령 일부개정령안 입법예고 (제2026-1057호)](https://www.moleg.go.kr/lawinfo/makingInfo.mo?lawCd=0&lawSeq=89298&lawType=TYPE5&mid=a10104010000) — 법제처 / 과학기술정보통신부 ⭐⭐⭐  
  과기정통부가 11월 20일 시행되는 개정 양자기술산업법의 위임사항을 담은 시행령 개정안을 입법예고했다(예고 2026-11-04~11-09).
- **2026-11-04** [IonQ Completes Acquisition of Elisity, Extending Quantum Security for Enterprises and Government](https://www.ionq.com/news/ionq-completes-acquisition-of-elisity-extending-quantum-security-for-enterprises-and-government) — IonQ ⭐⭐⭐  
  IonQ가 제로트러스트 보안 기업 Elisity 인수를 전액 주식 거래로 마감했다.
- **2026-11-03** [Quint Computing Secures €9.1 Million in Record First Funding Round for German Quantum Computing](https://www.quint-computing.com/news/quint-computing-secures-9-1-million-record-first-funding-round/) — Quint Computing ⭐⭐⭐  
  독일 에를랑겐의 Quint Computing이 Vsquared 주도로 910만 유로 첫 투자 라운드를 마감했다(독일 양자 기업 최대 규모의 첫 라운드).
- **2026-10-28** [LG CNS and D-Wave Announce Strategic Relationship to Advance Quantum Optimization Adoption in South Korea](https://ir.dwavequantum.com/news/news-details/2026/LG-CNS-and-D-Wave-Announce-Strategic-Relationship-to-Advance-Quantum-Optimization-Adoption-in-South-Korea/default.aspx) — D-Wave IR ⭐⭐  
  LG CNS와 D-Wave가 서울에서 열린 Qubits Asia 2026에서 구속력 없는 MOU를 맺고, D-Wave 양자 어닐링과 LG CNS의 수리최적화·SI 역량을 결합해 제조·통신·금융·유통 최적화 과제를 PoC에서 실제 운영으로 옮기는 애플리케이션을 공동 개발·영업하기로 했다.
- **2026-10-27** [SkyWater Technology Launches OnRamp to Support the Next Generation of Quantum Innovators](https://www.skywatertechnology.com/skywater-technology-launches-onramp-to-support-the-next-generation-of-quantum-innovators/) — SkyWater Technology ⭐⭐  
  미국 파운드리 SkyWater가 양자·포토닉스 스타트업 대상 무상 파운드리 프로그램 OnRamp를 출범했다.
- **2026-10-27** [IonQ Awarded $7.5 Million Follow-On Funding from AFRL to Advance Full-Stack Quantum Networking](https://investors.ionq.com/news/news-details/2026/IonQ-Awarded-7-5-Million-Follow-On-Funding-from-AFRL-to-Advance-Full-Stack-Quantum-Networking/default.aspx) — IonQ IR ⭐⭐  
  IonQ가 미 공군연구소(AFRL)로부터 뉴욕주 로마 양자 네트워크 2단계 후속 자금 750만 달러를 받았다.
- **2026-10-27** [Quantum Technology Roadmap for Space](https://www.gov.uk/government/publications/quantum-technology-roadmap-for-space) — GOV.UK (UK Space Agency / DSIT) ⭐⭐  
  영국 우주청(UKSA)과 DSIT가 우주 분야 양자기술 로드맵을 발간해 2035~2040년을 겨냥한 우선순위로 양자안전 통신·PQC, 궤도 QKD, 시각·PNT, 양자 센싱을 제시했다.
- **2026-10-26** [Intel to Acquire Classiq to Create a Full-Stack Quantum Computing Company](https://www.intc.com/news-events/press-releases/detail/1784/intel-to-acquire-classiq-to-create-a-full-stack-quantum) — Intel ⭐⭐⭐⭐⭐ · [이슈 #39](https://github.com/litkhai/notes-on-quantum/issues/39)  
  인텔이 이스라엘 양자 소프트웨어 기업 Classiq 인수 확정 계약을 발표했다(마감 2027년 상반기 예상).
- **2026-10-23** [Governor Hochul announces new study highlighting New York's position as national leader in quantum](https://www.governor.ny.gov/news/governor-hochul-announces-new-study-highlighting-new-yorks-position-national-leader-quantum) — New York State Governor ⭐⭐⭐  
  뉴욕주가 양자 산업 현황 연구(The Quantum Insider 작성: 주별 순위 2위, 134개 기관·219개 연구그룹·734개 특허군)를 공개하며 총 3.6억 달러 투자 약속을 재확인했다.
- **2026-10-23** [Korean quantum firms explore supply chain opportunities with IonQ and IBM](https://www.mt.co.kr/en/future/2026/10/23/2026102311300769949) — 머니투데이(MoneyToday) ⭐⭐  
  블루포인트파트너스가 운영하는 '대전-DMV 양자 클러스터 국제협력 프로그램'으로 국내 양자기업 4곳(옵티크랩스·센서뷰·큐토모·퀀텀넥서스)이 미국 IonQ와 IBM을 방문해 부품·소프트웨어 공급망 진입 가능성을 점검했다.
- **2026-10-23** [배경훈 부총리 "양자 초기시장 마중물 역할…단계별 산업화 로드맵 마련"](https://zdnet.co.kr/view/?no=20261023185008) — ZDNet Korea ⭐⭐  
  10월 23일 국정감사에서 배경훈 부총리 겸 과기정통부 장관이 정부가 양자 초기 시장의 마중물 역할을 하고 단계별 산업화 로드맵을 마련하겠다고 답했다.
- **2026-10-22** [Anglo-Finnish Oxford University quantum spinout QuantrolOx raises €12M](https://tech.eu/2026/10/22/anglo-finnish-oxford-university-quantum-spinout-raises-eur12m/) — Tech.eu ⭐⭐  
  옥스퍼드대 스핀아웃 QuantrolOx(핀란드 본사)가 IW Capital 주도, EIC Fund·Transpose Capital 참여로 1,200만 유로 시리즈 A를 유치했다.
- **2026-10-22** [국민성장펀드 지원 대상에 우주항공·양자 추가 (산업은행법 시행령 개정안 입법예고)](https://www.yna.co.kr/view/AKR20261022061700002) — 연합뉴스 ⭐⭐⭐  
  금융위원회가 산업은행법 시행령 개정안을 입법예고(10/22~12/1)해 국민성장펀드 지원 대상인 첨단전략산업에 기존 12개 분야 외에 우주항공과 양자(양자컴퓨팅·양자암호통신 등)를 추가한다.
- **2026-10-21** [과기정통부, 개방형 양자 테스트베드 고도화 사업 착수 — KT·SK브로드밴드 컨소시엄](https://www.yna.co.kr/view/AKR20261021081600017) — 연합뉴스 ⭐⭐⭐  
  과기정통부와 NIA가 개방형 양자 테스트베드 고도화 사업자로 KT 컨소시엄(상용·미래 거점)과 SK브로드밴드 컨소시엄(해외 거점)을 선정했다(올해 74억 원, 3년 사업).
- **2026-10-19** [Xanadu secures up to $10 million in additional DARPA support](https://www.xanadu.ai/press/xanadu-secures-up-to-10-million-in-additional-darpa-support) — Xanadu ⭐⭐  
  Xanadu가 DARPA QBI(양자 벤치마킹 이니셔티브) Stage B 작업을 잇는 1년 연장으로 최대 1,000만 달러의 추가 지원을 확보했다고 밝혔다.
- **2026-10-16** [IonQ Announces Pricing of $2.0 Billion Equity Offering](https://investors.ionq.com/news/news-details/2026/IonQ-Announces-Pricing-of-2-0-Billion-Equity-Offering/default.aspx) — IonQ IR ⭐⭐⭐⭐  
  IonQ가 보통주·사전납입 워런트와 시리즈C 워런트를 묶어 주당 40달러에 20억 달러 규모 증자를 단행했고 10월 16일 마감했다(순조달 약 19.9억 달러).
- **2026-10-16** [QuTech coordinates European effort to build world's first full-stack quantum internet prototype](https://qutech.nl/2026/10/16/qutech-coordinates-european-effort-to-build-worlds-first-full-stack-quantum-internet-prototype/) — QuTech ⭐⭐⭐  
  유럽 50여 개 기관이 참여하는 양자인터넷연합(QIA)이 EU 집행위원회로부터 4,750만 유로를 받아 2단계(3.5년)에 들어갔고 QuTech(TU Delft)가 총괄한다.
- **2026-10-15** [Quantum Computing Stocks Rebound After Dilution Scare](https://247wallst.com/investing/2026/10/15/quantum-computing-stocks-rebound-after-dilution-scare-ionq-and-rigetti-climb-3-d-wave-advances-2/) — 24/7 Wall St. ⭐⭐  
  IonQ의 대규모 증자로 인한 희석 우려 매도 이후 10월 15일 IonQ·Rigetti가 약 3%, D-Wave가 약 2% 반등했다.
- **2026-10-15** [오큐티, 140억 투자 유치…오류내성 양자컴퓨터 개발 속도](https://www.edaily.co.kr/News/Read?mediaCodeNo=257&newsId=06638726645613248) — 이데일리 ⭐⭐⭐  
  KAIST 김동규 교수(QuEra 창업 멤버)가 세운 중성원자 양자컴퓨팅 기업 오큐티(OQT)가 DSC인베스트먼트 주도로 140억원 규모 프리 시리즈A를 유치했다(카카오벤처스·블루포인트 후속 투자).
- **2026-10-15** [IonQ and the University of Cambridge Open the IonQ Quantum Innovation Centre at Cavendish Laboratory's Ray Dolby Centre](https://www.ionq.com/news/ionq-and-the-university-of-cambridge-open-the-ionq-quantum-innovation-centre-at-cavendish-laboratorys-ray-dolby-centre) — IonQ ⭐⭐  
  IonQ와 케임브리지대가 캐번디시 연구소에 첫 대학 기반 IonQ 양자혁신센터를 열고 9개 공동 연구과제를 시작했다.
- **2026-10-15** [D-Wave Delivers Italy's First Annealing Quantum Computer](https://www.dwavequantum.com/company/newsroom/press-release/d-wave-delivers-italy-s-first-annealing-quantum-computer/) — D-Wave ⭐⭐  
  D-Wave가 4,400큐비트 이상 Advantage2 어닐링 시스템(VoltaB1)을 이탈리아 코모에 반입했다.
- **2026-10-14** [Qilimanjaro Quantum Tech announces a nearly €20 million first close of its Series A, led by Indra Group](https://qilimanjaro.tech/qilimanjaro-quantum-tech-announces-a-nearly-e20-million-first-close-of-its-series-a-led-by-indra-group/) — Qilimanjaro ⭐⭐⭐  
  스페인 풀스택 양자컴퓨터 기업 Qilimanjaro가 시리즈A 1차 클로징으로 1,960만 유로를 조달했다.
- **2026-10-14** [Mayor Mamdani Announces New NYU Quantum Fabrication Facility (QFab)](https://www.nyc.gov/mayors-office/news/2026/10/mayor-mamdani-announces-new-nyu-quantum-fabrication-facility--fi) — NYC Mayor's Office ⭐⭐⭐  
  뉴욕시가 NYU 양자 제조시설(QFab, 맨해튼 770 Broadway, 2030년 개소 예정)에 2,920만 달러를 지원하고, NYU가 건설·10년 운영에 2억 5,500만 달러를 투입한다(총 2억 8,400만 달러).
- **2026-10-13** [13개국 퀀텀개발그룹, 안전하고 신뢰할 수 있는 퀀텀 생태계 구축을 위한 협력 의지 다져](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156784982) — 외교부 (대한민국 정책브리핑) ⭐⭐⭐  
  한국·미국·영국·일본 등 13개국이 10월 13~14일 서울에서 제6차 퀀텀개발그룹(QDG) 회의를 열고 연구보안, 양자기업 투자환경, 국제표준화 협력을 논의했다.
- **2026-10-13** [Quantum firms backed to keep railways running and cut waiting lists as UK harnesses potential of future tech](https://www.gov.uk/government/news/quantum-firms-backed-to-keep-railways-running-and-cut-waiting-lists-as-uk-harnesses-potential-of-future-tech) — GOV.UK (DSIT/UKRI) ⭐⭐⭐  
  영국 정부가 UKRI를 통해 양자 센싱·PNT 사업화에 5,000만 파운드, 상용 양자네트워킹 부품·공급망에 2,000만 파운드, QuEST 견습 프로그램 확대에 800만 파운드 등 총 7,800만 파운드를 배정했다.
- **2026-10-13** [NVIDIA backs UK AI and quantum ecosystem (planned investment in Riverlane)](https://blogs.nvidia.com/blog/uk-ecosystem-deployment/) — NVIDIA Blog ⭐⭐⭐  
  NVIDIA가 영국 생태계 투자 계획의 일환으로 양자 오류정정 기업 Riverlane에 전략적 투자를 할 계획이라고 밝혔다(Boltz·Foresight·Hiverge·Prima Mente와 함께 발표, 금액 비공개).
- **2026-10-12** [IonQ to Acquire Elisity for $1.3B to Advance Quantum Security](https://ionq.com/news/ionq-to-acquire-elisity-to-accelerate-zero-trust-for-the-quantum-era) — IonQ ⭐⭐⭐⭐  
  IonQ가 제로트러스트 보안기업 Elisity를 최대 13억 달러(성과 연동 1.5억 달러 포함) 전액 주식으로 인수한다고 발표했다.
- **2026-10-08** [Four more teams enter Quantum Benchmarking Initiative's final stage](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage) — DARPA ⭐⭐⭐⭐⭐  
  DARPA QBI 최종 단계(Stage C)에 Atom Computing, Diraq, IBM, IonQ가 새로 진입해 기존 Microsoft·PsiQuantum과 함께 6개 팀이 됐다.
- **2026-10-08** [Universal Quantum raises over $100m Series A](https://universalquantum.com/knowledge-hub/universal-quantum-raises-over-100m-series-a-to-scale-quantum-computing-globally) — Universal Quantum ⭐⭐⭐  
  영국 서식스대 스핀아웃 이온트랩 기업 Universal Quantum이 1억 달러 이상 시리즈A를 유치했다.
- **2026-10-08** [Oratomic Raises $775 Million in Total Funding to Build Utility-Scale Fault-Tolerant Quantum Computers](https://www.oratomic.com/news/fundraise) — Oratomic ⭐⭐⭐⭐ · [이슈 #25](https://github.com/litkhai/notes-on-quantum/issues/25)  
  2026년 3월 출범한 중성원자 기반 오류내성 양자컴퓨터 스타트업 Oratomic이 누적 7억7,500만 달러를 조달했다고 발표했다.
- **2026-10-01** [과기정통부, 양자 기술 사업화 간담회 개최](https://www.etnews.com/20261001000361) — 전자신문 ⭐⭐⭐  
  과기정통부 1차관이 서울대 이온트랩 연구실에서 국산 칩·제어장치·SW를 연계한 양자컴퓨터 구동 시연을 보고 사업화 간담회를 열었다.
- **2026-09-23** [IonQ Superion 256 to Power NVIDIA Quantum Research Center](https://www.ionq.com/news/ionq-to-advance-quantum-supercomputing-by-bringing-first-qpu-to-nvidia-accelerated-quantum-research-center) — IonQ ⭐⭐⭐  
  IonQ Superion 256이 NVIDIA 가속 양자연구센터(NVAQC)의 첫 온프레미스 QPU로 2027년 설치된다.
- **2026-09-04** [D-Wave 8-K: CHIPS award finalized, shares issued to Commerce](https://www.sec.gov/Archives/edgar/data/1907982/000190798226000144/qbts-20260904.htm) — SEC (D-Wave) ⭐⭐⭐  
  D-Wave가 상무부와 1억 달러 CHIPS 인센티브 계약을 확정하고 상무부에 주당 14.093달러로 약 709.6만 주를 발행했다.
- **2026-09-04** [슈퍼컴 6호기+아이온큐 양자컴퓨터, 내년 상반기 서비스](https://zdnet.co.kr/view/?no=20260904121201) — ZDNet Korea ⭐⭐⭐  
  KISTI의 국가 슈퍼컴퓨터 6호기(HANGANG)와 IonQ 양자컴퓨터를 결합한 하이브리드 서비스가 2027년 상반기 제공될 예정이다.
- **2026-09-01** [서울·전남광주·부울경에 양자클러스터…산업 생태계 조성](https://www.yna.co.kr/view/AKR20260901080100017) — 연합뉴스 ⭐⭐⭐⭐⭐ · [이슈 #19](https://github.com/litkhai/notes-on-quantum/issues/19)  
  과기정통부가 양자전략위원회 의결로 서울(양자컴퓨팅), 전남·광주(양자통신), 부산·울산·경남(양자센싱) 3곳을 첫 양자클러스터로 지정했다.
- **2026-09** [DOE Launches Competition to Accelerate Development of World's First Fault-Tolerant Quantum Computer (Quantum Genesis Q)](https://www.energy.gov/science/articles/doe-launches-competition-accelerate-development-worlds-first-fault-tolerant) — U.S. Department of Energy ⭐⭐⭐⭐  
  미 에너지부가 논리 큐비트 100개 이상 내결함성 과학용 양자컴퓨터 개발 경쟁 'Quantum Genesis Q'(최대 2.15억 달러)를 시작했다.
- **2026-08-27** [Pasqal and Bleichroeder Acquisition Corp. II Complete Business Combination](https://www.pasqal.com/newsroom/pasqal-and-bleichroeder-acquisition-corp-ii-complete-business-combination/) — Pasqal ⭐⭐⭐⭐  
  프랑스 중성원자 기업 Pasqal이 SPAC 합병을 8월 27일 완료하고 8월 28일 나스닥(PSQL)에 상장했다.
- **2026-08-05** [IonQ Announces Record Second Quarter 2026 Revenues, Growing 287% YoY](https://investors.ionq.com/news/news-details/2026/IonQ-Announces-Record-Second-Quarter-2026-Revenues-Growing-287-YoY/default.aspx) — IonQ IR ⭐⭐⭐⭐  
  IonQ의 2026년 2분기 매출이 8,010만 달러로 전년 대비 287% 증가했고, 독자 기준 연간 가이던스를 2.8~2.9억 달러로 상향했다.
- **2026-07-31** [IonQ Completes Acquisition of SkyWater Technology](https://www.ionq.com/news/ionq-completes-acquisition-of-skywater-technology) — IonQ ⭐⭐⭐⭐  
  IonQ가 미국 파운드리 SkyWater 인수를 약 18억 달러(현금 7.4억 달러+주식)에 완료했다.
- **2026-07-30** [IBM CEO says quantum computing will have a 'measurable impact' on earnings by 2028 or 2029](https://www.cnbc.com/2026/07/30/ibm-ceo-quantum-computing-measurable-impact-earnings-2028-2029.html) — CNBC ⭐⭐⭐  
  IBM CEO는 양자컴퓨팅이 2028~2029년 실적에 '측정 가능한 영향'을 줄 것이라고 밝혔다.
- **2026-06-17** [PsiQuantum's billion-dollar Brisbane project starts construction at new Moreton Bay site](https://www.afr.com/technology/first-look-at-psiquantum-s-revamped-supercomputer-project-20260617-p607i5) — Australian Financial Review ⭐⭐⭐  
  PsiQuantum의 호주 브리즈번 프로젝트가 공항 부지에서 모어턴베이로 옮겨 착공했다.
- **2026-06-16** [Atom Computing Raises More Than $300 Million](https://www.prnewswire.com/news-releases/atom-computing-raises-more-than-300-million-to-accelerate-deployment-of-fault-tolerant-neutral-atom-quantum-computers-302800832.html) — PR Newswire ⭐⭐⭐  
  Atom Computing이 Third Point Ventures 주도 1억 달러 시리즈C와 상무부 1억 달러 의향서를 포함해 총 3억 달러 이상을 조달했다고 발표했다.
- **2026-06-04** [Honeywell's Quantinuum valued at $17.63 billion as shares rise in Nasdaq debut](https://www.reuters.com/business/honeywells-quantinuum-valued-1763-billion-shares-rise-nasdaq-debut-2026-06-04/) — Reuters ⭐⭐⭐⭐⭐ · [이슈 #18](https://github.com/litkhai/notes-on-quantum/issues/18)  
  허니웰 자회사 퀀티누엄이 나스닥(QNT)에 상장해 첫날 기업가치 176.3억 달러를 기록했다.
- **2026-06-03** [OQC raises £260m in Europe's largest ever private quantum computing funding round](https://oqc.tech/company/newsroom/series-c) — OQC ⭐⭐⭐  
  영국 Oxford Quantum Circuits가 Bullhound Capital 주도로 유럽 최대 민간 양자컴퓨팅 투자인 2.6억 파운드 시리즈C를 유치했다.
- **2026-06-03** [Quobly secures €115 million Series A](https://www.quobly.io/press-releases/quobly-secures-e115-million-series-a-to-bring-silicon-based-quantum-computers-to-market) — Quobly ⭐⭐  
  프랑스 실리콘 스핀 큐비트 기업 Quobly가 1.15억 유로 시리즈A를 유치했다.
- **2026-06-02** [IBM Commits More Than $10 Billion to Quantum Computing](https://newsroom.ibm.com/2026-06-02-ibm-commits-more-than-10-billion-to-quantum-computing,-funding-its-roadmap-from-todays-leading-systems-to-the-worlds-first-fault-tolerant-quantum-computers) — IBM Newsroom ⭐⭐⭐⭐  
  IBM이 2029년 내결함성 컴퓨터까지 로드맵을 뒷받침하기 위해 양자컴퓨팅에 100억 달러 이상을 투자하겠다고 발표했다.
- **2026-05-21** [Department of Commerce Announces Letters of Intent With 9 Companies for $2 Billion](https://www.nist.gov/news-events/news/2026/05/department-commerce-announces-letters-intent-9-companies-2-billion) — NIST ⭐⭐⭐⭐⭐ · [이슈 #17](https://github.com/litkhai/notes-on-quantum/issues/17)  
  미 상무부가 CHIPS법에 따라 9개 기업에 총 20.13억 달러 인센티브 의향서를 체결하고 각 사의 소수 지분을 받기로 했다.
- **2026-05-11** [Algorithmiq Establishes Milan Headquarters and raises €18m](https://www.algorithmiq.tech/news/algorithmiq-establishes-milan-headquarters-and-raises-18m-to-position-europe-as-the-future-of-quantum-software/) — Algorithmiq ⭐⭐  
  양자 알고리즘·오류완화 소프트웨어 기업 Algorithmiq가 본사를 밀라노로 옮기고 1,800만 유로를 조달했다(누적 3,600만 유로).
- **2026-03-30** [Quantum firms race to market as the industry sees 'inflection point'](https://www.cnbc.com/2026/03/30/quantum-computing-firms-go-public-breakthroughs-commercialization.html) — CNBC ⭐⭐⭐  
  CNBC는 2026년 양자기업들이 SPAC·IPO로 잇달아 상장에 나서는 흐름을 '변곡점'으로 분석했다.
- **2026-03-26** [Xanadu Announces Closing of Business Combination with Crane Harbor](https://investors.xanadu.ai/news-releases/news-release-details/xanadu-quantum-technologies-limited-announces-closing-business) — Xanadu IR ⭐⭐⭐⭐  
  캐나다 광자 양자기업 Xanadu가 Crane Harbor SPAC 합병을 마치고 3월 27일 나스닥·TSX에 XNDU로 상장했다.
- **2026-03-19** [Horizon Quantum Goes Public via SPAC, Raises $120 Million](https://thequantuminsider.com/2026/03/19/horizon-quantum-goes-public-via-spac-raises-120-million/) — The Quantum Insider ⭐⭐  
  싱가포르 양자 소프트웨어 기업 Horizon Quantum이 dMY Squared SPAC 합병으로 나스닥(HQ)에 상장하며 약 1.2억 달러를 조달했다.
- **2026-03** [Pasqal new financing of at least €340 million in anticipation of its public listing](https://www.pasqal.com/newsroom/pasqal-is-entering-a-new-phase-of-development-with-new-financing-expected-of-at-least-e340-million-in-anticipation-of-its-public-listing/) — Pasqal ⭐⭐⭐  
  Pasqal이 상장을 앞두고 민간투자 1.7억 유로와 SPAC 연계 전환금융 약 1.7억 유로 등 최소 3.4억 유로 자금 조달을 발표했다.
- **2026-03** [KISTI Partners with NVIDIA and IonQ to Build a Leading 'Quantum–HPC Hybrid' Infrastructure](https://www.kisti.re.kr/eng/news/post/eng_news/6919) — KISTI ⭐⭐⭐⭐  
  KISTI가 NVIDIA·IonQ와 협약을 맺고 IonQ 100큐비트 Tempo를 국가 슈퍼컴 6호기 HANGANG과 CUDA-Q·NVQLink로 통합하기로 했다.
- **2026-02-17** [Infleqtion Becomes First Neutral-Atom Quantum Company to Go Public](https://ir.infleqtion.com/news-events/press-releases/detail/167/infleqtion-becomes-first-neutral-atom-quantum-company-to-go-public) — Infleqtion IR ⭐⭐⭐  
  Infleqtion이 Churchill Capital Corp X와의 합병을 2월 13일 완료하고 2월 17일 NYSE(INFQ)에 상장했다.
- **2026-01-29** [Science ministry unveils road map for quantum industry](https://en.yna.co.kr/view/AEN20260129007100320) — Yonhap News Agency ⭐⭐⭐⭐⭐ · [이슈 #19](https://github.com/litkhai/notes-on-quantum/issues/19)  
  과기정통부가 2035년 세계 최고 양자칩 생산국, 전문인력 1만 명, 양자기업 2,000개 육성을 목표로 하는 제1차 양자 종합계획을 발표했다.
- **2026-01-20** [D-Wave Completes Acquisition of Quantum Circuits Inc.](https://www.dwavequantum.com/company/newsroom/press-release/d-wave-completes-acquisition-of-quantum-circuits/) — D-Wave ⭐⭐⭐  
  어닐링 강자 D-Wave가 듀얼레일 초전도 큐비트 기업 Quantum Circuits 인수(5.5억 달러)를 완료하며 게이트 방식에 본격 진출했다.
- **2025-09-10** [PsiQuantum valued at $7 billion in latest funding round, teams up with Nvidia](https://www.reuters.com/business/psiquantum-valued-7-billion-latest-funding-round-teams-up-with-nvidia-2025-09-10/) — Reuters ⭐⭐⭐  
  PsiQuantum이 BlackRock·Temasek·Baillie Gifford 주도, NVentures 참여로 10억 달러 시리즈E를 유치하며 기업가치 70억 달러를 인정받았다(인덱스 기간 직전 참고 항목).

<a id="pqc"></a>
## 3. 양자내성암호(PQC)·보안

### 핵심 시사점
- **Q-Day 전망이 앞당겨짐**: 구글 ECC 해독 회로(논리 1,200개 미만, ZK증명)·Oratomic 1만 원자 쇼어·Pinnacle 10만 큐비트 RSA 추정이 연달아 발표([Cloudflare 정리](https://blog.cloudflare.com/post-quantum-roadmap/)).
- **업계 전환 시한 2029로 수렴, '인증(서명) 우선'**: 구글 2029 타임라인·Android 17 ML-DSA([Google](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/)), Cloudflare 2029, 이더리움 2029, 크롬 MTC(2027).
- **표준·프로토콜 정비**: IETF RFC 10024(하이브리드 ML-KEM TLS)([RFC](https://www.rfc-editor.org/rfc/rfc10024.html)), NIST HQC(FIPS 207 초안 임박)·FN-DSA(FIPS 206 미확정), CNSA 2.0 2027-01-01 조달 기준.
- **한국 PQC 일정 구체화**: 국정원 59개 과제 종합계획 — 2027년 공공평가 반영, 2029년 1월 KEM 일부 의무화([ZDNet Korea](https://zdnet.co.kr/view/?no=20260920204430)); 과기정통부 5대 분야 시범전환([연합뉴스](https://www.yna.co.kr/view/AKR20260506053400017)); KpqC 4종 KS 표준화 진행.
- **암호자산이 새 전선**: 유로폴 경고([Europol](https://www.europol.europa.eu/media-press/newsroom/news/europol-urges-early-action-to-protect-cryptocurrencies-and-sensitive-data-quantum-threats)), 비트코인 BIP-360 초안, 이더리움 2029 목표.
- **(10월 2주 업데이트) 정부 시한이 '고위험 2030~2031 / 전체 2035'로 정렬**: 독일 BSI 지침(2030 말/2035), 싱가포르 CSA(CII 2031/2035), 영국 NCSC TLS 지침(하이브리드·순수 PQC, TLS 1.3 즉시 이전), 미 OMB M-26-15 전환계획 제출 기한(10/22). 마이크로소프트는 ML-DSA-87 인증서 파일럿으로 '인증 전환' 준비를 촉구.
- **(10월 3주 업데이트) AI 암호분석이 표준화 변수로**: Claude가 NIST 추가 서명 후보 HAWK의 키 강도를 절반으로 낮춰 HAWK가 3라운드에서 철회됨([Anthropic](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)) — 블록체인 진영의 '격자 vs 해시 서명' 논쟁으로 번짐. 코인베이스는 비트코인 PQC 전환 즉시 착수와 P2MR(BIP-360) 등 유연한 설계를 촉구([Coinbase](https://www.coinbase.com/blog/working-together-on-btc-post-quantum-readiness)), 라이트닝·IoT 보안칩(SEALSQ)으로 하이브리드 ML-KEM/ML-DSA 적용 범위가 넓어지는 중.
- **(10월 4주 업데이트) 미 연방 PQC 계획 제출 시한(10/22) 경과, 실무 지표는 여전히 초기**: OMB M-26-15에 따른 기관별 전환 계획 제출 시한이 지났고, 영국·싱가포르는 금융권 양자내성 전환 감독 기대치를 논의([GOV.UK](https://www.gov.uk/government/publications/11th-uk-singapore-financial-dialogue-october-2026-joint-statement/11th-uk-singapore-financial-dialogue-october-2026-joint-statement)). 반면 모바일 앱 97%는 PQC 흔적이 없었다([NowSecure](https://www.nowsecure.com/press-releases/97-of-mobile-apps-show-no-quantum-safe-encryption-nowsecure-analysis-of-more-than-136000-apps-finds/)). Iceberg Pinnacle 1.2는 RSA-2048 해독 추정을 4.8만~7.2만 물리 큐비트로 낮춰 Q-Day 자원 추정 하락 추세를 이어갔다([Iceberg](https://www.iceberg-quantum.com/blog/releases/pinnacle-1-2/)).
- **(11월 1주 업데이트) NIST 전환 일정 확정 + 해독 자원 추정 하락**: NIST IR 8547 최종본이 양자 취약 알고리즘을 2030년 이후 사용 중단 권고, 2035년 이후 금지로 확정했다([NIST](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography)). Alice & Bob은 캣 큐비트 22,593개로 RSA-2048을 해독할 수 있다고 추정했다(비트 플립이 없다는 가정, Gidney 2025 대비 약 40배 적음)([Alice & Bob](https://alice-bob.com/newsroom/alice-bob-sets-record-low-for-quantum-resources-required-to-break-internet-encryption/)). 실무에서는 AWS KMS ML-KEM 지원([AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/))과 IDEMIA의 첫 EMVCo 인증 PQC 결제카드([IDEMIA](https://www.idemia.com/press-release/idemia-secure-transactions-enables-banks-prepare-cards-quantum-era-industry-first-certification-2026-10-29)) 등 인프라 단 채택이 이어졌다.
- **금융권 PQC 전환 시한이 구체화**: 싱가포르 MAS 의견수렴안(핵심 시스템 2030·전체 2034 제안, [MAS](https://www.mas.gov.sg/publications/consultations/2026/consultation-paper-on-quantum-safe-migration-guidance-and-timelines-for-the-financial-sector)), 홍콩 HKMA PQC 툴킷, CISA·NSA·ACSC의 벤더 점검 질문 지침, Let's Encrypt MTC 지원 등 이행 단계 자료가 연이어 나옴.
- **(11월 2주 업데이트) 블록체인 PQ 일정 단축 제안과 조달·클라우드 기본값화**: Ethlabs가 이더리움 양자내성 목표를 2027년(pqai27)으로 앞당기자고 제안하며 Quick Slots를 철회했다(거버넌스 승인 전)([Ethlabs](https://ethlabs.org/writings/pqai27.html)). 미 GSA는 연방 PQC 전환용 상용 제품 RFI(12/7 마감)를 냈고, Azure App Service·Functions는 X25519MLKEM768 하이브리드 TLS 자동 협상을 단계적으로 배포하기 시작했다([Azure](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html)). 국내에서는 한전KDN·한국퀀텀컴퓨팅이 전력망 PQC 실증 MOU를 맺었다.
- **(11월 3주 업데이트) 금융 감독·통신망으로 넓어지는 전환 압력**: IOSCO 최종 보고서가 PQC·암호 민첩성 즉시 준비와 '퀀텀 워싱' 감독을 촉구했고([IOSCO](https://www.iosco.org/library/pubdocs/pdf/IOSCOPD833.pdf)), SK브로드밴드의 부산–싱가포르 해저케이블 QKD+PQC 시험망, SC26의 8,000km 하이브리드 망처럼 'QKD는 단거리·PQC는 장거리'를 한 관리체계로 묶는 하이브리드 구성이 표준 패턴이 되고 있다. AWS VPN·GSA PIV 카드 등 기존 인프라에 PQC를 얹는 사례도 늘었다.
- **(11월 4주 업데이트) 한국 2031·영란은행 '즉각 과제'로 시한이 당겨진다**: 국정원이 국가 중요 시스템 PQC 전환 목표를 2035→2031년으로 앞당기고 알고리즘별 사용연한을 담은 기준·가이드북 초안을 공개했으며([ZDNet Korea](https://zdnet.co.kr/view/?no=20261116155444)), 영란은행 FPC는 PQC 전환을 즉각적 금융안정 우선과제로 규정하고 시스템적 기관이 NCSC 일정(2028/2031/2035)보다 앞서야 한다고 했다([BoE](https://www.bankofengland.co.uk/financial-policy-committee-record/2026/november-2026)). 이더리움 재단의 Keccak-256 권고, 마이크로소프트의 AI 기반 암호 자산 매핑 조직 신설처럼 '인벤토리→전환' 실행 단계 도구화가 빨라지고 있다.
- **(12월 1주 업데이트) AI발 암호 위협이 PQC 시한을 당기다**: 앤트로픽의 AI 도출 격자 논문(실사용 파라미터엔 '은하적' 비용)([CIRG](https://cirg.org/statements/1/)) 직후 NSA가 프런티어 AI의 암호 관련 발견을 근거로 NSS의 즉시 PQC 전환을 권고했고([NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)), NIST는 더 공격적인 폐기 일정을 예고([NIST](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)). 빅테크 9사 공동성명, Cloudflare 2027 전면 전환, NCSC·BSI·ASD·영란은행 동조, 비트코인 급락이 뒤따랐고, 한국은 TLS PQC 지원률 2.3%로 최하위권([Censys](https://censys.com/blog/how-ready-is-the-internet-for-the-post-quantum-transition/)).
- **(12월 2주 업데이트) NSA 권고 이후 각국·업권의 후속 지침 확산**: 한국 과기정통부·KISA가 고위험 시스템 우선의 민간 PQC 전환 가이드 초안과 5대 산업 시범전환 결과를 공개했고([과기정통부](https://www.msit.go.kr/bbs/view.do?bbsSeqNo=94&nttSeqNo=3188067&sCode=user)), 인도 RBI는 금융권 2029년 전면 전환안을 제시했으며([RBI](https://rbi.org.in/SCRIPTS/BS_PressReleaseDisplay.aspx?prid=64154)), 뉴욕주는 유틸리티에 2027-03-15 목표를 명령했다. 구글은 비트코인 키를 블록 시간 내(약 21초) 복구하는 분산 쇼어 공격 추정을 내놨다([Google Research](https://research.google/pubs/quantum-attacks-on-elliptic-curve-cryptography-within-the-block-times-of-most-cryptocurrencies/)).
- **(12월 3주 업데이트) AI발 암호 위협으로 빅테크·가상자산·한국 PQC 일정 전면 가속**: 마이크로소프트가 프런티어 AI의 고전 암호 공격 위험을 이유로 핵심 제품·서비스의 하이브리드 PQC 전환 목표를 2029년에서 2027년 말로 2년 앞당겼고([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/)), 바이낸스는 2027년 1월 말 ML-KEM/ML-DSA 인프라 전환·3월 콜드월렛 이전과 1,000만 달러 업계 지원을 발표했다([Bitcoin.com](https://news.bitcoin.com/security/how-binance-plans-protect-billions-crypto-quantum-threats/)). Alice & Bob·CISPA는 'Shor Cuts' 논문으로 RSA-2048 인수분해 논리 큐비트를 1,200개(시간 효율형 1,388개)·기대 토폴리 게이트를 최대 20% 더 줄였고([QCR](https://quantumcomputingreport.com/alice-bobs-shor-cuts-paper-trims-logical-qubits-toffoli-gates-and-shots-for-factoring-rsa-2048/)), 한국 정부는 2030년 PQC 전주기 기술 자립·독자 '한국형 PQC' 표준 및 QKD·PQC 연계망 로드맵을 공개한 데 이어([연합뉴스](https://www.yna.co.kr/view/AKR20261216104000017)) 금융위가 12월 23일 전 금융권 첫 양자보안 간담회를 소집했다([연합뉴스](https://www.yna.co.kr/view/AKR20261219054300002)).
- **(12월 4주 업데이트) '2027년 말' 빅테크 시한과 2031년 정부 시한이 동조화**: 마이크로소프트(#83)에 이어 메타도 AI 지원 암호분석을 이유로 PQC 완화를 2027년 말까지 끝내고 인증 체계도 함께 전환하기로 했다([Meta](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/)). 일본 총리는 우선 정부 시스템 2031년·전체 2035년 전환을 지시해([JIJI](https://jen.jiji.com/japan/politics/2026122500812/)) 한국 국정원(2031, #59)과 같은 시점을 택했다. 미 하원 정보·금융위 지도부 서한, HKMA 양자금융 전문가그룹 등 금융권 압박이 커졌고, 앱토스 메인넷·BNB 테스트넷 등 블록체인의 NIST PQ 서명 실적용도 이어졌다. FIPS 206(FN-DSA)·HQC 표준 초안은 여전히 미공개다.

### 항목 (최신순)
- **2026-12-25** [PM Takaichi Instructs Govt Shift to Postquantum Cryptography](https://jen.jiji.com/japan/politics/2026122500812/) — JIJI Press ⭐⭐⭐⭐ · [이슈 #91](https://github.com/litkhai/notes-on-quantum/issues/91)  
  다카이치 사나에 일본 총리가 사이버보안전략본부 회의에서 우선순위가 높은 정부 정보시스템의 암호를 2031년까지 PQC로 전환하라고 지시했다.
- **2026-12-25** [Ruby 4.1.0 Released](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/) — ruby-lang.org ⭐⭐  
  Ruby 4.1.0이 출시돼 openssl gem에 ML-KEM 등 KEM용 encapsulate/decapsulate API가 추가되고(OpenSSL 3.5 이상), RubyGems는 기본으로 ML-DSA로 gem에 서명하며, dRuby는 양측이 OpenSSL 3.5 이상이면 X25519MLKEM768 하이브리드 키 교환을 기본 사용한다.
- **2026-12-22** [Intelligence and Financial Services Lawmakers Push Financial Services Industry to Urgently Embrace Post-Quantum Cryptography](https://financialservices.house.gov/news/documentsingle.aspx?DocumentID=411285) — U.S. House Committee on Financial Services ⭐⭐⭐  
  미 하원 정보위원회와 금융서비스위원회의 여야 위원장·간사 4인(Crawford·Himes·Hill·Waters)이 금융업계 리더들에게 서한을 보내 PQC 전환을 '암호 스프린트'이자 '실패할 수 없는 임무'로 규정하며 긴급한 이행을 촉구했다.
- **2026-12-22** [Bitmine Announces the Post-Quantum Institutional Alliance with Anchorage Digital, BitGo, BNY, Coinbase, Ethereum Institutional, Ethlabs, Fireblocks and Kraken](https://www.prnewswire.com/news-releases/bitmine-immersion-technologies-bmnr-announces-the-post-quantum-institutional-alliance-with-anchorage-digital-bitgo-bny-coinbase-ethereum-institutional-ethlabs-fireblocks-and-kraken-by-payward-to-secure-ethereums-future-302973278.html) — PR Newswire (Bitmine) ⭐⭐⭐  
  최대 이더리움 트레저리 기업 Bitmine이 Anchorage Digital·BitGo·BNY·Coinbase·Fireblocks·Kraken 등과 '포스트 양자 기관 연합'을 결성했다.
- **2026-12-22** [Marvell LiquidSecurity 2 Hardware Security Module Receives NIST Certification for Post-quantum Cryptography Algorithms](https://www.marvell.com/company/newsroom/marvell-liquidsecruity-2-hardware-security-modules-post-quantum-cryptography.html) — Marvell ⭐⭐  
  마벨의 LiquidSecurity 2 HSM이 NIST CMVP에서 ML-KEM(FIPS 203)·ML-DSA(FIPS 204) 인증을 받았다(인증서 #5588, FIPS 140-3 레벨 3, 2031년 11월까지 유효).
- **2026-12-21** [Accelerating Meta’s Migration to Post-Quantum Cryptography](https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/) — Engineering at Meta ⭐⭐⭐⭐ · [이슈 #90](https://github.com/litkhai/notes-on-quantum/issues/90)  
  메타가 최근 AI 지원 암호분석이 현행 암호의 보안 여유를 줄였다며 PQC 전환을 가속해 계획된 완화 조치를 2027년 말까지 완료하겠다고 발표했다.
- **2026-12-21** [HKMA establishes Quantum Finance Expert Group to prepare financial sector for quantum era](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/12/20261221-4/) — HKMA ⭐⭐⭐  
  홍콩금융관리국(HKMA)이 금융기관·학계·기술기업으로 구성된 '양자금융 전문가그룹'을 출범해 PQC 단계적 도입·암호 민첩성, QKD 시범사업, 리스크 모델링 등 양자컴퓨팅 금융 응용을 다루기로 했다.
- **2026-12-21** [Aptos activates opt-in post-quantum signatures on mainnet via AIP-137](https://cryptobriefing.com/aptos-post-quantum-signatures-mainnet-aip-137/) — Crypto Briefing ⭐⭐  
  앱토스가 거버넌스 제안 AIP-137(찬성 3억990만 APT, 반대 0)을 통해 NIST FIPS 205 해시 기반 서명 SLH-DSA-SHA2-128s를 메인넷에서 선택적으로 활성화했다(12/21 15:22 UTC).
- **2026-12-21** [Hooke Upgrade of BSC (BEP-736: Post-Quantum Signature Verification Precompiles)](https://docs.bnbchain.org/announce/hooke-bsc/) — BNB Chain Docs ⭐⭐  
  BNB 스마트체인의 Hooke 하드포크가 12월 21일 Chapel 테스트넷에서 활성화돼 ML-DSA-65(FIPS 204)·SLH-DSA-SHA2-128s(FIPS 205) 서명 검증 프리컴파일(BEP-736)이 도입됐다.
- **2026-12-20** [금융권, 양자컴퓨터 위협에 공동 대응…양자내성암호 전환 논의](https://www.yna.co.kr/view/AKR20261219054300002) — 연합뉴스 ⭐⭐⭐  
  금융위원회가 12월 23일 이억원 금융위원장 주재로 유관기관과 업권별 협회가 참석하는 전 금융권 첫 양자보안 간담회를 개최한다.
- **2026-12-19** [Alice & Bob’s “Shor Cuts” Paper Trims Logical Qubits, Toffoli Gates, and Shots for Factoring RSA-2048](https://quantumcomputingreport.com/alice-bobs-shor-cuts-paper-trims-logical-qubits-toffoli-gates-and-shots-for-factoring-rsa-2048/) — Quantum Computing Report ⭐⭐⭐⭐ · [이슈 #85](https://github.com/litkhai/notes-on-quantum/issues/85)  
  Alice & Bob과 CISPA(Antoine Joux) 연구진이 'Shor Cuts'(arXiv:2612.28634) 논문에서 전처리·위상 누적 양자 코어·후처리 3단계 최적화로 RSA-2048 인수분해 논리 자원을 크게 줄였다.
- **2026-12-18** [Accelerating the transition to stronger cryptography](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/) — Microsoft Security Blog ⭐⭐⭐⭐⭐ · [이슈 #83](https://github.com/litkhai/notes-on-quantum/issues/83)  
  마이크로소프트 Azure CTO 마크 러시노비치가 프런티어 AI의 고전 암호 공격 발견 위험 증가를 이유로 핵심 제품·서비스의 PQC 및 하이브리드 암호 전환 목표를 기존 2029년에서 2027년 말로 2년 단축한다고 발표했다.
- **2026-12-17** [How Binance Plans to Protect Billions in Crypto From Quantum Threats](https://news.bitcoin.com/security/how-binance-plans-protect-billions-crypto-quantum-threats/) — Bitcoin.com News ⭐⭐⭐⭐ · [이슈 #86](https://github.com/litkhai/notes-on-quantum/issues/86)  
  세계 최대 가상자산 거래소 바이낸스가 양자내성 보안 로드맵을 공개했다.
- **2026-12-16** ["2030년까지 PQC 전주기 기술 자립"…'한국형 PQC' 추진(종합)](https://www.yna.co.kr/view/AKR20261216104000017) — 연합뉴스 ⭐⭐⭐⭐ · [이슈 #84](https://github.com/litkhai/notes-on-quantum/issues/84)  
  과기정통부가 '2026 국가전략기술 서밋'에서 발표한 국가전략기술 임무중심 혁신로드맵을 통해 2030년까지 PQC 전주기 기술 자립과 독자적인 '한국형 PQC(KPQC)' 표준 마련을 추진한다고 밝혔다.
- **2026-12-11** [PSC Chair Orders Critical Electric, Gas and Steam Utilities to Protect Infrastructure and Operations Systems in Response to Recent AI Developments in Cryptography](https://dps.ny.gov/news/psc-chair-orders-critical-electric-gas-and-steam-utilities-protect-infrastructure-and) — New York Department of Public Service ⭐⭐⭐  
  뉴욕주 공공서비스위원회(PSC)가 주요 전력·가스·증기 유틸리티에 NSA 12/2 권고 검토와 NIST 승인 PQC 도입 계획 수립을 명령하고, 가장 중요한 시스템은 2027년 3월 15일까지 전환을 목표로 하도록 했다.
- **2026-12-09** [과기정통부, '양자내성암호 전환' 민간 확산 발판 마련](https://www.msit.go.kr/bbs/view.do?bbsSeqNo=94&nttSeqNo=3188067&sCode=user) — 과학기술정보통신부 ⭐⭐⭐⭐ · [이슈 #75](https://github.com/litkhai/notes-on-quantum/issues/75)  
  과기정통부·KISA가 '민간 양자내성암호(PQC) 전환 가이드' 초안을 공개하고 2026년 통신·금융·교통·국방·우주 5대 산업 PQC 시범전환 결과를 발표했다.
- **2026-12-09** [Report of the Expert Committee on Quantum Secure and Adaptive Financial Ecosystem (Q-SAFE)](https://rbi.org.in/SCRIPTS/BS_PressReleaseDisplay.aspx?prid=64154) — Reserve Bank of India ⭐⭐⭐⭐ · [이슈 #76](https://github.com/litkhai/notes-on-quantum/issues/76)  
  인도중앙은행(RBI) Q-SAFE 위원회가 금융권 양자 대비 로드맵 'SETU 프레임워크'(4원칙·8기둥·21개 권고)를 공개하고 12월 22일까지 의견을 받는다.
- **2026-12-09** [Sui Releases Post-Quantum Plans and Signature Support on Sui Mainnet](https://www.sui.io/blog/post-quantum-signatures-mainnet) — Sui ⭐⭐  
  Sui 메인넷이 프로토콜 145에서 ML-DSA-65(FIPS 204) 계정 서명을 선택형으로 지원하기 시작했다.
- **2026-12-08** [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://research.google/pubs/quantum-attacks-on-elliptic-curve-cryptography-within-the-block-times-of-most-cryptocurrencies/) — Google Research (arXiv:2612.13694) ⭐⭐⭐⭐ · [이슈 #77](https://github.com/litkhai/notes-on-quantum/issues/77)  
  구글 퀀텀 AI(Gidney·Babbush 등)와 KTH 연구진이 쇼어 ECDLP 공격을 키와 무관한 사전 '프라이밍' 단계와 온라인 단계로 나누고 여러 양자컴퓨터에 분산해, 양자 링크로 연결된 13대(또는 고전 네트워크 37대)의 미래 초전도 컴퓨터가 비트코인 secp256k1 개인키를 약 21초에 복구할 수 있다고 추정했다.
- **2026-12-04** [AI發 암호 위협에 빅테크 경고…정부 "PQC전환 가이드라인 준비"(종합)](https://www.yna.co.kr/view/AKR20261204120551017) — 연합뉴스 ⭐⭐⭐  
  미국발 경고 이후 과기정통부가 기존 PQC 전환 계획 이행을 서두르고 PQC 시범전환 성과 발표회와 민간 기업 전환 가이드라인을 준비 중이라고 밝혔다.
- **2026-12-03** [NIST Statement on Implications of Recent Research on Cryptographic Security](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) — NIST ⭐⭐⭐⭐ · [이슈 #63](https://github.com/litkhai/notes-on-quantum/issues/63)  
  NIST가 앤트로픽 연구 결과를 검토한 뒤 자체 PQC 표준의 안전성에 여전히 확신한다고 밝히면서도, 조직들이 PQC 전환을 공격적으로 앞당겨야 한다고 촉구했다.
- **2026-12-03** [BSI rät zu zügigem und konsequentem Umstieg auf quantensichere Kryptografie](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261203_Umstieg_quantensichere_Kryptografie.html) — BSI (독일) ⭐⭐⭐  
  독일 BSI가 최근 AI 성과를 검토한 뒤 기업·기관에 양자내성 암호로의 신속한 전환을 권고했다.
- **2026-12-03** [Acting now on post-quantum cryptography](https://www.cyber.gov.au/blog/acting-now-on-post-quantum-cryptography) — ASD (cyber.gov.au) ⭐⭐  
  호주 ASD가 미국 권고를 지지하며, 양자컴퓨터뿐 아니라 프런티어 AI의 암호 약점 발견 가능성도 전환을 서두를 이유라고 밝혔다.
- **2026-12-03** [NSA and Big Tech sound alarm over AI threat to encryption](https://www.reuters.com/5f374b32b07b/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/) — Reuters ⭐⭐⭐  
  NSA와 빅테크의 경고 직후 비트코인이 하루 새 약 14% 급락해 2024년 8월 이후 최저 수준(약 5만 달러대)을 기록하고 가상자산 시가총액이 2조 달러 아래로 떨어졌다.
- **2026-12-02** [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — NSA ⭐⭐⭐⭐⭐ · [이슈 #63](https://github.com/litkhai/notes-on-quantum/issues/63)  
  NSA가 국가안보시스템(NSS) 운영자·공급사에 PQC 전환을 '즉시' 가속하라고 권고하고 'Immediate Actions to Push Toward Post-Quantum' 지침을 냈다.
- **2026-12-02** [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/) — OpenAI (Amazon·Anthropic·Apple·Cloudflare·Google·Meta·Microsoft·OpenAI·Oracle) ⭐⭐⭐⭐ · [이슈 #63](https://github.com/litkhai/notes-on-quantum/issues/63)  
  아마존·앤트로픽·애플·클라우드플레어·구글·메타·마이크로소프트·오픈AI·오라클 9개사가 미국 정부 권고를 지지하며 NIST PQC 표준 알고리즘으로 가능한 한 빨리 전환하자는 공동 성명을 냈다.
- **2026-12-02** [NCSC advises urgent action on migration to post-quantum cryptography](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) — NCSC (UK) ⭐⭐⭐  
  영국 NCSC가 NSA 권고에 맞춰, 고가치 데이터·핵심 시스템 운영 조직은 최우선 조치를 2031년 1월 1일까지 마치는 기존 일정을 지켜야 한다고 강조하고 NCSC PQC TLS 프로파일 채택을 권했다.
- **2026-12** [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) — Cloudflare Blog ⭐⭐⭐  
  클라우드플레어가 전면 PQC 전환 목표를 2029년에서 2027년 말로 2년 앞당겼다.
- **2026-12** [Exclusive: Bank of England urged lenders to upgrade quantum security as soon as possible](https://finance.yahoo.com/technology/ai/articles/exclusive-bank-england-urged-lenders-161847028.html) — Reuters (via Yahoo Finance) ⭐⭐⭐  
  로이터 단독 보도에 따르면 영란은행이 12월 2일 첫 시스템 회복력 위원회(Systemic Resilience Council) 회의에서 은행들에 PQC 전환을 가능한 한 빨리 하라고 촉구했다.
- **2026-12** [How ready is the Internet for the post-quantum transition?](https://censys.com/blog/how-ready-is-the-internet-for-the-post-quantum-transition/) — Censys ⭐⭐  
  Censys 집계에 따르면 TLS 서비스 약 1억 3,395만 개 중 2,692만 개(20.1%)가 PQC 키 교환을 1개 이상 지원한다.
- **2026-12** [Codeword Masking Can Be Harmful Under Replay Attacks on HQC (ASIACRYPT 2026)](https://link.springer.com/chapter/10.1007/978-3-032-45186-6_2) — Springer (ASIACRYPT 2026) / DGIST ⭐⭐  
  DGIST 김영식 교수팀이 NIST가 차기 표준으로 선정한 HQC의 실제 하드웨어(STM32) 구현에서 부채널·재전송(replay) 공격 취약점을 규명해 ASIACRYPT 2026에서 발표했다.
- **2026-11-30** [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) — CIRG (Cryptography Incident Review Group) ⭐⭐⭐⭐⭐ · [이슈 #64](https://github.com/litkhai/notes-on-quantum/issues/64)  
  앤트로픽이 AI로 도출한 격자 암호 논문 4편(Lean 4 형식 증명 포함)을 공개했고, 핵심은 2의 거듭제곱 원분환 위 저랭크 모듈 격자(Module-LWE 일부 포함)에 대한 양자 준다항 시간 알고리즘이다.
- **2026-11-27** [지큐티코리아, 글로벌 팁스 선정…양자암호통신 기술 개발에 50억원 확보](https://www.etnews.com/20261127000084) — 전자신문 ⭐⭐  
  지큐티코리아가 중기부 글로벌 팁스에 선정돼 4년간 50억 원을 확보, 기존 광통신망에서 데이터와 양자신호를 동시에 보내는 광집적회로(PIC) 기반 QKD 모듈을 개발한다.
- **2026-11-26** [Financial Policy Committee Record – November 2026](https://www.bankofengland.co.uk/financial-policy-committee-record/2026/november-2026) — Bank of England ⭐⭐⭐⭐  
  영란은행 금융정책위원회(FPC)가 양자내성암호로의 질서 있는 전환을 '즉각적인 금융안정 우선과제'로 규정했다.
- **2026-11-26** [[K양자, 산업화로]〈모빌리티〉판교 자율주행버스, 양자보안으로 주행정보 지킨다](https://www.etnews.com/20261126000254) — 전자신문 ⭐⭐  
  SK브로드밴드 컨소시엄이 판교 8.3㎞ 자율주행 '판타G버스' 노선에서 유선 광망에는 QKD, 차량–도로변 무선(V2X)에는 KCMVP 2등급 PQC 칩(KCS QKEV7)을 적용하고 중앙 키관리로 묶은 양자보안을 실증했다.
- **2026-11-24** [PQAI #1: One hash to rule them all — Keccak-256 for Ethereum's post-quantum, post-AI era](https://blog.ethereum.org/2026/11/24/pqai-1) — Ethereum Foundation Blog ⭐⭐⭐  
  이더리움 재단이 해시 기반 양자내성 암호에 쓸 해시로 Keccak-256을 권고했다(Fiat-Shamir는 Keccak-duplex, 키 유도·PRNG는 SHAKE256).
- **2026-11-23** [Microsoft establishes Israeli team to prepare encryption systems for the quantum era](https://www.calcalistech.com/ctechnews/article/r1akl00bj7e) — Calcalist (Ctech) ⭐⭐⭐  
  마이크로소프트가 이스라엘 R&D센터에 인바르 바디안이 이끄는 암호 보안 개발조직을 신설해 AI·자율 에이전트로 조직의 암호 자산을 지속 매핑하고 위험 우선순위화·취약점 조치를 돕는 기능을 만든다.
- **2026-11-23** [Q.security Launches with $11.5M to Make Enterprise Cryptography Quantum-Safe](https://www.globenewswire.com/news-release/2026/11/23/3408334/0/en/q-security-launches-with-11-5m-to-make-enterprise-cryptography-quantum-safe.html) — GlobeNewswire (Q.security) ⭐⭐  
  전 코인베이스 임원들이 세운 Q.security가 캐슬아일랜드벤처스 주도(뉴욕라이프·코인베이스 벤처스 참여) 1,150만 달러 시드로 스텔스를 벗었다.
- **2026-11-20** [KT and LG Electronics Demonstrate Quantum Secure Direct Communication](https://thequantuminsider.com/2026/11/20/kt-lg-electronics-quantum-secure-direct-communication/) — The Quantum Insider ⭐⭐⭐  
  KT와 LG전자가 정보 자체를 양자 상태로 실어 보내는 양자 보안 직접통신(QSDC) 시스템으로 1,024비트 이미지와 문자 데이터를 전송·복원하는 데 성공했다.
- **2026-11-19** [Implications of Quantum Computing on Financial Markets — Final Report (FR/07/26)](https://www.iosco.org/library/pubdocs/pdf/IOSCOPD833.pdf) — IOSCO ⭐⭐⭐⭐ · [이슈 #55](https://github.com/litkhai/notes-on-quantum/issues/55)  
  국제증권감독기구(IOSCO)가 양자컴퓨팅의 금융시장 영향 최종 보고서를 냈다.
- **2026-11-19** [SKB, 한국-싱가포르 해저케이블 구간 '양자 보안' 국제 시험망 구축 나선다](https://www.skbroadband.com/newsroom/4998) — SK브로드밴드 뉴스룸 ⭐⭐⭐  
  SK브로드밴드가 해저케이블 SJC2의 부산–싱가포르 구간에 양자보안 국제 시험망을 구축한다.
- **2026-11-19** [AWS Site-to-Site VPN now supports post-quantum key exchanges](https://aws.amazon.com/about-aws/whats-new/2026/11/site-to-site-vpn-post-quantum/) — AWS ⭐⭐⭐  
  AWS Site-to-Site VPN이 IPsec 터널에 양자내성 키 교환을 설정할 수 있게 됐다(CreateVpnConnection·ModifyVpnTunnelOptions API).
- **2026-11-18** [Luxquanta collaborates in hybrid quantum-safe high-speed networking across 8,000 km connects US and Europe](https://luxquanta.com/resources/luxquanta-collaborates-in-hybrid-quantum-safe-high-speed-networking-across-8000-km-connects-us-and-europe-with-an-adaptive-cryptoagile-solution/) — Luxquanta ⭐⭐⭐  
  SC26에서 Luxquanta·바스크대(EHU)·Ciena·GÉANT·PCSS·RedIRIS·SURF가 빌바오–암스테르담–시카고 약 8,000km 하이브리드 양자안전망을 시연했다.
- **2026-11-17** [GSA says post-quantum work on PIV cards shows new encryption can work on old tech](https://cyberscoop.com/gsa-post-quantum-encryption-piv-cards/) — CyberScoop ⭐⭐  
  미 연방조달청(GSA)이 직원 신분증(PIV 스마트카드) 칩에 PQC 알고리즘을 직접 올려 새 자격증명을 발급하고 관련 정책·인증·HSM까지 구축했다고 밝혔다.
- **2026-11-16** [국정원, PQC 전환 목표 4년 당겼다...2031년 완료](https://zdnet.co.kr/view/?no=20261116155444) — ZDNet Korea ⭐⭐⭐⭐⭐ · [이슈 #59](https://github.com/litkhai/notes-on-quantum/issues/59)  
  국정원이 관계부처 합동 회의를 거쳐 국가 기밀·기반시설 등 중요 시스템의 PQC 전환 목표를 2035년에서 2031년으로 4년 앞당겼다.
- **2026-11-13** [Malaysia only Asean country at highest tier for post-quantum cryptography readiness, says Zahid](https://www.thestar.com.my/news/nation/2026/11/13/malaysia-only-asean-country-at-highest-tier-for-post-quantum-cryptography-readiness-says-zahid) — The Star (Bernama) ⭐⭐  
  말레이시아 부총리가 'Asean Post-Quantum Cryptography Readiness 2026' 보고서에서 말레이시아가 아세안 국가 중 유일하게 PQC 전환 준비도 1등급(Tier 1)을 받았다고 의회 서면답변에서 밝혔다.
- **2026-11-12** [Introducing Strongpoint MPC: Post-Quantum MPC, Without the Compromises](https://www.projecteleven.com/blog/introducing-strongpoint-mpc-post-quantum-mpc-without-the-compromises) — Project Eleven ⭐⭐  
  Project Eleven이 해시 기반 PQ 서명(이더리움의 leanSPHINCS·leanXMSS)용 딜러리스 임계값 서명 제품 Strongpoint MPC를 커스터디 플랫폼에 출시했다.
- **2026-11-12** [한전KDN·한국퀀텀컴퓨팅, 전력·에너지 분야 양자기술 협약](https://www.quantumtimes.net/news/articleView.html?idxno=57271) — 양자신문 ⭐⭐  
  한전KDN과 한국퀀텀컴퓨팅(KQC)이 국가 PQC 전환 정책 대응과 에너지 분야 양자컴퓨팅 사업 발굴을 위한 MOU를 11월 12일 체결했다.
- **2026-11-11** [An Ethlabs view on post-quantum and post-AI timelines: pqai27](https://ethlabs.org/writings/pqai27.html) — Ethlabs (Ethereum Magicians) ⭐⭐⭐⭐  
  이더리움 연구 비영리단체 Ethlabs가 이더리움의 양자내성(및 'AI 이후' 내성) 목표를 2027년으로 앞당기자는 pqai27을 제안했다.
- **2026-11-09** [GSA Seeks Industry Input on Post-Quantum Cryptography Readiness](https://www.executivegov.com/articles/gsa-rfi-post-quantum-cryptography-readiness) — ExecutiveGov ⭐⭐⭐  
  미 연방조달청(GSA) 연방조달서비스가 연방기관의 PQC 전환을 지원할 상용 제품·서비스에 대한 정보요청(RFI)을 11월 9일 게시했다(마감 12월 7일).
- **2026-11-09** [Preparing Azure App Service and Azure Functions TLS for post-quantum cryptography](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) — Microsoft Azure App Service Blog ⭐⭐⭐  
  Azure App Service와 Azure Functions가 인바운드 TLS 1.3 연결에 하이브리드 키교환 X25519MLKEM768 지원을 단계적으로 배포한다.
- **2026-11-06** [Consultation Paper on Quantum-Safe Migration Guidance and Timelines for the Financial Sector (P019-2026)](https://www.mas.gov.sg/publications/consultations/2026/consultation-paper-on-quantum-safe-migration-guidance-and-timelines-for-the-financial-sector) — Monetary Authority of Singapore ⭐⭐⭐⭐ · [이슈 #46](https://github.com/litkhai/notes-on-quantum/issues/46)  
  싱가포르 MAS가 금융기관의 양자내성 전환 감독 기대와 일정을 제시하는 의견수렴안(P019-2026)을 공개했다(의견 마감 11/23).
- **2026-11-05** [Post-Quantum Questions to Ask Your Vendors](https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors) — CISA / NSA / ASD's ACSC ⭐⭐⭐  
  CISA·NSA·호주 ACSC가 공급업체의 PQC 전환 준비도를 평가하기 위한 공동 지침과 점검 질문 목록을 발표했다.
- **2026-11-05** [€1M from Sovereign Tech Agency to Fuel Post-Quantum Readiness at Let's Encrypt](https://letsencrypt.org/2026/11/05/sta-pq-funding) — Let's Encrypt (ISRG) ⭐⭐⭐  
  독일 Sovereign Tech Agency가 2027년 말까지 Let's Encrypt의 양자내성 Merkle Tree Certificate(MTC) 인증기관 개발에 100만 유로 이상을 지원한다.
- **2026-11-02** [HKMA and HKUST launch PQC Toolkit to support banks' quantum preparedness](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-6/) — Hong Kong Monetary Authority ⭐⭐⭐  
  홍콩금융관리국(HKMA)과 HKUST가 은행의 PQC 전환 거버넌스·암호자산 평가·우선순위·공급업체 관리를 돕는 PQC 툴킷을 공개했다.
- **2026-11** [How Many Keys Must a Quantum Computer Break to Take Over a Blockchain? A Quantum Nakamoto Coefficient for Fifteen Proof-of-Stake Networks](https://arxiv.org/abs/2611.33413) — arXiv ⭐⭐  
  지분증명(PoS) 15개 네트워크에서 합산 투표권이 1/3 등 임계치를 넘는 최소 검증자 키 수(양자 나카모토 계수)를 계산한 프리프린트로, 14개 네트워크는 2~18개 키만 깨도 최종성을 훼손할 수 있었고 이더리움은 7,682개가 필요했다(11/15 데이터).
- **2026-10-29** [Alice & Bob sets record low for quantum resources required to break internet encryption](https://alice-bob.com/newsroom/alice-bob-sets-record-low-for-quantum-resources-required-to-break-internet-encryption/) — Alice & Bob ⭐⭐⭐⭐ · [이슈 #41](https://github.com/litkhai/notes-on-quantum/issues/41)  
  Alice & Bob이 캣 큐비트 기반 쇼어 알고리즘으로 RSA-2048을 물리 큐비트 22,593개로 3.14일에, ECDLP-256을 29,588개 이하로 61.8분에 풀 수 있다는 자원 추정을 발표했다(IACR ePrint 2026/2665).
- **2026-10-29** [IDEMIA Secure Transactions enables banks to prepare cards for the quantum era with industry-first certification](https://www.idemia.com/press-release/idemia-secure-transactions-enables-banks-prepare-cards-quantum-era-industry-first-certification-2026-10-29) — IDEMIA ⭐⭐⭐  
  IDEMIA Secure Transactions가 PQC와 암호 민첩성을 갖춘 결제카드 플랫폼으로 업계 최초 EMVCo 인증을 받았다고 발표했다.
- **2026-10-29** [Subexponential-time elliptic curve discrete logarithms](https://ellipticnews.wordpress.com/2026/10/29/subexponential-time-elliptic-curve-discrete-logarithms/) — ellipticnews (Steven Galbraith) ⭐⭐⭐  
  보훔 루르대·막스플랑크 보안연구소 연구진이 10월 28일 GitHub에 '타원곡선 이산로그(ECDLP)의 준지수 시간 알고리즘' 논문을 공개했다.
- **2026-10-27** [NIST Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards (NIST IR 8547 final)](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography) — NIST ⭐⭐⭐⭐⭐ · [이슈 #40](https://github.com/litkhai/notes-on-quantum/issues/40)  
  NIST가 PQC 전환 로드맵 NIST IR 8547 최종본을 발표했다.
- **2026-10-27** [What's new: IBM Quantum Safe enables confident post-quantum cryptography migration](https://www.ibm.com/new/announcements/what-s-new-ibm-quantum-safe-enables-confident-post-quantum-cryptography-migration) — IBM ⭐⭐  
  IBM이 PQC 전환용 IBM Quantum Safe 제품군 업데이트를 발표했다.
- **2026-10-26** [AWS KMS now supports ML-KEM post-quantum key encapsulation](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/) — AWS ⭐⭐⭐  
  AWS KMS가 ML-KEM(512/768/1024) 키 캡슐화를 지원하기 시작했다.
- **2026-10-26** [IST, 군통신 SIM에 양자내성암호 얹는다](https://zdnet.co.kr/view/?no=20261026145645) — ZDNet Korea ⭐⭐  
  IDEMIA Secure Transactions(IST)가 과기정통부·KISA '2026년 양자내성암호 시범전환 사업'에서 KT의 국방부·육군정보통신학교 확대 시범사업에 협력해, 양자내성 SIM 스마트카드 플랫폼에 NIST 표준과 KpqC 알고리즘을 함께 구현한다.
- **2026-10-26** [SEALSQ Announces Intent to Acquire Capacity and Operational Services Associated with 12 WISeSat.Space Satellites for QSOC](https://www.sealsq.com/investors/news-releases/sealsq-announces-intent-to-acquire-capacity-and-operational-services-associated-with-12-wisesat.space-satellites-for-qsoc) — SEALSQ ⭐⭐  
  SEALSQ가 PQC 기반 위성 통신 서비스(QSOC)를 위해 WISeSat 위성 12기의 용량·운영 서비스를 확보하는 구속력 있는 의향서(LOI, 약 1,500만 달러)를 발표했다.
- **2026-10-23** [Bringing post-quantum cryptography to geographically fenced key management](https://blog.cloudflare.com/post-quantum-geo-key-manager/) — Cloudflare Blog ⭐⭐  
  Cloudflare가 데이터 현지화(DLS)용 포스트퀀텀 GeoKey Manager를 비공개 베타로 출시했다(GA는 2027년 1분기 예정).
- **2026-10-22** [Pinnacle 1.2: order-of-magnitude lower spacetime cost and RSA-2048 with ~48k-72k qubits](https://www.iceberg-quantum.com/blog/releases/pinnacle-1-2/) — Iceberg Quantum ⭐⭐⭐  
  Iceberg Quantum이 QLDPC 기반 Pinnacle 아키텍처 1.2를 공개하며 시공간 비용을 1.0 대비 한 자릿수(10배) 낮췄다고 밝혔다.
- **2026-10-20** [11th UK-Singapore Financial Dialogue October 2026: Joint Statement](https://www.gov.uk/government/publications/11th-uk-singapore-financial-dialogue-october-2026-joint-statement/11th-uk-singapore-financial-dialogue-october-2026-joint-statement) — GOV.UK (HM Treasury) ⭐⭐  
  제11차 영국-싱가포르 금융대화에서 양국이 양자 보안과 금융회사의 양자내성 기술 전환에 대한 감독 기대치를 논의했다.
- **2026-10-20** [97% of Mobile Apps Show No Quantum-Safe Encryption, NowSecure Analysis of More Than 136,000 Apps Finds](https://www.nowsecure.com/press-releases/97-of-mobile-apps-show-no-quantum-safe-encryption-nowsecure-analysis-of-more-than-136000-apps-finds/) — NowSecure ⭐⭐  
  NowSecure가 iOS·안드로이드 앱 136,711개를 분석한 결과 97%에서 탐지 가능한 포스트퀀텀 암호 코드가 없었다고 발표했다.
- **2026-10-15** [Post-quantum updates to our TLS guidance](https://www.ncsc.gov.uk/blogs/post-quantum-updates-to-our-tls-guidance) — NCSC (UK) ⭐⭐⭐⭐ · [이슈 #24](https://github.com/litkhai/notes-on-quantum/issues/24)  
  영국 NCSC가 RFC 10024(TLS 1.3 하이브리드 키합의) 발행에 맞춰 TLS 지침을 개정해 하이브리드와 순수 PQC 구성을 모두 권장했다.
- **2026-10-15** [Palm Beach State College announces launch of first segment of the nation's first statewide quantum-safe network](https://news.pbsc.edu/stories/2026/palm-beach-state-college-announces-launch-of-first-segment-of-the-nations-first-statewide-quantum-safe-network.php) — Palm Beach State College ⭐⭐  
  플로리다주 첫 양자안전 네트워크 구간이 팜비치 주립대(PBSC)–플로리다 애틀랜틱대(FAU) 사이에 개통됐다.
- **2026-10-14** [Advisory on Quantum-Safe Migration for Organisations](https://www.csa.gov.sg/alerts-and-advisories/advisories/advisory-on-quantum-safe-migration-for-organisations/) — Cyber Security Agency of Singapore ⭐⭐⭐⭐ · [이슈 #24](https://github.com/litkhai/notes-on-quantum/issues/24)  
  싱가포르 사이버보안청(CSA)이 핵심정보기반시설(CII)은 2031년, 기타 조직은 2035년까지 양자내성 전환을 마치도록 하는 권고와 단계별 실무 지침을 발표했다.
- **2026-10-14** ['Q-데이 임박'에 양자내성 전환 속도전…MS "현실적 판단 필요한 때"](https://www.ddaily.co.kr/page/view/2026101413282649505) — 디지털데일리 ⭐⭐  
  싱가포르 국제사이버주간(SICW 2026) 패널에서 MS·IBM·인피니언·CISA·이스라엘 INCD 관계자들이 PQC 전환 현실성을 논의했다.
- **2026-10-13** [Working Together on Bitcoin's Post-Quantum Readiness](https://www.coinbase.com/blog/working-together-on-btc-post-quantum-readiness) — Coinbase ⭐⭐⭐  
  전체 비트코인의 약 5%를 보관하는 코인베이스가 비트코인 PQC 전환 준비를 지금 시작해야 한다며 선호 설계를 제시했다.
- **2026-10-13** [Researchers Build First Working Post-Quantum Defense for Bitcoin's Lightning Network (PQLN)](https://bitcoinmagazine.com/news/quantum-defense-for-bitcoins-lightning) — Bitcoin Magazine ⭐⭐  
  East Texas A&M 등 연구진이 비트코인 라이트닝 네트워크의 오프체인 통신·인보이스·결제 경로에 ML-DSA 서명과 ML-KEM 키 교환을 기존 암호와 겹쳐 적용한 하이브리드 PQC 설계(PQLN)를 rust-lightning으로 구현했다.
- **2026-10-12** [Umstellung auf Post-Quanten-Kryptografie: Leitlinie zur nationalen Umsetzung der EU-Roadmap veröffentlicht](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261012_Leitlinie-PQC.html) — BSI (독일 연방정보보안청) ⭐⭐⭐⭐ · [이슈 #24](https://github.com/litkhai/notes-on-quantum/issues/24)  
  독일 내무부·디지털부·BSI가 EU PQC 로드맵의 국내 이행 지침을 공동 발표했다.
- **2026-10-12** [SEALSQ Unveils VaultIC409, a Quantum-Ready Secure Element](https://www.sealsq.com/investors/news-releases/sealsq-unveilsvaultic409-a-quantum-ready-secure-element-designed-for-the-next-generation-of-connected-devices) — SEALSQ ⭐⭐  
  SEALSQ가 QS7001 플랫폼 기반 보안칩 VaultIC409를 공개했다.
- **2026-10-08** [Post-quantum authentication: Why organizations should start testing certificate ecosystems now](https://www.microsoft.com/en-us/security/blog/2026/10/08/post-quantum-authentication-why-organizations-should-start-testing-certificate-ecosystems-now/) — Microsoft Security Blog ⭐⭐⭐  
  마이크로소프트가 8월 27일 시작한 PQC TLS 파일럿(ML-DSA-87 루트, DigiCert·Sectigo 등 7개 CA 참여)을 소개하며 인증서 의존성 인벤토리와 비운영 환경 테스트를 지금 시작하라고 권고했다.
- **2026-10-07** [Europol urges early action to protect cryptocurrencies and sensitive data from quantum threats](https://www.europol.europa.eu/media-press/newsroom/news/europol-urges-early-action-to-protect-cryptocurrencies-and-sensitive-data-quantum-threats) — Europol ⭐⭐⭐  
  유로폴이 두 건의 보고서를 내고 양자컴퓨터가 공개키로부터 암호화폐 지갑 개인키를 노출시킬 수 있다고 경고했다.
- **2026-10-07** [NSA's 2027 PQC gate for national-security systems (CNSA 2.0)](https://quantakrypto.com/news/2026-10-07/nsa-pqc-resource-hub-2027-nss-deadline) — QuantaKrypto ⭐⭐⭐⭐  
  NSA CNSA 2.0에 따라 2027년 1월 1일부터 신규 국가안보시스템(NSS) 조달품은 양자내성 알고리즘을 지원해야 한다.
- **2026-10** [Post-Quantum Encryption Worldwide (Cloudflare Radar)](https://radar.cloudflare.com/post-quantum) — Cloudflare Radar ⭐⭐⭐  
  Cloudflare Radar는 PQ 암호화 트래픽 비율과 오리진 서버의 X25519MLKEM768 지원률(검색 시점 약 16% 수준)을 실시간으로 보여준다.
- **2026-09-17** [양자내성암호 전환, 내년부터 공공 사이버보안 실태 평가에 반영 (국정원 PQC 전환 종합 추진계획)](https://zdnet.co.kr/view/?no=20260920204430) — ZDNet Korea ⭐⭐⭐⭐⭐ · [이슈 #22](https://github.com/litkhai/notes-on-quantum/issues/22)  
  국정원이 2대 전략·6대 과제·59개 세부과제의 'PQC 전환 종합 추진계획'을 공개했다.
- **2026-09-07** [EF Protocol: Current and Emerging Priorities](https://blog.ethereum.org/2026/09/07/protocol-priorities) — Ethereum Foundation Blog ⭐⭐⭐  
  이더리움 재단이 양자내성을 최우선 과제로 올리고 2029년 12월까지 실행·합의·데이터 계층 전반의 완전한 양자내성을 목표로 제시했다.
- **2026-08** [RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html) — RFC Editor (IETF) ⭐⭐⭐⭐  
  IETF가 TLS 1.3용 하이브리드 키합의 표준 RFC 10024를 발행했다.
- **2026-07-28** [Discovering cryptographic weaknesses with Claude (HAWK key-recovery attack; HAWK withdrawn from NIST round 3)](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) — Anthropic ⭐⭐⭐⭐ · [이슈 #35](https://github.com/litkhai/notes-on-quantum/issues/35)  
  Anthropic이 Claude Mythos Preview를 활용해 NIST 추가 서명 3라운드 후보 HAWK의 키 복구 공격을 개선, 유효 키 강도를 사실상 절반으로 낮췄다고 발표했다.
- **2026-07** [New Windows Features to Secure Today's Data in a Post-Quantum World](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370) — Microsoft Tech Community ⭐⭐⭐  
  윈도우가 ML-KEM 하이브리드 TLS 키교환과 복합(composite) 알고리즘을 지원하고, AD CS의 ML-DSA 인증서 발급이 2026년 5월 정식 제공됐다.
- **2026-06** [OMB M-26-15: Execution of the Migration to Post-Quantum Cryptography](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf) — White House OMB ⭐⭐⭐⭐ · [이슈 #24](https://github.com/litkhai/notes-on-quantum/issues/24)  
  미 백악관 예산관리국(OMB) 메모 M-26-15는 연방 기관에 거버넌스·우선순위·자동 인벤토리·TLS 1.3 일정 등을 담은 PQC 전환계획을 OMB·ONCD에 제출하도록 요구한다.
- **2026-05-06** [정부, 국가 주요 인프라 '양자내성암호 전환' 확대](https://www.yna.co.kr/view/AKR20260506053400017) — 연합뉴스 ⭐⭐⭐⭐  
  과기정통부가 의료·에너지·행정에 이어 통신·금융·교통·국방·우주 5대 분야로 PQC 시범전환을 확대하고 드림시큐리티·케이스마텍 등 사업자를 선정했다.
- **2026-04-07** [Cloudflare targets 2029 for full post-quantum security](https://blog.cloudflare.com/post-quantum-roadmap/) — Cloudflare Blog ⭐⭐⭐⭐⭐ · [이슈 #21](https://github.com/litkhai/notes-on-quantum/issues/21)  
  Cloudflare가 인증(서명)까지 포함한 완전한 PQ 보안 목표를 2029년으로 앞당겼다.
- **2026-03-25** [Quantum frontiers may be closer than they appear (Google's timeline for PQC migration)](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) — Google (blog.google) ⭐⭐⭐⭐⭐ · [이슈 #21](https://github.com/litkhai/notes-on-quantum/issues/21)  
  구글이 PQC 전환 시한을 2029년으로 설정하고 위협모델을 조정해 인증·서명 전환을 우선하기로 했다.
- **2026-03** [Safeguarding cryptocurrency by disclosing quantum vulnerabilities responsibly](https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/) — Google Research ⭐⭐⭐⭐⭐ · [이슈 #20](https://github.com/litkhai/notes-on-quantum/issues/20)  
  구글이 secp256k1 타원곡선 이산로그를 깨는 최적화된 쇼어 회로(논리 큐비트 1,200개 미만·토폴리 9천만 개 등)를 추정하고, 공격 회로 자체는 공개하지 않은 채 영지식증명으로 검증했다.
- **2026-03** [Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits (arXiv:2603.28627)](https://arxiv.org/abs/2603.28627v1) — arXiv / Oratomic ⭐⭐⭐⭐⭐ · [이슈 #20](https://github.com/litkhai/notes-on-quantum/issues/20)  
  Oratomic이 재배치 가능한 중성원자 시스템에서 약 1만 개 물리 큐비트로 P-256 등 암호 관련 쇼어 알고리즘 실행이 가능하다는 자원 추정을 발표했다.
- **2026-02-23** [Bitcoin Took Its First Step Against Quantum Computers (BIP-360)](https://www.forbes.com/sites/digital-assets/2026/02/23/bitcoin-took-its-first-step-against-quantum-computers/) — Forbes ⭐⭐⭐  
  공개키 장기 노출을 막는 P2MR(Pay-to-Merkle-Root) 출력 형식 BIP-360이 2026년 2월 BIP 저장소에 병합됐다.
- **2026-02-13** [New Architecture Could Cut Quantum Hardware Needed to Break RSA-2048 by Tenfold (Pinnacle)](https://thequantuminsider.com/2026/02/13/new-architecture-could-cut-quantum-hardware-needed-to-break-rsa-2048-by-tenfold-study-finds/) — The Quantum Insider ⭐⭐⭐⭐  
  Iceberg Quantum이 qLDPC 코드 기반 'Pinnacle' 아키텍처로 RSA-2048 해독에 필요한 물리 큐비트를 10만 개 미만으로 줄일 수 있다고 추정했다(오류율 10⁻³ 가정, 최소 구성 약 한 달 소요).
- **2026-01** [KpqC SMAUG-T & HAETAE official site (KpqC final algorithms)](https://kpqc.cryptolab.co.kr/) — CryptoLab / KpqC ⭐⭐⭐⭐  
  한국형 양자내성암호(KpqC)는 NTRU+·SMAUG-T(KEM)와 AIMer·HAETAE(서명) 4종이 최종 선정됐고, 2026년 1월 공식 사양과 참조구현이 공개됐다.
- **2026** [FIPS 206 (FN-DSA) Status Update](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/1HXzjlMUU6Y) — NIST PQC Forum ⭐⭐⭐  
  FALCON 기반 FN-DSA(FIPS 206)는 2026년 10월 현재 아직 최종화되지 않았고 초안이 행정 승인 단계에 있다.
- **2026** [Chrome Quantum-resistant Root Program - FAQ (Merkle Tree Certificates)](https://googlechrome.github.io/chromerootprogram/cqrp/faq/) — Google Chrome ⭐⭐⭐⭐  
  크롬은 공개 웹 PQ 인증에 대형 X.509 체인 대신 머클트리 인증서(MTC)를 쓰는 방안을 추진하며, MTC 프로덕션은 2027년 1분기, 양자내성 루트스토어는 2027년 3분기를 목표로 한다.
- **2025-11** [Post-Quantum Cryptography APIs Now Generally Available on Microsoft Platforms](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-apis-now-generally-available-on-microsoft-platforms/4469093) — Microsoft Tech Community ⭐⭐⭐  
  ML-KEM과 ML-DSA가 2025년 11월 업데이트로 Windows 11·Windows Server 2025의 CNG 및 인증서 API에서 정식 제공됐다.
- **2025-10-02** [Signal Protocol and Post-Quantum Ratchets (SPQR)](https://signal.org/blog/spqr/) — Signal ⭐⭐⭐  
  시그널이 기존 더블 래칫과 병행하는 ML-KEM 기반 희소 포스트퀀텀 래칫(SPQR)을 도입해 '트리플 래칫'을 구성했다.
- **2025-06** [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography (EU)](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) — European Commission ⭐⭐⭐⭐  
  EU 로드맵은 2026년 말까지 회원국별 PQC 계획 수립·전환 착수, 2030년 말까지 핵심 인프라 등 고위험 사용처 전환, 2035년까지 가능한 범위 전체 전환을 제시한다(참고 기준 문서, 구속력 없음).
- **2025-06** [Get ahead with quantum-secure cryptography (WWDC25)](https://developer.apple.com/videos/play/wwdc2025/314/) — Apple Developer ⭐⭐⭐  
  애플이 iOS 26부터 URLSession·Network.framework에서 X25519MLKEM768 하이브리드 TLS를 기본 활성화하고 CryptoKit에 ML-KEM·ML-DSA·X-Wing HPKE API를 추가한다고 발표했다(참고 항목).
- **2025-05** [How to factor 2048 bit RSA integers with less than a million noisy qubits (arXiv:2505.15917)](https://arxiv.org/abs/2505.15917) — arXiv / Google ⭐⭐⭐⭐  
  구글 크레이그 기드니가 0.1% 게이트 오류 등을 가정할 때 약 90만 개 물리 큐비트로 RSA-2048을 1주 이내에 인수분해할 수 있다고 추정했다(기존 2천만 개 추정 대비 대폭 감소).
- **2025-03** [NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) — NIST ⭐⭐⭐  
  NIST가 ML-KEM의 백업 KEM으로 코드 기반 HQC를 선정했다.
- **2024-11** [NIST IR 8547 (Initial Public Draft): Transition to Post-Quantum Cryptography Standards](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8547.ipd.pdf) — NIST ⭐⭐⭐⭐  
  NIST IR 8547 초안은 RSA·ECC 등 양자취약 공개키 알고리즘을 2030년 이후 폐기 권고(deprecated), 2035년 이후 사용 금지(disallowed)하는 일정을 제안한다.

<a id="software"></a>
## 4. 양자 소프트웨어·알고리즘·클라우드

### 핵심 시사점
- **양자우위 주장은 '검증 인프라' 경쟁으로**: Quantum Advantage Tracker 출범(2025-11) 이후 IBM 3편 논문은 증거 수준이 상이하다는 평가([PostQuantum](https://postquantum.com/industry-news/ibm-three-quantum-advantage-papers/)); 구글 Quantum Echoes는 BP 텐서네트워크로도 재현 불가 분석.
- **SDK가 내결함성(FT) 컴파일 시대로**: Qiskit 2.5의 PBC·Clifford+T 파이프라인([IBM](https://www.ibm.com/quantum/blog/qiskit-2-5-release-summary)), Quantinuum Guppy FT, Microsoft QDK 멀티프레임워크 지원.
- **GPU-QPU 결합이 표준 아키텍처화**: NVIDIA NVQLink(2025-10)→cudaq-realtime 공개(2026-03)([NVIDIA](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/)); 실시간 디코딩이 핵심 워크로드.
- **클라우드 접근 확대**: Braket에 Rigetti 108큐비트, QuEra 내결함성 Libra 2028 Braket 제공 예정([AWS](https://aws.amazon.com/blogs/quantum-computing/aws-deepens-strategic-collaboration-with-quera-to-bring-fault-tolerant-quantum-computing-to-amazon-braket/)), 구글 Willow 조기 접근.
- **AI가 양자 알고리즘 설계에 진입**: Anthropic Claude가 ECC 점덧셈 회로 게이트 약 17배 절감([Anthropic](https://www.anthropic.com/research/designing-efficient-quantum-circuits)); DQI 계열의 증명 가능한 우위 이론 결과 잇따름.
- **(10월 2주 업데이트) QEC 소프트웨어 스택이 빠르게 두꺼워짐**: 구글 모듈형 쌍곡 코드(오버헤드 10배 이상↓, [arXiv](https://arxiv.org/abs/2610.03682)), IBM 에이전트 기반 디코더 하드웨어 설계(52배), PennyLane Backline 디코더 플러그인, CUDA-Q Logical, Qiskit 2.6(Rust 패스매니저·C API). AI 에이전트(Claude 회로 설계, Haiqu AgenticOS, FirstQFM)가 양자 SW 개발 도구로 자리잡는 중.
- **(10월 3주 업데이트) 클라우드 규제 대응·고전 시뮬레이션 반격**: Amazon Braket이 FedRAMP Class C 범위에 포함돼 미 정부 활용 문턱이 낮아졌고([AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/braket-fedramp-class-c/)), 에든버러대는 슈퍼컴 대비 약 5% 자원으로 가우시안 보손 샘플링을 에뮬레이션([Edinburgh](https://www.ed.ac.uk/news/software-advance-could-aid-quantum-progress)).
- **(10월 4주 업데이트) FTQC 소프트웨어 스택의 검증·접근성 강화**: 구글은 검증 가능한 양자회로 컴파일 Kaggle 대회(상금 15만 달러, kickmix/Qualtran)를 열었고([Google](https://opensource.googleblog.com/2026/10/announcing-verifiable-quantum-circuit-compilation-competition-on-kaggle.html)), NVIDIA·율리히는 GPU 8,192개로 104큐비트 매직 스테이트 컬티베이션을 시뮬레이션했다([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-runs-record-simulation-of-fault-tolerant-quantum-computing-at-julich-supercomputing-centre)). 오라클 OCI에서 Helios 베타 접근이 열렸고, 라이덴·Riverlane은 상관 디코딩이 저오류 영역에서 유효 거리 1을 잃는 문제와 해법을 제시([arXiv](https://arxiv.org/abs/2610.26785)).
- **(11월 1주 업데이트) 초대형 회로 컴파일 도구와 클라우드 양자우위 주장**: 구글은 kickmix·Qualtran 기반 AI 회로 컴파일 논문으로 Kaggle 대회 기준선을 공개했고([arXiv](https://arxiv.org/abs/2610.23832)), 알토대 Pandora는 수십억 게이트 회로 컴파일을 보였다([npj QI](https://www.nature.com/articles/s41534-026-01402-z)). BlueQubit은 IBM 퍼블릭 클라우드 Nighthawk에서 RCS 양자우위를 주장했다(61큐비트, 19초 vs Frontier 약 110년)([BlueQubit](https://www.bluequbit.io/blog/quantum-advantage-ibm-nighthawk)). qBraid OS처럼 QPU 운영사용 과금·스케줄링 계층도 등장했다([qBraid](https://qbraid.com/press/qbraid-os-press-release)).
- **알고리즘 이론의 진전**: 그래프 충돌 문제의 Ω(n^{2/3}) 질의 하한 추측을 반박하는 Õ(n^{11/17}) 양자 알고리즘 프리프린트([arXiv](https://arxiv.org/abs/2611.05356)).
- **(11월 2주 업데이트) 하이브리드 워크플로의 '고전 쪽 병목' 공략**: 구글 퀀텀 AI 등은 Willow 측정 데이터를 ML 모델로 압축해 양자-고전 QMC를 수 자릿수 가속, 40큐비트 화학적 정확도를 보였다(실용적 우위 주장은 아님)([arXiv](https://arxiv.org/abs/2611.08151)). Q-CTRL Dynamics Simulator 등 파트너 함수가 IBM Quantum Functions 카탈로그에 잇따라 올라오고, IBM Quantum Platform은 HPC·양자 통합 관리 환경을 추가했다.
- **(11월 3주 업데이트) SC26의 화두는 GPU 디코딩**: NVIDIA가 CUDA-Q QEC 0.9.0과 TCBP-JOBS 디코더(최대 13,000배 가속)를 내놓았고([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-announces-collaboration-with-ibm-and-fermi-national-accelerator-laboratory-to-launch-quantum-classical-codesign-platform-plus-error-correction-breakthrough-to-advance-practical-quantum-computing)), IBM·AMD는 Triton 기반 디코더 평가 프레임워크 Pelagos를 오픈소스로 공개해 QEC의 고전 연산 인프라 경쟁이 본격화됐다. 응용 쪽에선 BMO가 IBM Nighthawk r2로 ML 특성 선택의 '양자 유틸리티'를 주장했다(초기 단계).
- **(11월 4주 업데이트) AI 에이전트+형식 검증이 알고리즘 비용을 끌어내린다**: 딥마인드가 Gemini 4 에이전트 팀과 Lean 증명으로 arcsin 290배·핵융합 11.8배·P450 2.5배 등 자원 절감을 기계 검증하고 라이브러리를 공개했다([DeepMind](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)). 반면 QPU 시간당 7,000달러 가정에선 7개 화학 계 중 6개에서 고전 계산이 더 싸다는 비용 분석도 나와([arXiv](https://arxiv.org/abs/2611.34889)), '양자 우위'를 자원 수가 아니라 달러 기준으로 따지는 흐름이 강해졌다.
- **(12월 1주 업데이트) FTQC용 소프트웨어 스택 가시화**: Q-CTRL이 Fire Opal FTQC와 오픈소스 Clifford+T 합성기를 내놨고([Q-CTRL](https://q-ctrl.com/blog/q-ctrl-expands-fire-opal-into-fault-tolerant-quantum-computing)), IBM은 구조화 정수 인수분해의 큐비트·토폴리 수를 절반으로 줄였다([arXiv](https://arxiv.org/abs/2612.06046)). 국내 큐노바는 80큐비트 4Fe-4S 계산에서 화학적 정확도를 보고([ZDNet Korea](https://zdnet.co.kr/view/?no=20261202101226)).
- **(12월 2주 업데이트) AI 에이전트가 양자 스택 운영으로 확장**: Quantum Machines의 자율 보정 에이전트 Quanta([Quantum Machines](https://www.quantum-machines.co/press-release/quanta-agentic-ai-quantum-control/)), Horizon Quantum의 고전 코드→양자 알고리즘 합성 Carbon([Horizon Quantum](https://www.horizonquantum.com/resources/newsroom/horizon-quantum-previews-quantum-algorithm-synthesis-technologycarbonand-showcases-progress-across-all-levels-of-the-quantum-software-stack)) 등 '양자 전문지식 없이 쓰는' 도구가 늘고 있다.
- **(12월 3주 업데이트) 주요 오픈소스 양자 SDK의 FTQC·2.0 세대 전환 본격화**: Xanadu가 내결함성·유틸리티 규모 워크로드를 겨냥한 'PennyLane 2.0' 오픈 베타를 출시했고([PennyLane](https://www.pennylane.ai/blog/2026/12/your-december-pennylane-roundup)), 구글 Cirq v1.8.0도 FTQC용 Cirq 2.0 실험 기능과 효율적 회로 표현을 도입했다([GitHub](https://github.com/quantumlib/Cirq/releases/tag/v1.8.0)). 이론·응용 측면에서는 상수 깊이 양자회로(QNC⁰)의 AC⁰[p] 대비 무조건적 양자우위가 증명됐고([arXiv](https://arxiv.org/abs/2612.15452)), Moth가 Helios·Nighthawk r2에서 81큐비트 양자 보조 바둑 평가 실험을 공개했다([TQI](https://thequantuminsider.com/2026/12/17/ten-years-after-alphago-moth-turns-go-into-a-test-for-quantum-computers/)).
- **(12월 4주 업데이트) 양자우위 주장과 고전 반격의 공방, 그리고 HPC 내장형 워크플로**: Aaronson 등은 구글·IBM/Algorithmiq·BlueQubit의 OTOC 우위 실험을 축소 레지스터 기법으로 실험 오차 수준까지 고전 재현했다([arXiv](https://arxiv.org/abs/2612.25068)). 한편 IQM 54큐비트 시스템이 100만 원자 신약 표적 시뮬레이션의 52큐비트 핵심부를 맡아 고전 HCI와 1kcal/mol 이내로 일치했고([IQM](https://iqm.tech/blog/52-qubits-one-million-atoms/)), ORNL Q-IRIS처럼 양자 작업을 HPC 런타임에서 함께 스케줄링하는 도구가 나오고 있다.

### 항목 (최신순)
- **2026-12-23** [ORNL software brings quantum computing closer to the HPC ecosystem](https://www.ornl.gov/news/ornl-software-brings-quantum-computing-closer-to-the-hpc-ecosystem/) — Oak Ridge National Laboratory ⭐⭐  
  오크리지국립연구소(ORNL)가 이기종 런타임 IRIS를 QIR 실행 엔진(QIR-EE)과 연결한 개념증명 프레임워크 'Q-IRIS'를 공개해, 양자 작업을 CPU·GPU 작업과 함께 하나의 워크플로에서 스케줄링하도록 했다.
- **2026-12-23** [1QBit Announces New Tools and Consulting Services to Assess the Road to Utility-Scale Quantum Computing, and Q-Day](https://www.globenewswire.com/news-release/2026/12/23/3427032/0/en/1qbit-announces-new-tools-and-consulting-services-to-assess-the-road-to-utility-scale-quantum-computing-and-q-day.html) — GlobeNewswire (1QBit) ⭐⭐  
  1QBit이 양자 아키텍처 설계·자원 추정 툴킷 TopQAD v0.6.0 베타를 공개하고, 이를 활용해 하드웨어 로드맵의 실현 가능성과 Q-Day(암호 해독 시점)를 평가하는 컨설팅을 확대했다.
- **2026-12-22** [52 qubits, one million atoms](https://iqm.tech/blog/52-qubits-one-million-atoms/) — IQM Quantum Computers ⭐⭐⭐  
  UCL·TUM·LRZ·NVIDIA·IQM 등 공동연구진이 수용체 ADGRG1의 자가 절단 반응을 100만 원자 이상 모델로 시뮬레이션하면서, 반응 핵심 부분(26전자·26오비탈=52큐비트)을 LRZ의 54큐비트 IQM 시스템 Euro-Q-Exa에서 계산했다(arXiv:2610.23108).
- **2026-12-17** [Ten Years After AlphaGo, Moth Turns Go Into a Test for Quantum Computers](https://thequantuminsider.com/2026/12/17/ten-years-after-alphago-moth-turns-go-into-a-test-for-quantum-computers/) — The Quantum Insider ⭐⭐  
  양자 소프트웨어 스타트업 Moth가 퀀티누엄 Helios와 IBM Nighthawk r2에서 81큐비트·2,464개 2큐비트 연산으로 고전 AI의 바둑판 형세 평가를 보조하는 양자-고전 하이브리드 실험을 실행했다.
- **2026-12-16** [Your December PennyLane Roundup: Meet PennyLane 2.0](https://www.pennylane.ai/blog/2026/12/your-december-pennylane-roundup) — PennyLane Blog (Xanadu) ⭐⭐⭐⭐ · [이슈 #87](https://github.com/litkhai/notes-on-quantum/issues/87)  
  Xanadu가 유틸리티 규모 및 내결함성 양자컴퓨팅(FTQC) 워크로드를 겨냥해 아키텍처를 대폭 개편한 오픈소스 양자 SDK 'PennyLane 2.0' 오픈 베타를 12월 16일 출시했다.
- **2026-12-16** [Cirq v1.8.0 release](https://github.com/quantumlib/Cirq/releases/tag/v1.8.0) — GitHub (quantumlib/Cirq) ⭐⭐⭐  
  구글 Cirq v1.8.0이 출시돼 내결함성 양자컴퓨팅(FTQC)을 위한 Cirq 2.0 프로토타이핑 실험 코드와 더 효율적인 회로 표현 기능을 추가했다.
- **2026-12-15** [Classical simulation of quantum scrambling experiments (arXiv:2612.25068)](https://arxiv.org/abs/2612.25068) — arXiv ⭐⭐⭐  
  구글·IBM/Algorithmiq·BlueQubit이 고전 계산 범위를 넘는다고 보고한 OTOC(시간역순 상관함수) 실험들을 '축소 양자 레지스터(RQR)' 기법으로 고전 시뮬레이션해, 수치 오차가 실험 불확도와 비슷하거나 작다고 보고했다(Scott Aaronson 등 공저).
- **2026-12-09** [Horizon Quantum Previews Quantum Algorithm Synthesis Technology—Carbon](https://www.horizonquantum.com/resources/newsroom/horizon-quantum-previews-quantum-algorithm-synthesis-technologycarbonand-showcases-progress-across-all-levels-of-the-quantum-software-stack) — Horizon Quantum ⭐⭐⭐  
  Horizon Quantum이 C·C++·Python·Rust·Fortran으로 작성한 고전 프로그램에서 양자 알고리즘을 자동 구성하는 알고리즘 합성 계층 'Carbon'을 미리 공개했다.
- **2026-12-09** [Unconditional quantum advantage at the Razborov-Smolensky frontier](https://arxiv.org/abs/2612.15452) — arXiv ⭐⭐⭐  
  Libor Caha와 Xavier Coiteux-Roy가 상수 깊이 양자회로(QNC⁰)의 무조건적 양자우위 분리를 기존 AC⁰에서 무제한 팬인 MOD_p 게이트를 포함한 AC⁰[p] 클래스(Razborov-Smolensky 경계)까지 확장 증명했다.
- **2026-12-08** [Quanta: Agentic AI for Quantum Control](https://www.quantum-machines.co/press-release/quanta-agentic-ai-quantum-control/) — Quantum Machines ⭐⭐⭐  
  Quantum Machines가 제어 스택에 통합된 에이전트형 AI 'Quanta'를 출시했다.
- **2026-12-07** [Pasqal Expands Access to Its Neutral-Atom Quantum Computers Through qBraid's Platform](https://www.pasqal.com/newsroom/pasqal-expands-access-to-its-neutral-atom-quantum-computers-through-qbraids-platform/) — Pasqal ⭐⭐  
  Pasqal이 Orion Beta FC1 QPU와 에뮬레이터를 qBraid 클라우드 플랫폼에 통합해 3만 5,000명 이상의 개발자가 실제 중성원자 하드웨어에서 프로그램을 실행할 수 있게 했다.
- **2026-12-03** [Improved quantum algorithm for factoring integers with Jacobi symbol](https://arxiv.org/abs/2612.06046) — arXiv (IBM Research) ⭐⭐⭐  
  IBM 리서치가 야코비 기호 계산을 이용한 구조화된 무제곱 정수 인수분해 양자 알고리즘을 개선해, 기존 명시적 구현 대비 큐비트와 토폴리 게이트를 약 절반으로 줄였다고 발표했다(프리프린트).
- **2026-12-02** [큐노바, 세계 첫 80큐비트 양자컴 계산 '실용화 정확도' 도달](https://zdnet.co.kr/view/?no=20261202101226) — ZDNet Korea ⭐⭐⭐  
  국내 큐노바컴퓨팅이 자체 알고리즘 HI-VQE로 IBM Quantum System Two와 리켄 후가쿠를 결합해 철-황(4Fe-4S) 클러스터 전자구조를 80큐비트로 계산, DMRG 기준값과 약 0.7kcal/mol 차이로 화학적 정확도를 달성했다고 밝혔다.
- **2026-12-01** [Q-CTRL Expands Fire Opal into Fault-Tolerant Quantum Computing](https://q-ctrl.com/blog/q-ctrl-expands-fire-opal-into-fault-tolerant-quantum-computing) — Q-CTRL ⭐⭐⭐  
  Q-CTRL이 내결함성 양자컴퓨팅용 성능 소프트웨어 'Fire Opal FTQC'를 출시하고, 첫 모듈로 비싼 T 게이트 수를 줄이는 Clifford+T 합성기를 Qiskit·NVIDIA CUDA-Q용 오픈소스로 공개했다.
- **2026-12-01** [Classiq and Diraq Collaborate to Advance Fault-Tolerant Quantum Computing on Silicon](https://www.classiq.io/insights/classiq-and-diraq-collaborate-to-advance-fault-tolerant-quantum-computing-on-silicon) — Classiq ⭐⭐  
  Classiq이 실리콘 스핀 큐비트 기업 Diraq과 협력해 애플리케이션 설계·합성·내결함성 컴파일 흐름을 Diraq 하드웨어 구조에 맞춘다.
- **2026-11-25** [The Price of Quantum Advantage in Computational Chemistry](https://arxiv.org/abs/2611.34889) — arXiv ⭐⭐⭐  
  FeMoco·철-황 클러스터·P450 등 화학 벤치마크에서 고전 계산(SHCI·TrimCI) 비용과 내결함 양자컴퓨터 자원추정 비용을 비교한 프리프린트로, QPU 시간당 7,000달러 가정에서 7개 중 6개 계에서 고전 계산이 더 쌌다.
- **2026-11-23** [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) — Google DeepMind ⭐⭐⭐⭐ · [이슈 #60](https://github.com/litkhai/notes-on-quantum/issues/60)  
  구글 딥마인드·퀀텀 AI가 Gemini 4 에이전트 팀(공유 위키·4시간마다 가상 학회)으로 양자 알고리즘을 개선하고 Lean 정리증명기로 정확성과 비용을 형식 검증했다.
- **2026-11-19** [BMO Demonstrates Quantum Utility in Machine Learning Application Using IBM Quantum Computers](https://newsroom.bmo.com/2026-11-19-BMO-Demonstrates-Quantum-Utility-in-Machine-Learning-Application-Using-IBM-Quantum-Computers) — BMO Newsroom ⭐⭐⭐  
  캐나다 BMO가 트라키아 데모크리토스대와 함께 IBM Nighthawk r2 등에서 머신러닝 특성 선택에 '양자 유틸리티'를 시연했다고 발표했다.
- **2026-11-16** [NVIDIA Announces Collaboration With IBM and Fermi National Accelerator Laboratory to Launch Quantum-Classical Codesign Platform, Plus Error-Correction Breakthrough to Advance Practical Quantum Computing](https://nvidianews.nvidia.com/news/nvidia-announces-collaboration-with-ibm-and-fermi-national-accelerator-laboratory-to-launch-quantum-classical-codesign-platform-plus-error-correction-breakthrough-to-advance-practical-quantum-computing) — NVIDIA Newsroom ⭐⭐⭐  
  NVIDIA가 SC26에서 CUDA-Q QEC 0.9.0을 내놓고 새 디코딩 알고리즘 TCBP-JOBS(궤적 보정 BP + 지터 OSD 빔 탐색)를 공개했다.
- **2026-11-11** [Q-CTRL Deploys Fire Opal Dynamics Simulator on IBM Quantum Functions, Achieving 12× Speedup on Nighthawk](https://quantumcomputingreport.com/q-ctrl-deploys-fire-opal-dynamics-simulator-on-ibm-quantum-functions-achieving-12x-speedup-on-nighthawk/) — Quantum Computing Report ⭐⭐⭐  
  Q-CTRL이 페르미온 다체 동역학 시뮬레이션용 Dynamics Simulator를 IBM Quantum Functions 카탈로그에 출시해 API 호출 한 번으로 실행할 수 있게 했다.
- **2026-11-09** [A short proof of the Aaronson-Ambainis Conjecture via the completion framework](https://arxiv.org/abs/2611.12795) — arXiv (Stony Brook) ⭐⭐⭐  
  스토니브룩대 Podder 연구팀이 17년 묵은 아론슨–앰배니스 추측을 5쪽 분량으로 증명했다고 발표했다.
- **2026-11-05** [Machine learning quantum data to accelerate quantum Monte Carlo (arXiv:2611.08151)](https://arxiv.org/abs/2611.08151) — arXiv (Google Quantum AI·Sandia 등) ⭐⭐⭐  
  구글 퀀텀 AI·샌디아 연구진이 양자 측정 데이터를 머신러닝 모델로 압축해 양자-고전 하이브리드 양자 몬테카를로(QMC)의 고전 처리 병목을 수 자릿수 줄였다.
- **2026-11** [Breaking the quantum barriers for Graph Collision](https://arxiv.org/abs/2611.05356) — arXiv (arXiv:2611.05356) ⭐⭐⭐  
  그래프 충돌(graph collision) 문제에서 추측되던 Ω(n^{2/3}) 질의 하한을 반박하는 양자 알고리즘(Õ(n^{11/17}) 질의)을 제시한 논문이다.
- **2026-11** [IBM, AMD advance quantum error correction decoding at scale (Pelagos open-source release)](https://www.ibm.com/quantum/blog/pelagos) — IBM Quantum Blog ⭐⭐⭐  
  IBM과 AMD가 SC26에 맞춰 GPU 가속 QEC 디코더 평가 프레임워크 Pelagos를 오픈소스로 공개했다.
- **2026-10-30** [Ultra-large-scale compilation and manipulation of quantum circuits with Pandora (npj Quantum Information)](https://www.nature.com/articles/s41534-026-01402-z) — npj Quantum Information / Aalto University ⭐⭐  
  알토대 Moflic·Paler가 수십억 게이트 규모 양자회로를 컴파일·조작하는 도구 Pandora를 npj Quantum Information에 발표했다.
- **2026-10-22** [Quantinuum and Oracle advance hybrid quantum-AI computing with early access to Helios](https://www.quantinuum.com/blog/quantinuum-and-oracle-advance-hybrid-quantum-ai-computing-with-early-access-to-helios) — Quantinuum ⭐⭐⭐  
  퀀티누엄과 오라클이 'OCI Quantum AI Compute 베타 프로그램'을 열어, 승인된 참가자가 OCI GPU·HPC와 함께 Helios를 클라우드로 쓸 수 있게 했다.
- **2026-10-21** [Announcing the Verifiable Quantum Circuit Compilation Competition on Kaggle](https://opensource.googleblog.com/2026/10/announcing-verifiable-quantum-circuit-compilation-competition-on-kaggle.html) — Google Open Source Blog ⭐⭐⭐  
  구글 퀀텀 AI가 상금 15만 달러 규모의 '검증 가능한 양자회로 컴파일' Kaggle 대회를 2027-01-20까지 연다.
- **2026-10-21** [Leveraging verifiable structure in quantum circuits to find more efficient compilations with agentic AI (arXiv:2610.23832)](https://arxiv.org/abs/2610.23832) — arXiv / Google Quantum AI ⭐⭐⭐  
  구글 퀀텀 AI가 고전적으로 검증 가능한 kickmix 회로 구조를 이용해 에이전트형 AI가 더 효율적인 양자회로 컴파일을 찾도록 하는 방법론 논문을 공개했다.
- **2026-10-21** [qBraid launches qBraid OS for QPU operators](https://qbraid.com/press/qbraid-os-press-release) — qBraid ⭐⭐  
  qBraid가 QPU 운영사를 위한 운영 소프트웨어 qBraid OS를 출시했다.
- **2026-10-19** [NVIDIA runs record simulation of fault-tolerant quantum computing at Jülich Supercomputing Centre](https://nvidianews.nvidia.com/news/nvidia-runs-record-simulation-of-fault-tolerant-quantum-computing-at-julich-supercomputing-centre) — NVIDIA Newsroom ⭐⭐⭐  
  NVIDIA와 율리히 슈퍼컴퓨팅센터가 JUPITER의 GH200 GPU 8,192개로 104큐비트 매직 스테이트 컬티베이션(거리-3 컬러 코드를 거리-7 하이브리드 코드로 성장) 시뮬레이션을 수행했다.
- **2026-10-19** [Correlated decoding loses the surface code’s effective distance below threshold (arXiv:2610.26785)](https://arxiv.org/abs/2610.26785) — arXiv / Leiden University, Riverlane ⭐⭐⭐  
  라이덴대·Riverlane 연구진이 상관 디코딩이 임계값 훨씬 아래에서 유효 코드 거리를 1만큼 잃는다(오류 스케일이 p^((d+1)/2) 대신 p^((d−1)/2))는 것을 보이고, 오류율 의존 정규화로 이를 바로잡는 방법을 제시했다.
- **2026-10-16** [Designing more efficient quantum circuits with Claude](https://www.anthropic.com/research/designing-efficient-quantum-circuits) — Anthropic ⭐⭐⭐⭐  
  Anthropic이 Claude로 화학·최적화·정수론 등 8개 과제의 양자회로를 설계해 기존보다 효율적인 회로를 얻었다고 발표했다.
- **2026-10-16** [Qiskit 2.6.0 release](https://github.com/Qiskit/qiskit/releases) — Qiskit (GitHub) ⭐⭐⭐  
  Qiskit SDK 2.6.0이 공개됐다.
- **2026-10-16** [Amazon Braket now in scope for FedRAMP Class C](https://aws.amazon.com/about-aws/whats-new/2026/10/braket-fedramp-class-c/) — AWS ⭐⭐  
  Amazon Braket이 미국 리전에서 FedRAMP Class C 범위에 포함돼 미 정부 기관과 협력사가 인증된 경계 안에서 양자컴퓨팅을 활용할 수 있게 됐다.
- **2026-10-15** [FirstQFM Model Cuts Single-Qubit Gate Times 33% on QuantWare Processor](https://thequantuminsider.com/2026/10/15/firstqfm-model-cuts-single-qubit-gate-times-33-percent-quantware/) — The Quantum Insider ⭐⭐  
  FirstQFM의 양자 파운데이션 모델이 기존 보정 데이터만으로 펄스 수준 게이트를 생성해 QuantWare Contralto-D21(21큐비트)에서 단일 큐비트 게이트 시간을 충실도 손실 없이 33% 단축했다.
- **2026-10-14** [EigenOrbit Releases Open-Source eigenkit Quantum Computing Library](https://thequantuminsider.com/2026/10/14/eigenorbit-releases-open-source-eigenkit-quantum-computing-library/) — The Quantum Insider ⭐⭐  
  EigenOrbit이 알고리즘을 한 번 작성하면 Qiskit·PennyLane·CUDA-Q·Braket 시뮬레이터와 IBM·IQM 하드웨어에서 그대로 실행하는 오픈소스(Apache 2.0) 파이썬 라이브러리 eigenkit 1.0을 공개했다.
- **2026-10-14** [Software advance could aid quantum progress (fast Gaussian boson sampling emulator)](https://www.ed.ac.uk/news/software-advance-could-aid-quantum-progress) — University of Edinburgh ⭐⭐⭐  
  에든버러대·EPCC 연구진이 기존 슈퍼컴퓨터 대비 약 5%의 계산 자원으로 가우시안 보손 샘플링을 일반 컴퓨터에서 시뮬레이션하는 알고리즘을 Science Advances에 발표했다.
- **2026-10-14** [Quantum advantage via public cloud on IBM Nighthawk (random circuit sampling)](https://www.bluequbit.io/blog/quantum-advantage-ibm-nighthawk) — BlueQubit ⭐⭐⭐  
  BlueQubit이 IBM 퍼블릭 클라우드의 Nighthawk r2(ibm_phoenix)에서 61큐비트·36사이클·CZ 918개 무작위 회로 샘플링으로 10^6개 샘플을 19초에 얻었고, Frontier 슈퍼컴퓨터로는 약 110년이 걸린다고 추정해 클라우드 사용자가 직접 수행한 양자우위를 주장했다(데이터 공개, arXiv:2609.28657).
- **2026-10-13** [Scaling AI-driven chip design with open agent factories](https://research.ibm.com/blog/open-agent-factories-and-distributed-inference-for-chip-design) — IBM Research ⭐⭐⭐  
  IBM 리서치가 오픈 프런티어 모델과 llm-d 분산 추론을 쓰는 AI 에이전트 팩토리로 bivariate bicycle 코드용 Relay-BP 오류정정 디코더 하드웨어를 최적화해, 약 26달러의 추론 비용으로 HLS 추정 기준 52배 속도 향상을 얻었다(독점 모델 구성은 299달러·204배).
- **2026-10-13** [Bring your own decoder: hierarchical QEC decoding with Backline, NVIDIA Ising, and PyMatching](https://pennylane.ai/blog/2026/10/bring-your-own-decoder-backline) — PennyLane Blog (Xanadu) ⭐⭐⭐  
  Xanadu가 AMD와 공동 설계한 실시간 실행 플랫폼 Backline에 ONNX 모델·C++ 라이브러리·파이썬 패키지 디코더를 끼워 쓰는 기능을 추가했다.
- **2026-10-08** [Simulating NMR on a Quantum Computer: A Step Toward Practical Quantum Chemistry](https://www.quantinuum.com/blog/simulating-nmr-on-a-quantum-computer-a-step-toward-practical-quantum-chemistry) — Quantinuum ⭐⭐⭐  
  퀀티누엄과 HQS가 System Model H2에서 21스핀(42큐비트) NMR 실험을 종단간 시뮬레이션해, 기존 하드웨어 시연이 재현하지 못한 이중 피크 구조를 재현했다(2큐비트 게이트 1,400개 이상, 70 트로터 스텝).
- **2026-10-07** [Haiqu Releases AgenticOS to Plan and Check Quantum Research](https://thequantuminsider.com/2026/10/07/haiqu-releases-agenticos-to-plan-and-check-quantum-research/) — The Quantum Insider ⭐⭐  
  Haiqu가 문헌 조사·유도·실현 가능성 검토·검증을 여러 AI 에이전트로 나누고 사람이 승인하는 AgenticOS를 출시했다.
- **2026-10-02** [Low-Overhead Quantum Error Correction with Boundary-Connected Planar Modules (arXiv:2610.03682)](https://arxiv.org/abs/2610.03682) — arXiv / Google Quantum AI & DeepMind ⭐⭐⭐⭐ · [이슈 #26](https://github.com/litkhai/notes-on-quantum/issues/26)  
  구글 퀀텀 AI·딥마인드가 평면 모듈을 희소한 경계 연결로 이어 '모듈형 쌍곡 표면·컬러 코드'를 구성하고, 신경망·매칭 디코더로 회로 수준 시뮬레이션한 결과 표면 코드 대비 물리 큐비트 오버헤드를 10배 이상 줄였다.
- **2026-10-01** [D-Wave Launches Gate-Model Simulator Beta Program, Advancing Error-Aware Programming Capabilities](https://www.dwavequantum.com/company/newsroom/press-release/d-wave-launches-gate-model-simulator-beta-program-advancing-error-aware-programming-capabilities/) — D-Wave ⭐⭐⭐  
  D-Wave가 듀얼레일 초전도 게이트 모델 기술 기반 시뮬레이터 베타를 Leap·Ocean SDK로 일부 고객(BBVA, FirstQFM, FAU, 율리히)에게 공개했다.
- **2026-10** [Exponential quantum advantages for decoded quantum interferometry in the streaming setting (arXiv:2610.01902)](https://arxiv.org/html/2610.01902) — arXiv ⭐⭐⭐  
  디코디드 양자간섭(DQI) 알고리즘을 스트리밍 환경으로 확장해, 폴리로그 공간만 쓰는 1회 통과 양자 알고리즘이 다항 공간이 필요한 고전 알고리즘을 능가함을 증명했다(제약 만족 93% 대 76%).
- **2026-10** [A provable quantum advantage for approximate optimization via decoded quantum interferometry (arXiv:2610.02145)](https://arxiv.org/abs/2610.02145) — arXiv ⭐⭐⭐  
  오라클 설정에서 folded OPI 문제에 대해 DQI와 모든 다항시간 고전 알고리즘 사이의 엄밀한 근사 격차를 증명했다.
- **2026-09-22** [IonQ Demonstrates Industry's First End-to-End Real-Time Quantum Error Decoder](https://www.ionq.com/news/ionq-demonstrates-industrys-first-end-to-end-real-time-quantum-error-decoder) — IonQ ⭐⭐⭐  
  IonQ가 단일 CPU(맥북 M4 Max)로 동작하는 종단간 실시간 QEC 디코더를 발표했다.
- **2026-09-12** [CUDA-Q 0.16.0 release (CUDA-Q Logical 0.1.1)](https://nvidia.github.io/cuda-quantum/latest/releases.html) — NVIDIA CUDA-Q docs ⭐⭐⭐  
  NVIDIA CUDA-Q 0.16.0이 오류내성 프로그램 작성·QEC 코드/가젯 선택·자원 추정을 위한 CUDA-Q Logical 0.1.1(프리뷰)을 통합했다.
- **2026-08-03** [Guppy v1 stable release / Nexus Developer Platform 26.1](https://docs.quantinuum.com/guppy/release_notes.html) — Quantinuum Docs ⭐⭐⭐  
  퀀티누엄의 양자 프로그래밍 언어 Guppy가 8월 3일 v1 안정판이 됐고, Nexus 26.1 프리릴리스에는 QEC 코드 아키텍처를 정의·컴파일하는 Guppy FT와 재사용 알고리즘 라이브러리가 추가됐다.
- **2026-08-01** [IBM's Three Quantum Advantage Claims, Fact-Checked](https://postquantum.com/industry-news/ibm-three-quantum-advantage-papers/) — PostQuantum.com ⭐⭐⭐⭐ · [이슈 #15](https://github.com/litkhai/notes-on-quantum/issues/15)  
  IBM이 7월 30일 시카고대·Qedma·Algorithmiq와 낸 3편의 양자우위 논문은 증거 수준이 서로 다르다는 분석이다.
- **2026-07-02** [Release News: Qiskit v2.5 is here!](https://www.ibm.com/quantum/blog/qiskit-2-5-release-summary) — IBM Quantum Blog ⭐⭐⭐⭐  
  Qiskit 2.5가 출시되어 C API의 동적회로 제어흐름 검사, 다중 IR 컴파일러(MultiStagePassManager), PBC·Clifford+T용 내결함성 컴파일 파이프라인, 트랜스파일 속도 향상을 제공한다.
- **2026-06-30** [Cirq v1.7.0 release](https://github.com/quantumlib/Cirq/releases/tag/v1.7.0) — GitHub (quantumlib) ⭐⭐  
  구글 Cirq 1.7.0이 Python 3.14 지원, CY/CCY 게이트, QASM 3 도구, 구글 하드웨어 시뮬레이터 개선을 담아 출시됐다.
- **2026-06-15** [AWS Deepens Strategic Collaboration with QuEra to Bring Fault-Tolerant Quantum Computing to Amazon Braket](https://aws.amazon.com/blogs/quantum-computing/aws-deepens-strategic-collaboration-with-quera-to-bring-fault-tolerant-quantum-computing-to-amazon-braket/) — AWS Quantum Technologies Blog ⭐⭐⭐⭐  
  AWS와 QuEra가 다년 협력을 확대해 QuEra의 첫 내결함성 컴퓨터 Libra를 2028년 Amazon Braket에서 제공하기로 했다.
- **2026-06** [Majorana 2, made more reliable with Microsoft Discovery agentic AI](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/) — Microsoft ⭐⭐⭐  
  마이크로소프트는 Azure 기반 에이전틱 AI 연구 플랫폼 Microsoft Discovery를 활용해 Majorana 2 큐비트 신뢰성을 높였다고 밝혔다.
- **2026-05-22** [Stim v1.16.0 - Flowing Circuits](https://github.com/quantumlib/Stim/releases/tag/v1.16.0) — GitHub (quantumlib) ⭐⭐  
  QEC 시뮬레이터 Stim 1.16.0이 stimflow, CliffordString, Python 3.13/3.14 휠, Sinter 디코더 지원을 추가해 출시됐다.
- **2026-04-07** [Amazon Braket launches Rigetti Cepheus-1-108Q superconducting device](https://aws.amazon.com/blogs/quantum-computing/amazon-braket-launches-rigetti-cepheus-1-108q-superconducting-device/) — AWS Quantum Technologies Blog ⭐⭐⭐  
  Amazon Braket에 Rigetti 108큐비트 Cepheus-1-108Q가 추가돼 Braket 최초의 100큐비트 초과 게이트 방식 장치가 됐다(미 서부 리전).
- **2026-04** [Tensor Networks with Belief Propagation Cannot Feasibly Simulate Google's Quantum Echoes Experiment (arXiv:2604.15427)](https://arxiv.org/abs/2604.15427) — arXiv ⭐⭐⭐ · [이슈 #16](https://github.com/litkhai/notes-on-quantum/issues/16)  
  텐서네트워크+신뢰전파(BP) 고전 시뮬레이션 기법으로도 구글 Quantum Echoes 실험을 현실적으로 재현할 수 없다는 분석이다.
- **2026-03-28** [Google Opens Early Access to 'Willow' Quantum Processor, Invites Experimental Proposals](https://thequantuminsider.com/2026/03/28/google-opens-early-access-to-willow-quantum-processor-invites-experimental-proposals/) — The Quantum Insider ⭐⭐⭐  
  구글이 비공개 Willow 프로세서를 선정된 연구자에게 개방하는 조기 접근 프로그램을 시작했다(제안 마감 5월 15일, 7월 1일 선정 발표).
- **2026-03-16** [Introducing cudaq-realtime for programming the Logical QPU](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/) — NVIDIA CUDA-Q Blog ⭐⭐⭐⭐  
  NVIDIA가 GTC 2026에서 CUDA-Q 0.14의 cudaq-realtime API로 NVQLink를 공개 제공했다.
- **2026-01-22** [Powerful new developer tools increase the versatility of the Microsoft Quantum platform](https://azure.microsoft.com/en-us/blog/quantum/2026/01/22/powerful-new-developer-tools-increase-the-versatility-of-the-microsoft-quantum-platform/) — Microsoft Azure Quantum Blog ⭐⭐⭐  
  마이크로소프트가 오픈소스 Quantum Development Kit(QDK)를 확장해 Q#과 함께 Qiskit·Cirq·OpenQASM을 지원하고 VS Code·GitHub Copilot 연동과 오류정정 도구를 추가했다.
- **2025-12** [Tianyan: Cloud services with quantum advantage (arXiv:2512.10504)](https://arxiv.org/abs/2512.10504) — arXiv ⭐⭐⭐  
  중국 Zuchongzhi 3.0과 같은 구조의 105큐비트 칩을 상용 클라우드 'Tianyan-287'로 배포했다는 논문이다.
- **2025-11-12** [Quantum Advantage Tracker: the race to advantage](https://www.ibm.com/quantum/blog/quantum-advantage-tracker) — IBM Quantum Blog ⭐⭐⭐⭐  
  IBM·Algorithmiq·Flatiron 연구진·BlueQubit이 양자우위 주장을 최고 고전 기법과 비교·검증하는 공개 커뮤니티 트래커를 출범했다.
- **2025-10-28** [NVIDIA Introduces NVQLink — Connecting Quantum and GPU Computing](https://nvidianews.nvidia.com/news/nvidia-nvqlink-quantum-gpu-computing) — NVIDIA Newsroom ⭐⭐⭐⭐  
  NVIDIA가 GTC 워싱턴에서 QPU·제어시스템을 GPU 슈퍼컴퓨팅과 저지연으로 묶는 개방형 인터커넥트 NVQLink를 발표했다.
- **2025-09-24** [HSBC says quantum computing trial helps bond trading](https://www.reuters.com/business/finance/hsbc-says-quantum-computing-trial-helps-bond-trading-2025-09-24/) — Reuters ⭐⭐⭐  
  HSBC가 IBM Heron을 활용한 채권거래 체결 예측 실험에서 최대 34% 개선을 보고했다.
