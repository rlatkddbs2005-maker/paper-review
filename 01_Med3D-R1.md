# 📄 Med3D-R1: Mitigating Narrative Bias and Enhancing Reasoning Consistency in 3D Medical Vision-Language Models
 
- **학회/발표연도**: MICCAI 2026
- **저자/소속**: Haoran Lai 외 (USTC·USTC Suzhou Institute 중심, Renmin University·iFlytek 등 공동)
- **논문 링크**: [Springer](https://link.springer.com/chapter/10.1007/978-3-032-38062-3_36)
- **코드 저장소**: [laihaoran/Med3D-R1](https://github.com/laihaoran/Med3D-R1)
- **핵심 키워드**: `3D CT`, `VLM`, `GRPO`, `Bias Mitigation`
---
 
##  1줄 요약
- 3D CT VLM에서 **RAM**(정렬 안정화)과 **ARW**(판독문 서술 편향 완화)로 SFT하고, **Consistency Reward**를 더한 **GRPO**로 추론까지 방사선판독문을 레퍼런스로 지도학습해 3D 이상 소견 진단 SOTA를 달성한 논문.
---
 
##  1. 어떤 문제를 풀려고 하나요? 
- **① 모달리티 갭**: 3D CT feature와 텍스트 임베딩 공간의 차이 때문에 단순 projection하면 시각 토큰이 표류하고, 강제로 정렬하면 세밀한 병변 정보가 깨짐.
- **② 구조적 서술 편향**: 판독문은 관례적으로 정상 소견을 앞에, 비정상 소견을 뒤에 씀.
- **③ 정답만 보는 RL**: 기존 RL 의료 VLM은 최종 정답만 보상해서, 중간 추론에 실제 의학적 근거가 없거나 환각이 섞여도 막지 못함.
---
 
##  2. 어떻게 해결했나요? 
- **RAM**: 이미지 토큰을 LLM 어휘 임베딩의 평균(semantic anchor) 쪽으로 보간해서 3D–텍스트 정렬을 안정화.
- **ARW**: 비정상 문장의 토큰에 loss 가중치를 더 줘서, SFT 때 비정상 소견에 민감해지게 함.
- **Consistency Reward**: GRPO 때 정답 보상뿐 아니라, 생성한 추론이 실제 판독문과 얼마나 일치하는지도 보상.
- **결과**: RAD-ChestCT 외부 테스트에서 정확도 26.6%(SFT) → 45%(RL 후), 2D VLM 최고 35.2%를 넘어섬 SOTA달성.
---
 
##  3. 읽고 느낀 점 & 내 생각 
AIMHI 연구실에서 처음 한 세미나 발표였고 처음 읽은 논문이라 의미가 컸다. RL, supervision, VQA, MVQA, GRPO, ResNet, interpolation 개념을 공부할 수 있었고, SOTA, zero-shot, F1 score 같은 평가 용어도 알게 되어 좋았다. 다만 이번에는 논문에서 출발해 모르는 개념을 찾아가는 탑다운 방식으로 공부했기 때문에, ResNet과 GRPO는 바텀업으로 더 깊게 공부해야겠다고 느꼈고, U-Net 같은 다른 중요한 개념들도 더 공부해보는 게 좋겠다고 생각했다.
 
발표 중에 semantic anchor를 모든 단어 임베딩으로 만드는데, 모든 단어가 아니라 abnormal 같은 특정 중요 단어에 가중치를 더 두면 어떻겠냐는 질문을 받았고, 이 질문에 대해 깊게 생각해보게 되었다. 앞으로 더 알아볼 예정이다. 또 논문을 읽으면서, 단순히 abnormal한 문장에 가중치를 주는 것만으로 문제가 해결된다는 점에는 의문이 들었다.
 
---
 
