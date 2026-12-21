# how-ai-works

AI가 실제로 어떻게 동작하는지 — 브라우저에서 직접 실험하며 배우는 인터랙티브 교육 자료 모음입니다.

각 주제는 별도의 레포로 관리되며, 모두 GitHub Pages로 배포되어 있어 설치 없이 바로 실험해 볼 수 있습니다.

> [K-DEVCON AI 스터디](https://k-devcon.com/channel/6/post/563)를 준비하며 만들고 있는 자료들입니다. 계속 추가될 예정입니다.

## 📖 용어 사전

- **[dictionary.md](dictionary.md)**
  - 자료를 읽다 막히는 용어 정리 — 텐서 · 단방향/양방향 RNN(+ DS2의 행 합성곱) · GRU(+ LSTM과 비교해 잃는 것) · Post-LN/Pre-LN(+ 워밍업이 왜 필요했는가)

## 기초

- **[How Mean and Variance Works](https://github.com/dev-jonghoonpark/how-mean-and-variance-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-mean-and-variance-works/)
  - 평균과 분산에서 정규화 층까지 — 편차를 왜 제곱하는지, 정규화 층이 z-score를 쓰는 이유, BN·LN·IN·GN·LRN이 **같은 수식에 축만 다르다**는 것을 칸 클릭 축 선택기로 확인하고, LRN이 BatchNorm에 밀려 사라진 경위까지
- **[How Normal Distribution Works](https://github.com/dev-jonghoonpark/how-normal-distribution-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-normal-distribution-works/)
  - 정규분포와 중심극한정리 — AI 학습에서 종 모양이 자꾸 나오는 이유. 골턴 보드, 표본 평균으로 보는 CLT, 가중합의 1/√d 스케일링(Xavier/He), MSE = 가우시안 가정
- **[How Monte Carlo Works](https://github.com/dev-jonghoonpark/how-monte-carlo-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-monte-carlo-works/)
  - 몬테카를로 근사 — **계산할 수 없는 기댓값을 뽑은 표본의 평균으로 대신한다**. 다트로 π 재기, 1/√N 법칙, 중요도 표본추출, 표본으로 KL 재기, 롤아웃과의 관계
- **[How Gradient Descent Works](https://github.com/dev-jonghoonpark/how-gradient-descent-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gradient-descent-works/)
  - 경사 하강법은 왜 지그재그로 움직이는가 — 학습률에 따라 갈리는 수렴·진동·발산, GD/Momentum/Adam 비교, 조건수 κ와 학습률의 딜레마, 증상별 진단 가이드
- **[How SGD Works](https://github.com/dev-jonghoonpark/how-sgd-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-sgd-works/)
  - 확률적 경사 하강법 — **GD와의 차이는 기울기를 몇 개로 계산하느냐(B) 하나뿐**. 미니배치 기울기의 불편성, 1/√B 법칙, 같은 계산량으로 다시 붙는 GD vs SGD 경주, 노이즈로 지역 최솟값 탈출하기, 에폭마다 셔플이 i.i.d. 추출보다 나은 이유
- **[How Adam Works](https://github.com/dev-jonghoonpark/how-adam-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-adam-works/)
  - Adam 옵티마이저 (Kingma & Ba, ICLR 2015) — **파라미터마다 따로 재는 보폭**. 이동 평균과 편향 보정, 손실 스케일과 무관한 스텝 크기, Adam이 늘 제일 빠르지는 않은 경우, Adam vs AdamW의 weight decay
- **[How Backprop Works](https://github.com/dev-jonghoonpark/how-backprop-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-backprop-works/)
  - 순전파·손실 함수·역전파 — 가중치는 어떻게 올바른 값을 찾아가는가. 계산 그래프 위의 연쇄 법칙, 사인 곡선을 배우는 신경망, 난수에서 시작한 3×3 필터가 소벨 필터로 수렴하는 과정
- **[How Convolution Works](https://github.com/dev-jonghoonpark/how-conv-work)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-conv-work/)
  - 합성곱은 실제로 무엇을 하는가 — "뒤집고·밀고·곱하고·더하기" 정의에서 임펄스 응답, 합성곱 정리, 2D 이미지 필터, 채널과 1×1 conv, CNN의 스트라이드·패딩까지
- **[How Fourier Transform Works](https://github.com/dev-jonghoonpark/how-fourier-transform-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-fourier-transform-works/)
  - 푸리에 변환·DFT·FFT — **FFT는 다른 변환이 아니라 DFT를 N log N에 계산하는 알고리즘**. 회전하는 점으로 보는 사인파, 깁스 현상, 에일리어싱, 8칸 DFT 계산기와 FFT 재귀 실행기, 창 함수와 제로패딩, 합성곱 정리
- **[How KL Divergence Works](https://github.com/dev-jonghoonpark/how-kl-divergence-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-kl-divergence-works/)
  - KL 발산 — **p인 세상을 q라고 믿었을 때 평균적으로 더 치르는 놀람**. 놀람 → 엔트로피 → 교차 엔트로피 → KL, 비대칭성, 정방향·역방향 맞추기, 교차 엔트로피 손실 = KL 최소화
- **[How Variational Inference Works](https://github.com/dev-jonghoonpark/how-variational-inference-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-variational-inference-works/)
  - 변분 추론 (Blei 외, 2017) — **log p(x) = ELBO + KL: 계산할 수 없는 적분을 ELBO 최대화로 바꾼다**. KL의 비대칭성, 평균장 CAVI, 재매개변수화 기울기, 블랙박스 VI

## AlexNet

- **[How AlexNet Works](https://github.com/dev-jonghoonpark/how-alexnet-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-alexnet-works/)
  - AlexNet은 실제로 어떻게 동작하는가 — 논문의 실제 conv1 커널과 ILSVRC 이미지로 브라우저에서 직접 계산해 보기

## ResNet

- **[How ResNet Works](https://github.com/dev-jonghoonpark/how-resnet-work)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-resnet-work/)
  - ResNet의 동작 원리를 브라우저에서 직접 실험하며 배우기
- **[ResNet Bottleneck](https://github.com/dev-jonghoonpark/resnet-bottleneck)** · [🔗 데모](https://dev-jonghoonpark.github.io/resnet-bottleneck/)
  - Bottleneck Block에서 1×1 conv가 하는 일
- **[ResNet의 BatchNorm](https://github.com/dev-jonghoonpark/resnet-batchnorm)** · [🔗 데모](https://dev-jonghoonpark.github.io/resnet-batchnorm/)
  - 깊은 네트워크는 왜 배치 정규화가 필요한가 — BN 수식과 γ·β, 역전파 흐름, ResNet 블록 안의 위치, BN·skip을 켜고 끄는 30층 신호 전파 시뮬레이션, 학습/추론 모드와 BN folding
- **[ResNet DJL Lab](https://github.com/dev-jonghoonpark/resnet-djl-lab)** · [🔗 데모](https://dev-jonghoonpark.github.io/resnet-djl-lab/)
  - v1과 v2의 차이는 새 연산이 아니라 **BN·ReLU·덧셈의 순서** 하나 — DJL(Java)로 두 버전을 구현하고, 고양이 사진 한 장이 학습 한 바퀴를 도는 80단계의 실제 값을 엔진 값과 나란히 싣는다
- **[How Dilated Convolution Works](https://github.com/dev-jonghoonpark/how-dilated-conv-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-dilated-conv-works/)
  - Dilated Convolution은 어떻게 풀링 없이 시야를 넓히는가 (Yu & Koltun, ICLR 2016) — 수용 영역의 지수적 확장(Figure 1 재현), 컨텍스트 모듈, 항등 초기화, gridding effect

## U-Net

- **[How U-Net Works](https://github.com/dev-jonghoonpark/how-unet-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-unet-works/)
  - U-Net (Ronneberger et al., MICCAI 2015) — **깊은 층의 “무엇”과 얕은 층의 “어디”를 채널로 이어 붙여 픽셀마다 답한다**. 크기 추적기, 스킵·풀링 유무 비교 학습, 가중치 지도

## 전이 학습

- **[How Transfer Learning Works](https://github.com/dev-jonghoonpark/how-transfer-learning-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-transfer-learning-works/)
  - 전이 학습 (Pan & Yang 2010; Yosinski 외 2014) — **아래층은 일반적, 위층은 특화: 몸통을 옮기고 머리만 새로 붙인다**. 처음부터·몸통 동결·미세 조정 비교, 부정적 전이, 파국적 망각

## N-gram

- **[How N-gram Works](https://github.com/dev-jonghoonpark/how-n-gram-work)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-n-gram-work/)
  - 세는 것만으로 언어를 예측하는 n-gram 언어 모델 — 편집 가능한 코퍼스로 카운트 행렬, 텍스트 생성, 희소성, 스무딩, 퍼플렉시티

## 단어 임베딩

- **[How word2vec Works](https://github.com/dev-jonghoonpark/how-word2vec-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-word2vec-works/)
  - word2vec은 어떻게 "king − man + woman ≈ queen"을 만드는가 — CBOW와 Skip-gram, 계층적 소프트맥스와 네거티브 샘플링, 서브샘플링, **브라우저에서 실제로 도는 SGNS 학습기**와 방금 학습한 벡터로 돌리는 유추 계산기

## RNN

- **[How RNN Works](https://github.com/dev-jonghoonpark/how-rnn-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-rnn-works/)
  - RNN 부흥기(2014–2016)를 따라가는 인터랙티브 노트 — 브라우저에서 학습하는 min-char-rnn, LSTM 게이트 조작기, 선택적 드롭아웃, Deep Speech 2 빔서치 시뮬레이터, 퀴즈
- **[How char-rnn Works](https://github.com/dev-jonghoonpark/how-char-rnn-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-char-rnn-works/)
  - Karpathy 「The Unreasonable Effectiveness of RNNs」(2015) 한국어 인터랙티브 해설 — step() 한 줄 따라가기, 온도 슬라이더, 셰익스피어 LSTM, 해석 가능한 셀
- **[How LSTM Works](https://github.com/dev-jonghoonpark/how-lstm-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-lstm-works/)
  - LSTM은 어떻게 기억하는가 — 기울기 소멸과 셀 상태 레일, 게이트 조작기, 손으로 심은 가중치로 괄호 깊이를 세는 LSTM, 핍홀·결합 게이트·GRU 변형과 파라미터 비교
- **[How GRU Works](https://github.com/dev-jonghoonpark/how-gru-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gru-works/)
  - GRU (Cho et al., EMNLP 2014) — **LSTM에서 게이트 하나를 덜어 낸 값**. 세 번의 수술로 LSTM에서 GRU에 도착하는 과정(가중치가 정확히 3/4), 상태가 볼록 결합이라 (−1, 1)에 갇혀 **세지 못하는** 대가
- **[How RNN Dropout Works](https://github.com/dev-jonghoonpark/how-rnn-dropout-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-rnn-dropout-works/)
  - 드롭아웃은 왜 순환 연결을 피해 가는가 (Zaremba et al., 2014) — 손상 횟수 **L+1** vs **L+1+Δt**, 경로 생존 시뮬레이션, PTB 퍼플렉시티 114.5 → 78.4
- **[How Bidirectional RNN Works](https://github.com/dev-jonghoonpark/how-bidirectional-rnn-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-bidirectional-rnn-works/)
  - 양방향 RNN — **미래를 보는 대가**. 정확도는 오르지만 실시간에서 쓸 수 없게 되는 이유를 시간 전개 재생기와 의존성 행렬로 확인하고, `/t/`·`/d/`를 가르는 증거가 다음 모음에 있는 실험, 언어 모델의 라벨 누수, 단방향으로 되돌릴 때 붙이는 행 합성곱까지
- **[LSTM Text Generation](https://github.com/dev-jonghoonpark/lstm-text-generation)** · 💻 내 컴퓨터에서 실행
  - 원리를 봤다면 직접 학습시켜 보는 쪽 — 정글북 원문으로 문자 단위 LSTM을 학습하는 Keras 실습

## 음성 인식 (Deep Speech 2)

- **[How Deep Speech 2 Works](https://github.com/dev-jonghoonpark/how-deep-speech-2-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-deep-speech-2-works/)
  - Deep Speech 2 (Amodei et al., 2015) — 논문을 앞에서부터 따라가며 표와 수식의 값을 브라우저에서 직접 계산한다. 7초 발화가 스텝 350개가 되는 모양 추적기, FFT 스펙트로그램, CTC 전진 변수 실행기
- **[How Row Convolution Works](https://github.com/dev-jonghoonpark/how-row-convolution-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-row-convolution-works/)
  - 행 합성곱은 어떻게 미래를 엿보는가 (DS2 3.7절) — 양방향·단방향·단방향+행 합성곱의 실시간 비교, depthwise 1D conv, τ=19 · 760 ms 상수 지연
- **[How CTC Beam Search Works](https://github.com/dev-jonghoonpark/how-ctc-beam-search-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-ctc-beam-search-works/)
  - 빔 서치는 무엇을 찾고 있는가 (DS2 3.8절·7.3절) — blank와 CTC 축약, 전수 열거로 드러나는 greedy의 실패, 프레임 단위 prefix beam search 실행기, 빔 폭에 따른 포화, α·β로 보는 언어 모델 재순위
- **[DS2 My Voice](https://github.com/dev-jonghoonpark/ds2-my-voice)** · [🔗 데모](https://dev-jonghoonpark.github.io/ds2-my-voice/) · 💻 내 컴퓨터에서 학습
  - 부품을 봤다면 DS2를 통째로 조립해 학습시켜 보는 쪽 — PyTorch로 구현한 축소판 DS2(18.5M)를 Zeroth-Korean으로 사전학습하고 **내 목소리 7분**으로 파인튜닝한다

## seq2seq

- **[How seq2seq Works](https://github.com/dev-jonghoonpark/how-seq2seq-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-seq2seq-works/)
  - seq2seq(2014)의 동작 원리 — 인코더·디코더 애니메이션, 고정 길이 병목, 입력 역순 트릭, 브라우저에서 학습하는 미니 LSTM seq2seq, 빔 서치와 퀴즈
- **[How Pointer Network Works](https://github.com/dev-jonghoonpark/how-pointer-network-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-pointer-network-works/)
  - Pointer Networks (Vinyals, Fortunato & Jaitly, NeurIPS 2015) — **어텐션 분포를 섞지 않고 그대로 출력으로 쓰기**. 출력 사전이 고정된 seq2seq의 한계, 점을 찍어 보는 볼록 껍질·TSP
- **[How Order Matters Works](https://github.com/dev-jonghoonpark/how-order-matters-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-order-matters-works/)
  - Order Matters (Vinyals, Bengio & Kudlur, ICLR 2016) — **체인 룰은 어떤 순서로 풀어도 같은 확률인데, 왜 순서를 바꾸면 성능이 달라지는가**. 입력 순서 실험, 집합을 순서 없이 읽는 Read-Process-Write

## 메모리 증강 신경망

- **[How Neural Turing Machines Work](https://github.com/dev-jonghoonpark/how-ntm-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-ntm-works/)
  - Neural Turing Machine (Graves, Wayne & Danihelka, 2014) — 기억을 **망 밖의 N × M 행렬**로 꺼내고, 주소를 **모든 칸에 나눈 가중치**로 정해 경사 하강으로 학습할 수 있게 만든 방법. 흐릿한 읽기·쓰기

## Transformer

- **[How Attention Works](https://github.com/dev-jonghoonpark/how-attention-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-attention-works/)
  - Attention Is All You Need — seq2seq 병목과 Bahdanau attention부터 Q·K·V, causal mask, 멀티헤드, 위치 인코딩, Pointer Networks까지 12개 데모와 퀴즈
- **[How Multi-Head Attention Works](https://github.com/dev-jonghoonpark/how-multi-head-attention-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-multi-head-attention-works/)
  - Multi-Head Scaled Dot-Product Attention (Vaswani et al., NeurIPS 2017) — **멀티헤드는 새 연산이 아니라 같은 내적 어텐션을 작은 공간 h개에서 따로 돌린 것**. √dₖ 포화 실험, 헤드 하나 vs 둘, 모양 추적기
- **[그림으로 보는 Transformer](https://github.com/dev-jonghoonpark/illustrated-transformer-ko)** · [🔗 데모](https://dev-jonghoonpark.github.io/illustrated-transformer-ko/)
  - Jay Alammar의 [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) 순서를 따라 새로 쓴 한국어 해설(원문 번역은 [nlpinkorean](https://nlpinkorean.github.io/illustrated-transformer/)) — **그림 속 숫자를 직접 계산해 보는** 쪽. 셀프 어텐션이 순서를 모른다는 실험, q·k·v 손계산기
- **[How Transformer Works](https://github.com/dev-jonghoonpark/how-transformer-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-transformer-works/)
  - Transformer (Vaswani et al., NeurIPS 2017) — 앞 자료가 어텐션의 **내부**였다면 이쪽은 **블록과 모델 전체**. 블록의 무게는 FFN에 있고 학습 성패를 가른 건 **잔차와 LayerNorm의 순서**라는 것을 축으로 — 셀프 어텐션 vs 순환 비용
- **[How SwiGLU Works](https://github.com/dev-jonghoonpark/how-swiglu-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-swiglu-works/)
  - SwiGLU (Shazeer, 2020) — **활성화 함수가 아니라 FFN 구조: Swish로 만든 게이트 × 선형 값**. 유닛 출력 지도, 손계산기, 은닉 폭이 8d/3인 이유
- **[How Positional Encoding Works](https://github.com/dev-jonghoonpark/how-positional-encoding-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-positional-encoding-works/)
  - 위치 인코딩은 왜 sin과 cos를 **함께** 쓰는가 — (sin, cos) 쌍은 도는 시계 바늘이라 "k칸 뒤"가 위치와 무관한 회전 행렬이 된다는 것, sin만으로는 안 되는 이유, 내적이 거리에만 의존하는 성질, 그리고 RoPE까지
- **[How BERT Works](https://github.com/dev-jonghoonpark/how-bert-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-bert-works/)
  - BERT (Devlin et al., NAACL 2019) — GPT와의 구조 차이는 **어텐션 마스크 한 장**, 진짜 기여는 **학습 과제**라는 것을 축으로. ELMo와의 양방향 비교, 마스크를 걷어내면 생기는 누수 경로, WordPiece 입력 조립기, 80/10/10 마스킹
- **[How GPT Works](https://github.com/dev-jonghoonpark/how-gpt-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gpt-works/)
  - GPT는 어떻게 다음 단어를 고르는가 — 3Blue1Brown 딥러닝 5~7장([DL5](https://www.youtube.com/watch?v=g38aoGttLhI) · [DL6](https://www.youtube.com/watch?v=_Z3rXeJahMs) · [DL7](https://www.youtube.com/watch?v=zHQLPJ8-9Qc))을 따라 입력부터 출력까지. 온도와 샘플링, 임베딩 벡터 연산, 어텐션 헤드, 뉴런 네 개짜리 MLP, 고차원 벡터의 거의-직교성
- **[How Universal Transformer Works](https://github.com/dev-jonghoonpark/how-universal-transformer-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-universal-transformer-works/)
  - Universal Transformer (Dehghani et al., ICLR 2019) — **층을 쌓지 말고, 같은 층을 T번**. 같은 층을 반복하면 깊이 방향 RNN이 되어 **파라미터와 연산이 분리된다**는 것을 축으로 — 파라미터·연산 계산기
- **[Annotated Transformer Modern](https://github.com/dev-jonghoonpark/annotated-transformer-modern)** · 💻 내 컴퓨터에서 학습
  - 코드를 직접 돌려 보는 쪽 — [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/)(Rush 2018, Huang 외 2022 개정)를 최신 라이브러리에서 돌아가게 고쳤다. 개발이 중단된 torchtext를 대체하는 등 **4곳만** 고치고 본문과 코드는 원본 그대로 두었으며
- **[Annotated Transformer Step by Step](https://github.com/dev-jonghoonpark/annotated-transformer-step-by-step)** · [🔗 데모](https://dev-jonghoonpark.github.io/annotated-transformer-step-by-step/)
  - 위 노트북을 어디서부터 읽을지 막막할 때 — 어텐션 함수 11줄짜리 빈 파일에서 시작해 부품을 하나씩 더하며 **18단계 만에 원본 코드(1,031줄)를 완성**한다. 단계마다 diff·설명·실행 결과를 나란히 보여 준다(←/→)

## 멀티모달 (이미지–텍스트)

- **[How CLIP Works](https://github.com/dev-jonghoonpark/how-clip-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-clip-works/)
  - CLIP (Radford et al., ICML 2021) — **분류기를 학습하지 않고 문장으로 적는다: 이미지–텍스트 4억 쌍 대조 학습으로 만든 공유 임베딩 공간**. 대조 손실·온도 계산기, 브라우저 미니 CLIP 학습, 제로샷 분류기 조립

## 이미지 생성

- **[How GAN Works](https://github.com/dev-jonghoonpark/how-gan-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gan-works/)
  - Generative Adversarial Nets (Goodfellow et al., NIPS 2014) — **손실 함수를 신경망에게 맡긴다: 판별자가 최적이면 두 신경망의 게임은 JS 발산 최소화**. 최적 판별자 계산기, 브라우저 GAN 학습, Dirac-GAN
- **[How DDPM Works](https://github.com/dev-jonghoonpark/how-ddpm-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-ddpm-works/)
  - Denoising Diffusion Probabilistic Models (Ho et al., NeurIPS 2020) — **노이즈를 더하는 과정을 거꾸로 배운다: 생성을 "섞인 노이즈 맞히기" 회귀 T개로 쪼갠다**. 스케줄 계산기, 1차원 역방향 실행기, 브라우저 학습
- **[How Stable Diffusion Works](https://github.com/dev-jonghoonpark/how-stable-diffusion-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-stable-diffusion-works/)
  - Stable Diffusion (Rombach et al., CVPR 2022) — **출발점은 여전히 노이즈, 텍스트는 매 단계 교차 어텐션으로 들어간다**. 같은 노이즈·다른 문장, 텍스트 중간에 빼기, 브라우저 학습과 가이던스
- **[How Text-to-Image Works](https://github.com/dev-jonghoonpark/how-text-to-image-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-text-to-image-works/)
  - DALL·E (Ramesh 외, 2021) vs Stable Diffusion (Rombach 외, 2022) — **한 칸씩 쌓을까(자기회귀), 전체를 여러 번 다듬을까(확산)**. 실수 전파 비교, 노이즈와 주파수, DDIM, 가이던스

## 지시 따르기와 RLHF

- **[How RLHF Works](https://github.com/dev-jonghoonpark/how-rlhf-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-rlhf-works/)
  - RLHF 기초 (Christiano 외 2017 → DPO 2023) — **좋은 답의 점수는 손으로 쓸 수 없으니, 사람이 고른 비교로 보상 모델을 만들고 KL로 붙잡은 채 최대화한다**. 정책 기울기, 손으로 쓴 보상, 보상 해킹, DPO
- **[How InstructGPT Works](https://github.com/dev-jonghoonpark/how-instructgpt-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-instructgpt-works/)
  - InstructGPT (Ouyang et al., NeurIPS 2022) — **사람의 선호 순위로 보상 모델을 만들고, 그 점수를 올리도록 PPO로 학습한다(RLHF)**. ChatGPT의 전신. 브라우저 보상 모델 학습, KL 벌점과 과최적화
- **[How HH-RLHF Works](https://github.com/dev-jonghoonpark/how-hh-rlhf-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-hh-rlhf-works/)
  - HH-RLHF (Bai et al., Anthropic 2022) — **도움과 무해는 서로 당기지만, 큰 선호 모델은 둘을 함께 배운다**. 혼합 비율 PM 학습, 보상 ∝ √KL, train/test PM 과최적화, 인질 협상가
- **[How Context Distillation Works](https://github.com/dev-jonghoonpark/how-context-distillation-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-context-distillation-works/)
  - 맥락 증류 (Askell et al., 2021) — **프롬프트를 붙인 자신의 분포를, 프롬프트 없이 내도록 KL로 배운다**. 브라우저 장난감 증류, 스크래치패드 증류, Llama 2 안전 증류·GAtt

## 추론 모델

- **[How o1 Works](https://github.com/dev-jonghoonpark/how-o1-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-o1-works/)
  - OpenAI o1 (OpenAI, 2024) — **답하기 전에 생각하는 데 계산을 쓴다: 사고 사슬을 RL로 학습해 테스트 시 계산이 새 스케일링 축이 된다**. 다수결·채점기 시뮬레이터, 검산 습관을 배우는 RL, 암호 해독 CoT
- **[How DeepSeek-R1 Works](https://github.com/dev-jonghoonpark/how-deepseek-r1-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-deepseek-r1-works/)
  - DeepSeek-R1 (DeepSeek-AI, 2025) — **풀이를 가르치지 않고 정답만 채점했더니 생각이 길어지고 검산이 생겼다**. GRPO 이점 계산기, 브라우저 미니 GRPO 학습, aha moment, 다수결 계산기

## 오픈 모델

- **[How Gemma 3 Works](https://github.com/dev-jonghoonpark/how-gemma-3-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gemma-3-works/)
  - Gemma 3 Technical Report (Google DeepMind, 2025) — **로컬 층 5개마다 글로벌 층 1개만 둬서 128K 문맥의 KV 캐시를 줄인다**. KV 캐시 계산기, RoPE 재조정, Pan & Scan, 로짓 256개 증류
- **[How Gemma 4 Works](https://github.com/dev-jonghoonpark/how-gemma-4-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gemma-4-works/)
  - Gemma 4 (Google DeepMind, 2026) — **가중치·KV 캐시·토큰당 계산 세 예산을 아끼는 부품의 조합**. KV 캐시 계산기, 키=값 37.5% 역산, 이미지 리사이즈, 추측 디코딩, QAT

## 강화학습과 탐색 (AlphaGo · AlphaGo Zero · MuZero)

- **[How AlphaGo Works](https://github.com/dev-jonghoonpark/how-alphago-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-alphago-works/)
  - AlphaGo (Silver et al., Nature 2016) — **분류용 CNN이 머리 하나만 바꿔 형세 판단기가 되는 과정**을 축으로. 탐색 공간 계산기, 48장 특징 평면 뷰어, 롤아웃과 REINFORCE, 정책 머리 ↔ 가치 머리 바꾸기, 기보 암기 재현 실험
- **[How AlphaGo Zero Works](https://github.com/dev-jonghoonpark/how-alphago-zero-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-alphago-zero-works/)
  - AlphaGo Zero (Silver et al., Nature 2017) — **라벨의 출처가 사람 기보에서 자기 탐색(MCTS 방문 분포 π)으로 바뀌었다**. 17장 입력 평면 뷰어, PUCT 탐색 실험, 브라우저에서 처음부터 학습하는 미니 AlphaZero
- **[몬테카를로 롤아웃](https://github.com/dev-jonghoonpark/how-alphago-zero-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-alphago-zero-works/rollout.html)
  - How AlphaGo Zero Works의 보충 자료 — **롤아웃이 재는 것은 최선의 결과가 아니라 롤아웃 정책끼리 둔 결과**. 분산과 편향, 수마다 롤아웃으로 고르기, AlphaGo Zero가 뺀 이유. 바탕이 되는 근사는 [How Monte Carlo Works](https://dev-jonghoonpark.github.io/how-monte-carlo-works/)
- **[리프와 종국](https://github.com/dev-jonghoonpark/how-alphago-zero-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-alphago-zero-works/leaf.html)
  - How AlphaGo Zero Works의 보충 자료 — **리프는 게임의 끝이 아니라 탐색 트리의 가장자리**. 고정 예시로 MCTS 시뮬레이션 8번을 한 단계씩 넘겨 보기
- **[How MuZero Works](https://github.com/dev-jonghoonpark/how-muzero-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-muzero-works/)
  - MuZero (Schrittwieser et al., Nature 2020) — **규칙 없이, 보상·가치·정책만 맞히는 학습된 모델 위에서 탐색**. h·g·f 펼친 그림, 은닉 상태 MCTS 한 단계씩, 브라우저에서 학습하는 미니 MuZero

## 로봇 학습

- **[How Robot Learning Works](https://github.com/dev-jonghoonpark/how-robot-learning-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-robot-learning-works/)
  - Robot Learning: A Tutorial (Capuano et al., Hugging Face 2025) — **식으로 짠 제어에서 시연을 따라 하는 VLA까지, 챕터마다 한 페이지**. 실제 SO-101 데이터, 2링크 팔 IK, HIL-SERL 비교, 확산·플로 매칭 샘플러, π₀ 어텐션 마스크

## 스케일링과 병렬화

- **[How Scaling Laws Work](https://github.com/dev-jonghoonpark/how-scaling-laws-work)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-scaling-laws-work/)
  - Scaling Laws for Neural Language Models (Kaplan et al., arXiv 2020) — **loss는 규모(N·D·C)의 멱법칙이라 학습하기 전에 계산할 수 있다**. 로그-로그 직선, L(N)·L(D)·L(C) 계산기
- **[How GPipe Works](https://github.com/dev-jonghoonpark/how-gpipe-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gpipe-works/)
  - GPipe (Huang et al., NeurIPS 2019) — **모델은 층으로 자르고, 배치는 마이크로배치로 쪼개고, 갱신은 한 번에 — 그래서 장치를 몇 대로 나누든 학습되는 수학은 같다**. 표 1 메모리 계산기, K·M 파이프라인 타임라인 재생기
- **[How FSDP Works](https://github.com/dev-jonghoonpark/how-fsdp-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-fsdp-works/)
  - Fully Sharded Data Parallel — Ahmed Taha의 [강의](https://www.youtube.com/watch?v=By_O0k102PY)를 따라 **메모리 → 통신 → DDP → 모델 자르기 → FSDP**로 쌓아 올린다. 메모리 계산기, NCCL 집합 통신 실행기, 한 스텝 재생기
- **[How Mesh-TensorFlow Works](https://github.com/dev-jonghoonpark/how-mesh-tensorflow-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-mesh-tensorflow-works/)
  - Mesh-TensorFlow (Shazeer et al., NeurIPS 2018) — Noam Shazeer의 [발표](https://www.youtube.com/watch?v=HgGyWS40g-g)를 따라 — **차원에 이름을 붙여 메시에 나누면 같은 SPMD 프로그램이 모델 병렬이 된다**. MLP 분할 실행기, 레이아웃 계산기
- **[How GShard Works](https://github.com/dev-jonghoonpark/how-gshard-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-gshard-works/)
  - GShard (Lepikhin et al., 2020) — **모델은 top-2 전문가로 키우고, 나누기는 주석 몇 줄과 컴파일러(SPMD)에 맡긴다**. top-2 게이트 손계산기, 용량·넘침 시뮬레이터, 장치별 AllToAll 재생기
- **[How Switch Transformer Works](https://github.com/dev-jonghoonpark/how-switch-transformer-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-switch-transformer-works/)
  - Switch Transformers (Fedus, Zoph & Shazeer, 2021) — **토큰마다 전문가 하나만 켜서, 연산은 그대로 두고 파라미터만 늘린다**. 라우터 손계산기, 용량·드롭 시뮬레이터, 브라우저에서 학습하는 부하 균형 손실
- **[How Parallelism Works](https://github.com/dev-jonghoonpark/how-parallelism-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-parallelism-works/)
  - 데이터·텐서·파이프라인·컨텍스트·전문가 병렬 — **하나만 쓰는 표준은 없고, 통신이 잦은 축일수록 가까운 GPU에 두는 하이브리드가 표준**. ZeRO 단계별 메모리 계산기, Megatron 텐서 병렬의 계산 대 all-reduce(NVLink vs 서버 사이)

## 표현과 관계 추론

- **[How VLAE Works](https://github.com/dev-jonghoonpark/how-vlae-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-vlae-works/)
  - Variational Lossy Autoencoder (Chen et al., ICLR 2017) — **잠재 코드에는 디코더가 혼자 모델링할 수 없는 정보만 담긴다**. ELBO 계산기, Bits-Back 코드 장부, posterior collapse 재현
- **[How Relation Network Works](https://github.com/dev-jonghoonpark/how-relation-network-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-relation-network-works/)
  - A Simple Neural Network Module for Relational Reasoning (Santoro et al., NeurIPS 2017) — **모든 객체 쌍에 같은 함수 g를 적용하고 더한다**. n² 쌍 열거, 합으로 얻는 순서 불변성
- **[How MPNN Works](https://github.com/dev-jonghoonpark/how-mpnn-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-mpnn-works/)
  - Neural Message Passing for Quantum Chemistry (Gilmer et al., ICML 2017) — **그래프 신경망 여덟 개는 메시지·갱신·판독 세 함수의 선택만 다르다**. 메시지 전달 단계 실행기, 엣지 네트워크, 브라우저 학습
- **[How Relational RNN Works](https://github.com/dev-jonghoonpark/how-relational-rnn-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-relational-rnn-works/)
  - Relational Recurrent Neural Networks (Santoro et al., NeurIPS 2018) — **메모리 갱신을 [M; x] 위의 셀프 어텐션으로 바꿔, 같은 어텐션 한 번이 입력 받아들이기와 기억끼리의 비교를 함께 한다**. N번째로 먼 점

## 복잡도와 압축

- **[How Kolmogorov Complexity Works](https://github.com/dev-jonghoonpark/how-kolmogorov-complexity-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-kolmogorov-complexity-works/)
  - 콜모고로프 복잡도 (Solomonoff 1964 · Kolmogorov 1965 · Chaitin 1966) — **규칙성이 있다는 것은 짧게 적을 수 있다는 것이고, 짧게 적을 수 있다는 것은 예측할 수 있다는 것**. 장난감 기계로 정확히 구하는 최단 설명, 불변성 정리
- **[How Complexodynamics Works](https://github.com/dev-jonghoonpark/how-complexodynamics-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-complexodynamics-works/)
  - The First Law of Complexodynamics (Aaronson, 2011 · Aaronson, Carroll & Ouellette, 2014) — **엔트로피는 상태를 통째로 적는 비용이고, 흥미로운 복잡도는 흐리게 본 뒤에도 남는 것을 적는 비용**
- **[How MDL Works](https://github.com/dev-jonghoonpark/how-mdl-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-mdl-works/)
  - Keeping Neural Networks Simple (Hinton & van Camp, 1993) — **일반화는 압축이다**. 가중치·미스핏 비트, bits-back 시뮬레이터, 가중치 감쇠·MDL 비교, ELBO로의 연결
- **[How Model Compression Works](https://github.com/dev-jonghoonpark/how-model-compression-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-model-compression-works/)
  - 모델 압축 — 가중치 양자화와 저계수 근사 (DeMoss 외, 2024) — **압축은 파라미터 공간이 아니라 함수 공간에서 일어난다**. 양자화 손 계산, PTQ·QAT 비교, SVD 저계수 근사
- **[How Knowledge Distillation Works](https://github.com/dev-jonghoonpark/how-knowledge-distillation-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-knowledge-distillation-works/)
  - Distilling the Knowledge in a Neural Network (Hinton, Vinyals & Dean, 2015) — **정답이 아니라 오답들의 확률에서 배운다**. 온도 T로 보는 교사 출력, 브라우저 증류 학습, 본 적 없는 숫자 3 실험
- **[How Teacher Assistant Works](https://github.com/dev-jonghoonpark/how-teacher-assistant-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-teacher-assistant-works/)
  - Improved Knowledge Distillation via Teacher Assistant (Mirzadeh 외, 2020) — **교사가 너무 크면 학생이 따라 하지 못하니 중간 크기 조교를 둔다**. 교사 크기 스윕, 브라우저 증류, 증류 경로 격자와 동적 계획법

## 지능의 정의와 안전

- **[How Universal Intelligence Works](https://github.com/dev-jonghoonpark/how-universal-intelligence-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-universal-intelligence-works/)
  - Machine Super Intelligence (Legg, PhD thesis 2008) · Universal Intelligence (Legg & Hutter, 2007) — **보편 지능은 단순한 환경일수록 크게 쳐 준 성적의 가중합**. 지능 정의 71개 탐색기

## 프라이버시와 연합 학습

- **[How Federated Learning Works](https://github.com/dev-jonghoonpark/how-federated-learning-works)** · [🔗 데모](https://dev-jonghoonpark.github.io/how-federated-learning-works/)
  - 연합 학습 — LINE 스티커 추천 (Tech-Verse 2022 [발표](https://www.youtube.com/watch?v=v-VwByrji0c)) — **데이터를 모으는 대신 모델을 모은다**. FedAvg 시뮬레이터, 후보 생성 클러스터링, 로컬 DP의 ε과 σ/√m

## PyTorch로 직접 만들기

- **[Introduction to PyTorch Step by Step](https://github.com/dev-jonghoonpark/introduction-to-pytorch)** · [🔗 단계별 해설](https://dev-jonghoonpark.github.io/introduction-to-pytorch/)
  - 「딥러닝을 위한 파이토치 입문」 예제를 현재 PyTorch로 다시 쓴 코드 — **빈 파일에서 한 조각씩 더해 완성본에 도달한다**. 단계마다 diff와 실행 결과
  - [CNN](https://dev-jonghoonpark.github.io/introduction-to-pytorch/cnn/) — ResNet18로 CIFAR-10 분류
  - [RNN](https://dev-jonghoonpark.github.io/introduction-to-pytorch/rnn/) — KOSPI 종가 예측, LSTM·GRU 비교
  - [GAN](https://dev-jonghoonpark.github.io/introduction-to-pytorch/gan/) — Vanilla GAN으로 28×28 옷 그림 생성
  - [깊은 K-평균](https://dev-jonghoonpark.github.io/introduction-to-pytorch/deep-kmeans/) — 라벨 없는 MNIST 군집화
  - [의사 라벨링](https://dev-jonghoonpark.github.io/introduction-to-pytorch/pseudo-labeling/) — 정답 200장으로 MNIST 준지도 학습
  - [MAML](https://dev-jonghoonpark.github.io/introduction-to-pytorch/maml/) — 점 5개로 새 사인 함수에 적응
  - [은닉 유체 메카니즘](https://dev-jonghoonpark.github.io/introduction-to-pytorch/hfm/) — 농도만 보고 속도·압력을 추정하는 PINN

## LLM 레퍼런스 노트

- **[Alisa의 LLM 노트 (한국어 번역)](https://github.com/dev-jonghoonpark/book-of-llms-ko)** · [🔗 읽기](https://dev-jonghoonpark.github.io/book-of-llms-ko/)
  - Alisa Liu의 「[Alisa’s book of LLMs](https://alisawuffles.notion.site/alisa-s-book-of-llms)」 비공식 번역 — 인터랙티브 데모가 아니라 **LLM 전반을 수식으로 정리한 학습 노트**. 역전파 shape 추적, 파라미터·FLOPs·메모리 계산, RMSNorm·SwiGLU·RoPE
