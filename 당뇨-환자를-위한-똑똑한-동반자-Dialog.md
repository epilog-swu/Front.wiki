## 개발배경 및 목적
### 개발배경
1-1. 고령화와 당뇨 환자 증가, 보호자 인력 부족 문제
현대 사회에서 고령화로 인해 당뇨병 환자의 수가 급격히 증가하고 있으며, 특히 이 현상이  65세 이상의 인구에서 두드러지게 나타나고 있습니다. 고령층은 낙상 및 추락 사고에 더 취약하며, 사고는 주로 가정 내에서 발생합니다. 그 중에서도 당뇨 환자의 경우 혈중 포도당 농도가 높아 상처가 쉽게 회복되지 않고, 괴사할 위험도 높기 때문에 낙상 사고가 방치 되면 더 큰 위험을 초래할 수 있습니다. 

이렇듯 고령층 인구의 증가하고있지만, 이들을 24시간 내내 돌볼 수 있는 보호자 수는 오히려 부족해지고 있습니다. 따라서 보호자가 환자를 직접 돌보지 못하는 상황에서도 환자의 상태를 파악하고 조치할 수 있는 시스템이 필요합니다.

1-2. 기존 낙상 감지 서비스의 실효성 문제
현재 시중에는 낙상 사고를 대비한 기술이 쓰이고 있지만, 기술적 한계가 있습니다. 예를 들어 S사 낙상 감지 기능은 오작동으로 인해 실효성이 떨어지고 있습니다. 아래의 그래프를 보면, S사 스마트워치 낙상 감지 기능의 오작동으로 인해 119 긴급 신고가 접수된 사례는 2020년 29건에서 2023년 295건으로 증가했습니다. 

