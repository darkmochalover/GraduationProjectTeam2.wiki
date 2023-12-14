# 졸업작품 2 History

# **Metrics**

---

## **Moverscore**

### MoverScore

- **a combination of (i) and (ii)**

(i) contextualized representations of system and reference text

(ii) a distance between these representations measureing the semantic distance between system outputs and references.

- **두 텍스트가 공유하고 있는 표현을 포착할 뿐만 아니라,**

(e.g. intersect(A,B))

**system text의 내용이 reference와 얼마나 벗어났는지를 distance metric을 통해 평가하여 반영함.**

(e.g. union(A,B) - intersect(A,B))

### 다른 평가지표와 비교

- 각각
    - BERTScore: hard alignments (one-to-one)
    - MoverScore: soft alignments (many-to-one)

에 의존하기 때문에 MoverScore는 두 텍스트 간 변환을 위한 최소 노력을 찾는 제한된 최적화 문제를 해결

- > 한 시퀀스의 의미론적 관련 단어를 다른 시퀀스의 각각의 단어에 매핑할 수 있다.

[https://lh7-us.googleusercontent.com/R0EdG1Ast0KLTofGP_L80qNxVpbhdG8RjlZHjDxptxyaeEQZv7vn2DywFKxsFcPLLcy7nhhTSpu0bCgpR83pZik-Ux7ElUTsw6gI5RlJzhOZw8kKz8JS_6UAI8xdZxiClANzLnTjaZNaqLjCHOPEfpU](https://lh7-us.googleusercontent.com/R0EdG1Ast0KLTofGP_L80qNxVpbhdG8RjlZHjDxptxyaeEQZv7vn2DywFKxsFcPLLcy7nhhTSpu0bCgpR83pZik-Ux7ElUTsw6gI5RlJzhOZw8kKz8JS_6UAI8xdZxiClANzLnTjaZNaqLjCHOPEfpU)

- 이 논문의 저자들은 요약, 기계 번역, 이미지 캡션 및 데이터 텍스트 생성을 포함한 여러 텍스트 생성 작업에 대해 MoverScore를 평가함.

( BLEU, ROUGE, METEOR, CIDEr 등과 비교)

- 결과:
    - MoverScore가 모든 작업에서 텍스트 품질에 대한 인간의 판단과 높은 상관관계를 가지고 있으며, 많은 경우에 다른 지표를 능가한다는 것을 보여주었다.
    - ex) Summarization : **MoverScore = 0.91**, > BLEU=0.77, ROUGE=0.79로,

다른 평가지표에 비해 인간의 판단과 0.91의 상관관계를 달성했다.

- 이는 MoverScore가 텍스트 생성 시스템에 대한 더 **"인간과 같은" 평가**와 비슷한 지표를 제공한다는 것을 시사함

[https://lh7-us.googleusercontent.com/5e00BrtfxBW8LwwweJ7ewE_Z-ShfBNPf_d1w3dVnL5Tyw2dchzfiSnwEAWInRzmWJi0P96wwmOEQM_E4YuGaufHGT1nCvE0GqjMftjceJGKefGU0h473xODXX5BCFpy810KwLxMMBFXc3hxz-Ez3Pww](https://lh7-us.googleusercontent.com/5e00BrtfxBW8LwwweJ7ewE_Z-ShfBNPf_d1w3dVnL5Tyw2dchzfiSnwEAWInRzmWJi0P96wwmOEQM_E4YuGaufHGT1nCvE0GqjMftjceJGKefGU0h473xODXX5BCFpy810KwLxMMBFXc3hxz-Ez3Pww)

### 데모

[https://lh7-us.googleusercontent.com/e0NJnWXyttGQ4uhulbo2NdnuHlD7GnklJeNMSdmk4799BGwrBIyit4xp6FgaePuuGUPhf8EuDNE88NNBEnXgtHqqErSzu28MujsF2xuFDU0SyqTHHeieNnxJfxqgj_XUfWumAzNBjHlv7otbM_Oy29o](https://lh7-us.googleusercontent.com/e0NJnWXyttGQ4uhulbo2NdnuHlD7GnklJeNMSdmk4799BGwrBIyit4xp6FgaePuuGUPhf8EuDNE88NNBEnXgtHqqErSzu28MujsF2xuFDU0SyqTHHeieNnxJfxqgj_XUfWumAzNBjHlv7otbM_Oy29o)

---

## **API**

총 사용된 API는 ChatGPT, 파파고, 한국 영상자료원,CLOVA, stable diffusion이 사용되었다.

| API | 용도 |
| --- | --- |
| ChatGPT | 이야기 생성 |
| stable diffusion | 이미지 생성 |
| 한국 영상 자료원 | ChatGPT에 영화의 정보 제공 |
| CLOVA | stable diffusion에 ChatGPT에 넣기 위한 이야기 요약 |
| 파파고 | stable diffusion에 인풋을 넣기 위해 요약된 이야기 번역 |

### **Web server**

테스트를 위한 웹서버는 flask로 구현하였다. 로컬 서버를 이용해 테스트 환경을 구축하였다.

# **Image Generation**

## Stable Diffusion

텍스트 및 이미지 프롬프트에서 실사 이미지를 생성하는 생성형 인공 지능(생성형 AI) 모델

- 텍스트 프롬프트로 한국어를 지원하지 않기 때문에, 파파고 api를 이용하여 프롬프트를 영어로 변환
- 텍스트 프롬프트의 길이가 길어질수록 이미지 생성 시 소요되는 시간이 길어지기 때문에 전체 이야기를 CLOVA api를 이용하여 핵심 요약 후 모델에 주입

예시

[https://lh7-us.googleusercontent.com/99T6FJvrUHATK16d8sVJawwW9-g5KzzR9BFzSdWGSU2Q-IjdJo7z9JU9NH2OLFDtrkVoce0bNaRrtPhtthKmf6CeTzY0clsTPDoH4OgQuUI_cHBIj0vbE3v64MLta8c9BjheG-xwkGrUocfSfCV0IyE](https://lh7-us.googleusercontent.com/99T6FJvrUHATK16d8sVJawwW9-g5KzzR9BFzSdWGSU2Q-IjdJo7z9JU9NH2OLFDtrkVoce0bNaRrtPhtthKmf6CeTzY0clsTPDoH4OgQuUI_cHBIj0vbE3v64MLta8c9BjheG-xwkGrUocfSfCV0IyE)