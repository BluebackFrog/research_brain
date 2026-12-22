> 해상도를 낮춰 생성 속도를 높이면서도 원래 영상의 구도와 움직임을 유지할 수 있을까?

### 초반에 구도와 움직임을 잡고 저해상도로 전환
- **[CVPR’26](https://openaccess.thecvf.com/content/CVPR2026/papers/Ding_SURF_Signature-Retained_Fast_Video_Generation_CVPR_2026_paper.pdf)** · [SURF](https://arxiv.org/pdf/2603.21002) — 모델에 맞는 해상도에서 시작해 저해상도 미리보기를 완성한 뒤, 별도의 1B Refiner로 디테일을 복원한다.
- **Preprint** · [PreFLOP](https://arxiv.org/pdf/2611.39880) — 중간 latent의 저주파 성분을 남기고 노이즈 수준을 보정해 원본과 유사한 저해상도 미리보기를 만든다.

### 처음부터 저해상도에서 움직임 생성
- **[AAAI’26](https://doi.org/10.1609/aaai.v40i15.38270)** · [FlashVideo](https://arxiv.org/pdf/2502.05179) — CogVideoX-5B를 LoRA로 270p에 맞춰 움직임을 생성하고, 별도의 모델로 1080p 디테일을 더한다.
- **Preprint** · [SwiftI2V](https://arxiv.org/pdf/2605.06356) — Wan2.1-I2V에 360p용 LoRA를 적용해 움직임을 만든 뒤, 이 영상과 원본 이미지를 함께 활용해 2K 영상을 생성한다.

### Denoising 단계별 해상도 조절
- **Preprint** · [Bottleneck Sampling](https://arxiv.org/pdf/2503.18940) — 고해상도 → 저해상도 → 고해상도 순으로 전환해 추가 학습 없이 중간 단계의 연산량을 줄인다.
- **[CVPR’26](https://qualcomm-ai-research.github.io/PyramidalWan/)** · [PyramidalWan](https://arxiv.org/pdf/2601.04792) — 생성 과정에서 공간 해상도와 프레임 수를 함께 늘리도록 Wan2.1을 미세조정한다.

*2026-12-17 확인 기준. Preprint는 공개된 학회 채택 기록을 확인하지 못한 논문.*