![낙상감지오작동미출동](https://github.com/user-attachments/assets/d9fa0179-41a8-4f26-ba62-47bfd1598001)

S사 공식 홈에서 설명하고 있는 기존 스마트워치의 낙상 감지 알고리즘은 충격과 고도 차이를 이용하고 있습니다. 이런 알고리즘은 머리를 만졌다가 팔을 내려놓는 등의 미세한 일상 동작으로도 낙상이 감지될 수 있습니다. 

따라서 기존 낙상 감지 알고리즘이 해결하지 못한 오작동 문제를 개선하고, 더 높은 정확도를 가진 낙상 감지 기술을 개발하는 것이 필요합니다.

1-3. 기존 모바일 당뇨 일지 서비스의 한계와 보호자 모니터링의 필요성
당뇨 환자들에게 규칙적인 당뇨 일지 작성을 통한 생활 습관 개선은 매우 중요합니다. 이런 이유로 당뇨 일지 기능을 제공하는 애플리케이션은 많지만, 스마트 기기에 익숙치 않은 고령층의 경우 당뇨 일지 작성 자체를 어려워 하거나, 잊어버리는 경우가 많습니다. 그래서 기존 당뇨 애플리케이션은 환자에게 꾸준한 일지 작성을 독려하기 위해서 알림 서비스를 제공하고 있습니다. 

그러나 이러한 기능만으로는 문제의 근본적인 원인을 해결할 수 없습니다. 고령층이 스마트폰을 일상 생활 중 단 한 순간도 빠지지 않고 소지하는 경우는 거의 없으며, 알림이 왔다고 해서 곧바로 당뇨 일지를 작성하는 것도 아니기 때문입니다.

이러한 문제를 해결하기 위해서는 환자가 일지를 놓치지 않고 작성할 수 있도록 돕는 것뿐만 아니라, 가족이나 보호자가 환자의 건강 상태를 함께 모니터링하고 관리할 수 있는 시스템이 필요합니다. 


### 목적
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-60cfab60-7fff-b916-7c32-40fd81517a2b"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2-1. 오작동률 낮춘 낙상 감지와 후속 조치</span></p><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">기존 스마트워치의 낙상 감지 오작동률을 개선하기 위해서 가속도 및 각속도 센서 기반의 1차 낙상 감지 알고리즘과 AI 기반의 2차 낙상 감지 알고리즘을 도입했습니다. 두 차례의 낙상 감지 알고리즘을 통해 오작동률을 낮추고, 높은 정확도로 낙상을 감지하고자 합니다.</span></p><br /><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:10pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">더불어, 신속한 후속 조치 시스템을 설계하여 보호자가 환자를 돌보지 못하는 상황에서도 긴급 상황을 판단하고 신속하게 후속 조치할 수 있게 하고자 합니다. 이를 위해 낙상 감지 시 보호자에게 긴급 상황 SMS 연락을 보내고 사고 기록을 자동으로 문서화하는 기능을 제공합니다.&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
  | S사 낙상 감지 알고리즘 | Dialog 낙상 감지 알고리즘
-- | -- | --
1차 | 충격+고도차이+움직임 없음 | 가속도 SVM, 각속도 SVM, 3축 각도 임계값 검사
2차 | 없음 | LSTM 네트워크 딥러닝 모델

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2-2. 스마트워치와 스마트폰 연동을 통한 환자와 보호자의 상호작용</span><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">환자와 보호자의 양방향 관리 시스템을 도입하고, 스마트워치를 사용하여 알림을 받을 기기를 일상 생활 중 놓치지 않고 항상 소지할 수 있도록 했습니다. 이를 통해 기존의 당뇨 일지 서비스가 갖고 있던 실효성 문제를 해결하고자 했습니다.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">먼저, 스마트워치와 스마트폰 양방향 입력 및 조회가 가능하기 때문에 보호자도 환자의 기록을 실시간으로 검토할 수 있습니다. 환자가 기록하지 못한 부분을 보호자가 대신 기록하거나, 환자에게 기록할 것을 장려할 수 있습니다. 이를 통해 꾸준하게 작성된 당뇨 일지는 병원에 제출하여 실제 진료시에 이용할 수 있도록 PDF로 변환하는 기능을 제공합니다.</span></p><br /><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">다음으로, 보호자는 환자의 규칙적인 식사와 복약, 혈당 체크를 위해 스마트폰에서 알림을 미리 설정할 수 있습니다. 알림 시간이 되면 스마트워치를 착용한 환자가 햅틱 알림을 받습니다. 웨어러블 디바이스의 장점을 살려, 시각이나 청각이 저하된 고령층 환자들도 촉각을 통해 알림을 확실하게 인지할 수 있도록 했습니다.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.2;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:9pt;font-family:'Nanum Gothic',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">시간을 미리 설정하는 것뿐만 아니라 실시간으로 알림을 보내는 기능을 통해 환자가 즉각적으로 놓쳤던 행동을 취하도록 유도했습니다. 예를 들어, 환자가 복약 시간을 놓친 경우, 모바일 애플리케이션의 복약 관리 페이지에서 워치에 알림보내기 버튼이 활성화됩니다. 보호자는 이 버튼을 통해 스마트워치에 실시간으로 알림을 보낼 수 있습니다. </span></p></b><br class="Apple-interchange-newline">

## 개발환경
### 언어
> Java (Spring Boot): 백엔드 API 개발 및 서버 로직 구현 <br/>
> Kotlin (Android): 안드로이드 애플리케이션 개발 <br/>
> Python (TensorFlow): 낙상감지 AI 모델 개발 <br/>
> SQL: 데이터베이스 관리 및 쿼리 작성 <br/>

### 시스템 및 인프라
> AWS (Elastic Beanstalk, Lambda, RDS, VPC 등): 클라우드 서버 및 인프라 운영 <br/>
> MySQL: 관계형 데이터베이스 관리 <br/>
> Firebase: 클라우드 메시징 서비스 <br/>
> Git/GitHub: 소스 코드 버전 관리 및 협업 <br/>
 
### 애플리케이션
> 워치 애플리케이션: 낙상 감지 모니터링 및 환자 혈당 관리 기능 제공 <br/>
> 모바일 애플리케이션: 환자 혈당 관리 기능 제공 <br/>

## 시스템 구성 및 아키텍처
### 서버 AWS 인프라
<img src ="https://github.com/user-attachments/assets/6f2f5b6e-866e-48da-bbf7-98760e15758a" width="500px" alert="네트워크아키텍처" />

### AI 인터페이스 인프라
<img src="https://github.com/user-attachments/assets/836954a5-3bcf-4e73-a7c8-bbbda7a31b94" width="500px" alert="lambda" />

### 앱 아키텍처
<img src="https://github.com/user-attachments/assets/c7d21946-5bf9-4d60-9a76-da22a085b657" width="500px" alert="앱 아키텍처" />

## 기대효과 및 활용분야
### 기대효과
1-1. 신속한 낙상 감지를 통한 후속 대처

감각신경 저하로 인해 부상을 빠르게 인지하기 어려운 당뇨 환자를 대신하여, 보호자에게 신속하게 낙상 사고를 알립니다.
또한, 낙상 사고 기록을 자동으로 저장하여 사고 발생 시간과 위치를 즉시 파악할 수 있습니다.

1-2. 당뇨 환자의 자기주도적인 혈당 관리를 통한 생활습관 개선

스마트워치의 햅틱 인터페이스를 통해 환자에게 식사 시간과 복약 시간을 알려줍니다.
또한, 식사 전후 2시간에 혈당 측정 알림을 보내서 환자가 스스로 건강한 생활습관을 유지할 수 있도록 돕습니다.

### 활용분야
2-1. 개인 및 기업 대상 API 제공

낙상 감지 API를 외부에 제공하여 개인이나 기업이 이를 활용할 수 있도록 지원합니다.

2-2. 병원 및 지자체와의 협력을 통한 환자 건강기록 공유 서비스 제공

병원 및 지자체와 협력하여 환자의 건강 기록을 공유하는 서비스를 제공합니다.