# iPhone-Case-3Dprinting
iPhone 16 Plus 호환형 UV 살균·전면 LED 조명·거치대 기능을 갖춘 모듈형 스마트폰 케이스 설계 및 3D 프린팅을 통한 프로토타입 제작

📅 **기간**: Mar 2025 – Jun 2025

## 📖 프로젝트 개요 

본 프로젝트는 **Siemens NX**를 활용해 **iPhone 16 Plus 호환형 UV 살균·전면 LED 조명·거치대 기능을 갖춘 모듈형 스마트폰 케이스**를 설계하고 **3D 프린터**로 프로토타입을 제작한 후, Meshy와 ChatGPT 기반 프롬프트를 이용해 **Generative AI로 3D 모델을 생성 및 비교**하여 CAD 설계와 AI 모델링의 효율성을 분석하는 것을 목표로 합니다.

## 🔍 프로젝트 필요성

- **위생 문제 개선**: 케이스 표면에 세균이 쉽게 번식하여 관리가 어렵고 비위생적인 문제 발생
- **야간 전면 촬영 환경 개선**: 야간 촬영 시, 화면 밝기를 순간적으로 높여 조명 역할을 대신할 수 있지만, 이 방식은 화질이 저하된다는 단점 존재
- **다양한 기능**: 보호 기능 외에 추가 기능이 있더라도 일반적으로 하나에 그쳐, 실용성이 제한적이고 사용자 니즈 충족시키기에 부족

## 📂 프로젝트 구조

```
├── data/                         # 데이터 저장 폴더
│   ├── after/                    # 전처리된 데이터
│   │   ├── data_optimization_candidate.xlsx   # 후보지 데이터
│   │   ├── data_optimization_demand.xlsx      # 수요지 데이터
│   │   ├── data_optimization_distance.xlsx    # 후보지와 수요지 간 거리 데이터
│   │   ├── hj_df2.csv                         # 시군구별 데이터
│   │   ├── 학교통합정보_cleaned.csv            # 학교 데이터
├── modeling/                      
│   ├── cluster_shap.ipynb                     # 클러스터링 및 SHAP 분석 코드
│   ├── optimization_updated.ipynb             # 입지 최적화 구현 코드
│   ├── str.py                                 # 의사결정 대시보드 구현 코드
├── README.md                      # 프로젝트 설명
├── [SATIMA] 지역별 사교육 현황 분석과 학습자원 최적화_SHAP 기반 인사이트와 입지 최적화 모델 적용.pdf # 프로젝트 발표 자료
```

## 🎯 프로젝트 과정 

### **1️⃣ Early Phase Design**

- **Objective Tree**

  <img width="951" height="460" alt="image" src="https://github.com/user-attachments/assets/5facfa23-5d26-4d0c-aca0-37bb9c053b97" />

- **Function Analysis**

  <img width="901" height="449" alt="image" src="https://github.com/user-attachments/assets/3b9d45e6-2cc6-48f6-8996-20f375b51959" />

- **Performance Specification**

  <img width="905" height="437" alt="image" src="https://github.com/user-attachments/assets/153c2f9f-2b59-4c5b-8b76-9c4c8d75e962" />

- **House of Quality**

  <img width="344" height="478" alt="image" src="https://github.com/user-attachments/assets/068c8238-8057-47ce-9871-76f1982e3b6e" />

- **Morphological Chart**

  <img width="880" height="468" alt="image" src="https://github.com/user-attachments/assets/96fe09e4-59af-4f2c-93ed-ea2e52c40d8e" />

- **Evaluating Alternatives**

  <img width="560" height="321" alt="image" src="https://github.com/user-attachments/assets/c3ef2ff3-28a3-437b-afd8-72e473178588" />

