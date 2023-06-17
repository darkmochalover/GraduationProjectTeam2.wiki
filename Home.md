### 졸업작품 1
## 주제
"🎬 StoryBlender: 내 최애가 다른 작품의 주인공이었다면?"
# Motivation
• 만화나 웹툰, 소설, 영화, 드라마 등 다양한 원작 엔터테인먼트를 단순히 즐기는 것 뿐만 아니라, 현재에는 새로운 창작물을 원하고 원작을 바탕으로 2차 창작하는 팬층이 존재함.
• 팬들이나 마니아층, 혹은 새로운 스토리 전개가 궁금한 사람들을 위한 서비스를 개발한다.
[창의성과 상상력 향상] [팬층과 상호작용] [이야기를 바라보는 새로운 시각]


# Architecture
![수정아키최종](https://github.com/darkmochalover/GraduationProjectTeam2/assets/103321454/25c4959b-2425-408c-8b05-cb19ab5eb634)
• 본 task의 전체적인 구조도입니다.
• first input
 - < 작품 A, 작품 B > (유저에 의해 입력)
• last output
 - < B의 주인공이 작품 A의 주인공이었을 때 펼쳐졌을법 한 스토리 + 그에 어울리는 삽화 > 를 책 화면에 출력합니다. 

• 모듈 1. prompt 생성
 - < 작품 A, 작품 B > → <prompt 생성>
 - prompt templete은 여러 가지를 실험해보면서 성능이 가장 잘 나오는 것으로 결정할 것 (prompt engineering)

• 모듈 2. ChatGPT 활용 - 이야기 생성
 - 생성한 프롬프트를 통해 api 요청
 - 생성한 이야기 얻음

• 모듈 3. 생성된 이야기 점수 검사
 - 생성된 이야기의 신뢰성과 논리성을 보장하기 위해 검사하는 부분을 만듦.
 - Pretrained Language Model을 사용해 word embedding을 얻고, LSTM pooling한 뒤 document representation을 얻음.
 - 그 뒤, Recurrent Highway Net Layer 통과하여 Regression 수행, 최종 story point estimate score 얻음.

 - if(score ≥ threshold) : 생성된 이야기 사용, 모듈 4로 이동 **→ [이야기 출력]**
 - if(score ≥ threshold) : 생성된 이야기 버림, 모듈 2로 이동해 다시 스토리 재생성

 - 🔗 Reference: https://ieeexplore.ieee.org/document/8255666 

• 모듈 4. ChatGPT 활용 - 요약문 생성
 - Stable Diffusion model에 넣기 위한 전처리 과정임.
 - 생성된 이야기를 영어 요약문으로 바꿈.

• 모듈 5. Stable Diffusion - 이미지 생성
 - 이야기와 어울리는 삽화 생성 **→ [이미지 출력]**

# Method