### **2️⃣ CAD Design과 Assembly**
- **설계 시 참고한 자료**
  - **iphone 16 plus 설계 도면**
    
    <img width="323" height="223" alt="image" src="https://github.com/user-attachments/assets/1491f8f4-d7f9-410f-83f6-c95f816a0ee7" />
    
  - **현미경용 고리형 UV 조명 치수**
    - https://ko.diyfixtool.com/products/56-led-purple-uv-light-brightness-adjustable-microscope-ring-lamp
    - 외경: 93mm
    - 내경: 60mm
    - 높이: 15mm
  - **헤일로글로우 자석 휴대폰 조명**
    - https://kraftgeek.com/ko-kr/products/magnetic-ring-light
    - 외경: 57mm
    - 내경: 35mm
    - 높이: 15mm
  - **UV LED 구동용 내장 배터리**
    - https://www.lithium-polymer-batteries.com/3-7vstandard-rechargeable-lithium-polymer-batteries-600mah/
    - 용량: 650mAh
    - 길이: 28mm
    - 폭: 32mm
    - 두께:6.6mm
    -  전압: 3.7V
- **CAD Design**
  - **폰케이스**
    
    <img width="446" height="197" alt="image" src="https://github.com/user-attachments/assets/3fe5d750-d65d-4f7c-9c83-911a050bc103" />

    <img width="442" height="199" alt="image" src="https://github.com/user-attachments/assets/f1eb6c33-9f4a-4022-bad7-beff660eaa4d" />

    <img width="460" height="188" alt="image" src="https://github.com/user-attachments/assets/2b782525-2861-4cf2-a000-38389d31b75a" />

    <img width="440" height="191" alt="image" src="https://github.com/user-attachments/assets/58a27caa-826a-44d2-a1f3-f0b6dc47b18a" />

    <img width="461" height="185" alt="image" src="https://github.com/user-attachments/assets/769caca7-6a4a-4280-9468-b7185a840140" />

    <img width="441" height="218" alt="image" src="https://github.com/user-attachments/assets/5148240c-ad16-48f1-aa15-5bb0e22431ac" />

    <img width="460" height="183" alt="image" src="https://github.com/user-attachments/assets/69d6f392-225c-45f7-b793-5591e78faaa1" />
    
  - **UV-LED 조명**
    
    <img width="444" height="208" alt="image" src="https://github.com/user-attachments/assets/40643f9e-9ccc-4ffc-9af9-27324e0fdb3d" />

  - **Battery cover and 고정용 십자 기둥**

    <img width="459" height="203" alt="image" src="https://github.com/user-attachments/assets/347a77dd-58e2-4e85-bd8f-3a2b24bfd0da" />

- **Assembly**
  - **UV-LED**

     <img width="444" height="217" alt="image" src="https://github.com/user-attachments/assets/8640fc15-b466-48fe-8e11-2d023cc346fc" />

  - **Phone case + Battery cover**

    <img width="461" height="233" alt="image" src="https://github.com/user-attachments/assets/03f3a240-e172-401d-ac21-c4a99c021c0e" />

  - **Phone case + UV-LED +Fixed square pillar**
  
    <img width="460" height="222" alt="image" src="https://github.com/user-attachments/assets/d2c3b4cc-9c89-4c1e-a666-7a70abe9087b" />

### **3️⃣ 3D printing** 
- **사용 시나리오**
  - **야간 촬영 상황에서의 전면 LED 사용**
    
    <img width="145" height="192" alt="image" src="https://github.com/user-attachments/assets/f118c4ff-d3f2-49f6-8cde-023ca36ee994" />

  - **UV LED를 사용하여 휴대폰 소독**
    
    <img width="136" height="190" alt="image" src="https://github.com/user-attachments/assets/a9eec92c-ed3c-47e3-88df-98ceee0585c4" />

  - **영상 시청을 위한 거치대**
    
    <img width="140" height="184" alt="image" src="https://github.com/user-attachments/assets/289bfa8d-4a2b-4cfa-86c3-5b9139e9904e" />

### **4️⃣ Generative AI를 활용하여 만든 디자인과 비교**
- **모델 생성 과정**
  - ChatGPT를 활용하여 프롬프트 작성 및 개선
  - 개선한 프롬프트를 Meshy AI에 입력하여 3D 모델 생성 반복
- **비교 결과**

   <img width="311" height="217" alt="image" src="https://github.com/user-attachments/assets/3e2516b7-85c6-4b0f-9801-480e9975094d" />

