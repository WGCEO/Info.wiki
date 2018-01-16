# 시작하며

리액티브 프로그래밍에서 어플리케이션을 설계하려면 어떻게 하면 좋을까요?  
할수있는한 직관적으로 이해할수 있도록 비쥬얼화해서 해설 합니다.  

지금까지 RXSwift에 대해서 이하의 기사를 써왔습니다.

1. 옵저버 패턴에서 시작 하는 RxSwift 입문
2. RxSwift입문(2) 비동기처리를 해보자
3. RxSwift를 깊게 이해 하기
4. RxSwift 기능 카탈로그

우선은 기존의 이벤트 통지의 방법을 대체 하던지 비동기처리를 사용한다던지  
“즉시 쓸수있는 편리한 도구”로서 RxSwift를 사용할수 있는 것을 지침으로 해설 하고 있습니다.

그때문에 “리액티브 프로그래밍이란?’ 이라던가 “함수형” 으로서의 측면 이라던가  
오브젝트 지향 프로그래머 로서 문턱이 높다고 느껴지는 단어나  셜명은 피해 왔습니다.

개념보다도 우선 라이브러로서 사용하여 핀숙해지는 편이 개념도 이해 하기 쉽다고 생각했기 떄문입니다.  
RxSwift는 단순한 기존기술 을 대체하는 라이브러리로서 사용해도 충분히 편리하고 강력하다고 느낀점도 있습니다.

그리 말하고 봐도 Rx는 리액티브 프로그래밍 이라는 새로운 패러다임을 실현 하는 목적을 가지고 등장했기 때문에  
그것을 아는것으로 코드나 설계를 다른 시점으로 바라볼수 있다고 생각합니다.

이제부터는 철저하게 리액티브 프로그래밍에서 시스템을 구축하는 방법을 설명 해 나갑니다.

설명에는 RxSwift를 사용합니다.  Rx 라던가 말해두고는 특정언어에 의지하게 되서 죄송합니다.

### 새로운 프로그래밍 패러다임을 배운다.


지금까지와 전혀 다른 프로그램 패러다임을 배우는것은 어렵습니다.  
 “다음은 함수형 프로그램이 온다”  
라는 말에 이미 학습한 사람도 있을거라고 생각 합니다만  
“그래서? 지금 만들고있는 시스템을 어떻게 해서 설계 해?”라는 생각이 들지 않습니까?

새로운 개념 을 이해하려면.

* 이미지로 파악한다
* 이미 친숙한 것에 비유한다
* 이미 익숙한 것과 대치 한다.
* 구체적인 예

이런 것들이 개념 이해의 핵심입니다. 이것들을 의식 하면서  설명 하도록 하겠습니다.

Rx의 각 Operator 동작은 마블 다이어그램 으로 비쥬얼 화 하는것으로 이해 하기 쉽게 되어있습니다.
여기서는 어플리케이션 전체의 설계라는 매크로 관점으로  리액티브 프로그래밍을 비쥬얼 화 하는 방법을 생각 해 보겠습니다.


리액티브 프로그래밍이란? 

리액티브는 변화에 반응하다 라는 의미 입니다. 흔히 보는 설명은 이렇습니다. 

```swift 
var a = 1
let b = a + 1
a = 2
print("b = \(b)")
‘’’

이 코드의 결과는 어떻게 표시 될까요?
```swift 
b = 2
```  
겠죠. 하지만 조금 기다려주세요. 그야 빠르게 형태에 익숙해져가는건 당연 합니다만 
수학적으로 생각해보면 b = a + 1 인데 a = 2 가 되어도 
b = 2 그데로 인것이 이상하지 않습니까?

그럼 이렇게 해보면 어떻게 될까요?

```swift
let a = BehaviorSubject(value: 1)  // a = 1
let b = a.map { $0 + 1 }  // b = a + 1
b.subscribeNext { print("b = \($0)") }
a.onNext(2)  // a = 2
```
아래 처럼 결과가 나옵니다.

```swift
b = 2
b = 3
````

b = a + 1 이니까 a가 2가 되면 b는 3이 되야 할텐데? 라는 개념이 리액티브 프로그래밍 입니다.

이건 굉장히 '선언적' 이라고 생각되지 않습니까? "B 는 즉 a + 1" 이라고 선언 하고 있는 셈 입니다.  
a가 어떻게 변하더라도 항상 b는 a + 1 입니다.

다른 자주 보이는 설명은 엑셀의 셀입니다. 다른 셀을 참조 하는 식을 입력 해두면  
참조되는 셀이 변화 했을때 즉시 반영됩니다.

![alt text](https://camo.qiitausercontent.com/99c9bd25534642a356fbdd6defdbe5ae1709272c/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f65623764306161312d393830302d326133362d313465302d3832343463303665366436352e706e67)  
![alt text](https://camo.qiitausercontent.com/846fa1a3171070760f9870fe32ea988ce3965700/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f39643862623438662d366563362d653533362d613462362d3937636437663262366561302e706e67)

이 처럼 변화에 즉시 반응 하기 위해서는 요는 값에 변화가 일어나면 통지 를 받아서   
즉시 반영 하면 된다 라는 겁니다.  
옵서버 패턴을 사용하면 실현 가능합니다. Rx를 사용하면 그부분을 매우 간결하게 표현 할수 있습니다.

Rx에서 개발시의 표현은 확실하게 '선언적' 입니다.  
클래스간의 데이터 교환도 옵서버 패턴에서 변화를 통지 받도록 하면  좋을 겁니다.  
하지만 시스템 전체의 설계는 이미지 되십니까?

그리하여? 지금 만들고있는 시스템은 어떻게 해서 설계 하죠?


# LabView

Rx 를 배우고 학생 시절에 연구실에서 조금 건드려 봤던 LabView가 생각 났습니다.  
어라? 이거 LabView랑 비슷하지 않아? 라고 말이죠

LabView는 조금 충격적인 프로그래밍 환경입니다. 텍스트로 프로그램을 짜지 않습니다.  
비쥬얼한 프로그래밍을 행하는 그래피컬 언어입니다.

* 교육판 레고 마인드스톰 전용 "LabView"  
* LabView - 류즈  
* LabView 프로그래밍 메모 (배열의 취급이나 루프의 처리 기술 방법)
* Google 화상 검색에서 LabView를 검색  
(다만 가장 뒤죽박죽인 프로그램은 "초심자가 저지르기 쉬운 미스의 예)

Rx에서 설계를 비쥬얼화 하는것은 LabView를 흉내내면 좋지 않을까? 왜냐하면 그래픽 언어 고 말이죠.

LabView는 이름데로 원래는 연구실에서 계측기기를 제어하는 GUI 프로그램을 작성하는 목적으로 개발 되었습니다.  
PC 화면에서 버튼이나 설정입력 텍스트 박스 라던가 계측 데이터를 표시하는 그래프 같은것을 배치 할수 있습니다.  
이런 GUI에서 데이터의 흐름과 계측기기의 데이터의 흐름에 처리를 적용하여  
걔측기기와 GUI간의 입력을 연결합니다.

스마트폰 어플리케이션 에서는 "네트워크 통신", "데이터베이스 액세스"  
같은 외부 환경과의 데이터 통신으로 대체 될수 있겠습니다.

데이터가 흐르는 배선에 대해서 처리를 적용 하여 연결 한다...라니 이거 Rx 바로 그거라고 생각되지 않습니까?  
데이터가 흐르는 배선이 Observable이고 거기에 처리를 적용하는것이 operator입니다.

그럴듯한 분위기를 느껴 보기 위해서 간단한 그림을 그러 보았습니다. 하드웨어 구성은 아래와 같습니다.  
온도 센서가 붙어있는 마이크로 컨트롤러 보드가 있고 컴퓨터에서 제어 할수 있도록 되어있습니다.

![alt text](https://camo.qiitausercontent.com/3f460e9fd284145ef3dae72aef91cc68eaa25330/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f34323863623033612d646534372d303530332d646464342d3136376234633736303139342e706e67)

그리고 이 아래쪽 그림이 어플리케이션 입니다. 위쪽이 GUI 디자인이고 아래쪽이 프로그램입니다.  
프로그램 부분은 데이터 플로우에 처리를 적용하여 접속 해 나가는 형태가 되어있습니다.  
빨간 단자가 출력 파란 단자가 입력을 표시 합니다. 프로그램 부분은 Rx라고 생각 해보죠.

![alt text](https://camo.qiitausercontent.com/5e6abcc2b1fcc60e9beab1603a15aa7a329813e5/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f32306665363832322d373664362d353339302d303430382d6332353264326335343762312e706e67)


버튼이 눌릴때마다 tap 이벤트가 흐르고 running (BehaviorSubjuect)의 최종치를 토글 한것을  
running으로 onNext 합니다. running의 값을 filter 해서 true 라면   
마이크로 컨트롤러 보드 분기의 start로 false라면 stop에 이벤트를 통지합니다


running에서 흘러오는 값을 map으로 문자열을 변환해서 버튼의 타이틀로 설정합니다.  
true인가 false인가에 의해서 "정지"나 "개시"로 변합니다.

마이크로 컨트롤러 보드 에서는 온도 센서 출력전압이 흘러옵니다.  
이 전압치는 map에서 섭씨로 변환해서 라벨의 텍스트(문자열)과 그래프의 최신값(수치)로 통지 합니다.

위의 그림은 파워 포인트로 작성 했습니다만 이하는 좀더 실개발을 의식한 그림을 UMLet을  
사용하여 작성 해보았습니다. MVP(MVVM) 패턴을 첨가하여 화면에 표시하는 내용의 관리는  
Presenter 로서 비지니스 로직 층 부터 분리 하고 있습니다.

![alt text](https://camo.qiitausercontent.com/4f06cfdc05bbf850d4f797d35b097b91b21056a9/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f32373332373936642d626461332d383666632d306332332d3861326131326436363630652e706e67)


## 데이터 플로우 프로그래밍

LabView는 데이터 플로우 프로그래밍 언어의 일종이라고 합니다.

[데이터 플로우 프로그래밍 - WikiPedia](링크넣어야함)에는 무언가 어려울것 같은 것들이 적혀있습니다.  
포인트만 짚어 보자면 이렇습니다.

> 종래의 프로그램은 일련의 명령문으로 작성 되 있지만
> 데이터 플로우 프로그램은 작업라인에 노동자가 늘어서 있는것 같은 모양새로
> 각 노동자는 재료가 도착 한 즉시 할당된 작업을 개시한다.
> 데이터 플로우 언어가 본질적으로 병렬 적 이라는것은 이때문이다.
> 각 처리/조작에는 보존 해야할 은폐된 상태를 가지지 않으며 어떤 처리/조작도 동시에 실행 가능해야 한다.

말로 설명 하기에는 알기 힘들지만 비쥬얼로 알기 쉽게 그림으로 바꾸어 설명 해 나가겠습니다.

### 작업 라인의 이미지

마블 다이어그램을 보면 이해 하실거라고 생각합니다. 좀더 벨트 컨베이어 같은 느낌으로 보면  
예를들면 zip의 이미지는 아래와 같습니다. Observable이 이벤트를 흐르는 벨트 컨에비어고  
operator 가 작업원 (영어의 의미로 말그대로 입니다)라고 생각하시면 됩니다.

![alt text](https://camo.qiitausercontent.com/290583f60fe2b501fafb25940693bd2dfd499fb2/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f32643531636666342d356164302d323439372d336363642d6336646234656534303139302e706e67)

소프트웨어가 현실 세계와 다른 점은 복제가 용이 하다는 점입니다. 라인을 분기 시킬 수 있습니다.

![alt text](https://camo.qiitausercontent.com/e53e727b149fba04c26ca282071f3c63b27dc49a/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f38653533643132622d313131622d326462382d316336312d3836366536313065613762342e706e67)


```swift
// 그저 같은 Obserbable을 사용할뿐으로 간단히 분기할수있다.
let start = running.filter { $0 }
let stop = running.filter { !$0 }
```

### 병렬처리가 용이

데이터 플로우 프로그래밍의 이점에 병렬처리가 용이 하다는 점이 있습니다.  
비주얼로 두고 보면 알기 쉽습니다. 아까의 온도측정 프로그램의 데이터플로우 그림에서  
평행으로 흘렀던 배선 데이터 처리는 별렬 처리 가능한것이 일목요연 합니다.

또 같은 배선에서의 처리라도 각 오퍼레이터의 처리는 병렬 실행 할수 있습니다.

> 작업라인에서 노동자가 늘어 서 있는 것 같은 것으로
> 각 노동자는 재료가 도착 한 즉시 할당 된 작업을 개시한다.

노동자 란 Rx에서는 오퍼레이터 입니다.  
공장의 벨트 컨베이어에서 일하는 각 노동자는 각각 병렬로 작업 하고 있지 않습니까?

![alt text](https://camo.qiitausercontent.com/1ba3ced22ce0a8ded9d2ea69d5d63d146bb8fab7/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f39393438616632352d313363632d366662642d303338382d3338343637646532353732372e706e67)

각 노동자가 같은 도구를 공유 하면 그 부분에서 순서 대기가 발생 하게 됩니다.  
"이용중" 카드 라던가 대기줄 리스트 라던가 준비 하여 관리 하지않으면 안됩니다.  
각 노동자가 서로 독립적으로 작업 할수있도록 해두면 배타제어 같은 귀찮은  
부분을 생각하지 않고 병렬적으로 해낼수 있습니다.  
(즉 각 오퍼레이터 의 처리를 참조투과로(Referential transparency) 부작용이 없도록 하면  
좋습니다만 이것들에 관해서는 나중에 다른 게시물로 설명할 예정입니다)

역주(kay):  
참조투과성 이란    
계산기 언어의 개념의 일종이다. 어떤 식이 참조투과 라면 그 식을 그 식의 값으로 치환해도  
프로그램의 작동이 바뀌지 않는다.  
(바꿔 말하면 같은 입력에 대하여 같은 작용과 같은 출력을 가진 프로그램이 된다) 라는것을 말한다.

> 각 처리/조작 은 보존 해야할 은폐 된 상태를 가지지 못하며 어떤 처리/조작도 동시에 실행 가능 해야 한다.

라는 것은 이런 것을 말하는 겁니다.

Rx에서는 스케쥴러를 사용하여 각 오퍼레이터의 평행처리를 용이하게 작성할수 있습니다.

```swift
let newObservable = observable
  .observeOn(scheduler1)
  .map(parse)
  .observeOn(scheduler2)
  .filter(valid)
  .observeOn(MainScheduler.instance)
  .shareReplayLatestWhileConnected()
```

다만 병렬처리에는 오버 헤드가 걸립니다.  
작은 처리를 세세히 병렬처리 하면 역으로 퍼포먼스가 떨어지는 것에 요주의 해야 합니다.  
"병렬처리가 용이" 하지만 "어디를 어떤 단위로 병렬 처리 해야하나"의 판단은 간단하지는 않습니다.

## 리액티브 프로그래밍 과는 뭐가 다르지?

데이터 플로우 프로그래밍과 리액티브 프로그래밍은 관점이 다를 뿐이지 본질적으로는 같은것이라고 생각합니다.

저의 감각으로는 설계 시에는 데이터 플로우 프로그래밍 으로 서의 관점이 설계 하기 쉽고  
실 개발 시 에는 데이터 플로우 로서도 생각하면서 리액티브 프로그래밍으로서의 관점으로 "xx란 yy다"  
라는 정의를 선언적으로 프로그래밍 하고 있다는 감각도 있다 라는 느낌입니다.


## 오브젝트 지향 클래스 분할 수법을 이용

시스템을 분할 하는 단위로서 오브젝트 지향 클래스 분할 수법 을 그대로 이용할수 있습니다.  
Rx 자체가 오브젝트 지향 언어 용의 라이브러리 이기도 하고 즉 옵서버 패턴이기 때문입니다.

오브젝트 지향 프로그래머에게 "함수형 프로그래밍으로 시스템 설계해라' 라고 물어 본다 한들    
어떻게 해야 할지 모르겠다는 대답이 돌아올지도 모릅니다만 Rx 설계에서 그런 걱정은 필요 없습니다.  
Rx는 스타일만 이 함수형 일 뿐이라고 생각합니다. 설계는 지금까지와 같은 사고 방식으로 수행 가능합니다.

리액티브 프로그래밍에서 설계시에 의식 해야할 중요한 포인트는  
**필요한 때에 데이터를 취득 하러 가는것이 아니라 언제나 변화를 통지 받는다.** 라는것입니다.

이하는 전형적인 오브젝트 지향 설계 입니다. 의존을 단방향으로 설정하기 위해서 delegate 를 사용하여  
이벤트를 통지 하고 있습니다. 값 변화는 delegate에서 통지 됩니다만 초기 값만은 프로퍼티 값을 읽어냅니다.

![alt text](https://camo.qiitausercontent.com/9bc48b4b8c059a3bf0d1ee087021256c2b6b161b/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f35333034303630362d666363642d366134342d343664622d3835623466626332636362372e706e67)

프로퍼티를 Obserbable로 바꾸고 Delegate를 대체하면 아래와 같이 됩니다.

![alt text](https://camo.qiitausercontent.com/b382121e3be747cf48683da362aafc9d5f9af18b/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f65316564633639652d616637622d373266332d626163342d6134346234333563366331302e706e67)

이 예에서는 모든 메서드는 리턴 값이 없습니다만 혹시 리턴값이 있는 메서드가 있다면

* 인스턴스 메서드 호출 결과 출력은 프로퍼티의 Observable로 통지  
* Delegate 메서드의 리턴 값은 인스턴스 메서드 호출로 변경  

위와 같이 메서드의 리턴 값을 없애 나갑니다. 상단의 출력 하단의 입력은 확실히 알수있도록 해둡시다.

심플하게 되었습니다. BehaviorSubject를 사용하면 초기값도 subscribe시에 통지 받을수 있습니다.  
이것만으로도 충분히 Rx를 도입하는 메리트가 있습니다. 더욱이 input 메서드 호출을 Observable 을  
통해서 통지 받음으로 인해 아래와 같이 메서드가 없어집니다.

역주(kay) buttonTap , toggleRunning 메서드가 Observable로 변경 되면서 메소드로 따로 빠질 이유가 사라짐.

![alt text](https://camo.qiitausercontent.com/addcd03b3f8acda32a75ce6be6bee0bda54f4929/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f66396136363138642d373439392d383364332d316331382d6166643833343161666435662e706e67)


이렇게 한다면 입출력이 섞여서 알기 어렵기 때문에 UML 사양을 무시해도 좋다면 상단에 출력 하단에  
입력을 써 보는 쪽이 알아보기 쉽습니다.

![alt text](https://camo.qiitausercontent.com/e159b8365353bcc0b5ebda9f182230c9b7123756/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f38656230363162312d353439632d633937382d343464322d3933383837373237633834612e706e67)

오브젝트 지향에서 적절히 클래스 분할이 가능하다면 곤란할일이 없다고 생각합니다.  
다만 클래스 내부의 개발방법은 절차형 프로그래밍 과는 전혀 다른 방향이 됩니다.

* 코드로 해보자

여기까지 비쥬얼화 하여 설명 해왔습니다만 여기서는 구체적으로 코드로 표현 해보겠습니다.  
동작 확인 되지 않은 버그가 있을지도 모르지만 어디까지나 이런 이미지 라는 느낌으로.

Swinject 를 사용하여 DI 하는 것을 상정합니다. 이 예에서는 더미(mock)로 바꾸어 유닛테스트  
하는것은 불가능합니다. 여기에 대해서는 나중에 설명합니다.

```swift

import Swinject

// DI설정
extension SwinjectStoryboard {
  class func setup() {
    let container = defaultContainer

    container.register(Board.self) { _ in
      Board()
    }.inObjectScope(.Container) // Singleton

    container.register(Thermometer.self) { r in
      Thermometer(board: r.resolve(Board.self)!)
    }.inObjectScope(.Container) // Singleton

    container.register(Presenter.self) { r in
      Presenter(thermometer: r.resolve(Thermometer.self)!)
    }

    container.registerForStoryboard(ViewController.self) { r, c in
      c.presenter = r.resolve(Presenter.self)!
    }
  }
}
```

DI 중에 오브젝트 를 취득 할수 없었다면 그건 설정 미스에 의한 버그이므로 즉시 크래시 시켜야 할것입니다.  
때문에 ! 연산자를 사용하여 강제 언랩 시킵니다.

```swift
import UIKit
import RxSwift
import RxCocoa

final class ViewController: UIViewController {
  private let disposeBag = DisposeBag()

  var presenter: Presenter!

  @IBOutlet weak var startStopButton: UIButton!
  @IBOutlet weak var tempratureLabel: UILabel!
  @IBOutlet weak var graph: GraphView!

  override func viewDidLoad() {
    super.viewDidLoad()

    presenter.buttonTitle.bindTo(startStopButton.rx_title())
      .addDisposableTo(disposeBag)
    presenter.labelText.bindTo(tempratureLabel.rx_text)
      .addDisposableTo(disposeBag)
    presenter.graphValue.bindTo(graph.value)
      .addDisposableTo(disposeBag)

    startStopButton.rx_tap.bindTo(presenter.buttonTap)
      .addDisposableTo(disposeBag)
  }
}
```

프로퍼티 가 주입 되지 않는다면 설정 미스에 의한 버그입니다. 그러므로 ! 연산자를 부쳐서  
선언하여 nil체크를 생략 합니다. 만약 nil이라면 화면 로드시에 즉시 크래시 됩니다.

```swift
import RxSwift

final class Presenter {
  private let disposeBag = DisposeBag()

  let buttonTitle: Observable<String?>
  let labelText: Observable<String>
  let graphValue: Observable<Double>

  let buttonTap: AnyObserver<Void>

  init(thermometer: Thermometer) {
    buttonTitle = thermometer.running
      .map { $0 ? "停止" : "開始" }
      .observeOn(MainScheduler.instance)
      .shareReplayLatestWhileConnected()

    labelText = thermometer.temprature
      .map { String(format: "%.2f", $0) }
      .observeOn(MainScheduler.instance)
      .shareReplayLatestWhileConnected()

    graphValue = thermometer.temprature
      .observeOn(MainScheduler.instance)
      .shareReplayLatestWhileConnected()

    buttonTap = thermometer.toggleRunning
  }
}
```

Presenter와 ViewController 는 언제나 1:1 이므로 Cold - Hot 변환은 필요없다고 생각해도 좋다고 봅니다만  
일단 의리상 하고있습니다. ViewController로 이어지는 이벤트 통지는 여기서 모두 메인스레드에서 행합니다.

```swift
import RxSwift
import RxCocoa

private func convertToTemprature(voltage: Double) -> Double {
  // ...
}

final class Thermometer {
  private let disposeBag = DisposeBag()
  private let runningVar = Variable(false)
  private let toggleRunningSubject = PublishSubject<Void>()

  let running: Observable<Bool>
  let temprature: Observable<Double>

  let toggleRunning: AnyObserver<Void>

  init(board: Board) {
    running = runningVar.asObservable()
    toggleRunning = toggleRunningSubject.asObserver()

    temprature = board.voltage
      .map(convertToTemprature)
      .shareReplayLatestWhileConnected()

    toggleRunningSubject
      .withLatestFrom(running) { _, running in !running }
      .bindTo(runningVar)
      .addDisposableTo(disposeBag)

    running
      .filter { $0 }
      .map { _ in () }
      .bindTo(board.start)
      .addDisposableTo(disposeBag)

    running
      .skip(1)
      .filter { !$0 }
      .map { _ in () }
      .bindTo(board.stop)
      .addDisposableTo(disposeBag)
  }
}
```

그림에서는 쓰여있지 않습니다만 skip(1) 하고 있습니다. running은 subscribe 하면 현재 값을 흘려 보냅니다.  
초기치는 false 이므로 skip(1) 하지 않으면 stop을 호출 해버리고 맙니다.

bindTo 는 Observable에 값을 그대로 전달할뿐인 subscribe입니다.  
Rx 에서 일반적인것은 아닙니다. 그때문인가 RxSwift 본체가 아닌 RxCocoa에서 제공 되고있습니다.  
이것이 의미하는 점은 Presenter와 화면 부품의 바인드에 쓰이는것을 상정 하고 있다는 점이라고 
생각합니다 이름을 보더라도 말이죠.

하지만 Observable 과 Observer를 연결하는 편리 하니까 말이죠 그곳 외에도 사용 하고 싶습니다.  
아예 RxSwift 본체에 넣어 줬으면 좋겠습니다.

```swift
import RxSwift

final class Board {
  let voltage: Observable<Double>

  let start: AnyObserver<Void>
  let stop: AnyObserver<Void>

  // ...
}
```
Board 내용물응 생략합니다. 여기에 대해서는 나중에 설명합니다.

# 복수 인수 메서드를 변환 한다.

여기 예시에서는 메서드에 넘기는 인수가 없습니다 (즉 Void return). 넘기는 인수가 하나라면 좋지만  
복수가 되면 어떻게 Observer로 지정 할까요?

Java라면 클래스화 하여 가능 하겠죠. Swift의 경우 구조체나 튜플로 지정하는 방법이 생각됩니다.

```swift
struct DoSomethingArguments {
  let arg1: Int
  let arg2: String
}

final class Hoge {
  // ...

  let doSomething: AnyObserver<DoSomethingArguments>
  let startSomething: AnyObserver<(arg1: Int, arg2: String)>

  // ...
}
```

Swift의 경우 메서드의 변환 방법으로서는 튜플로 하는것이 자연스럽고 좋아 보입니다.

# 유닛테스트가 가능하도록 하자

일단 Object지향 다형성을 이용하여 대상 클래스가 사용하는 다른 클래스의 Mock up을 제공해야 하는데
그러기 위해서는 우선 override가 가능하도록 해야합니다.

앞의 예에서는 먼저 Class의 final을 제거해야 합니다. 또한 상수는 override를 할 수 없기 때문에 getter를 준비해야 합니다.
Swift라면 computed property사용하는 것이 좋겠습니다.

하지만 상속시키는 것도 모의 클래스를 만드는 것도 사실 귀찮지 않습니까?
그러면 이런 방법은 어떨까요?

```swift
import RxSwift

final class Board {
  static let initialVoltage = 0.0

  let voltage: Observable<Double>

  let start: AnyObserver<Void>
  let stop: AnyObserver<Void>

  // ...

#if TEST
  init(voltage: Observable<Double>, start: AnyObserver<Void>, stop: AnyObserver<Void>) {
    self.voltage = voltage
    self.start = start
    self.stop = stop
  }
#endif
}
```

이런 식으로 테스트 생성자를 제공합니다.
모든 인풋 (Observer)과 아웃풋 (Observable)을 외부에서 설정할 수 있습니다.
위의 예에서는 테스트 때만 컴파일 옵션에 TEST가 설정된다고 가정해 보았습니다.

테스트 할 때 이에 Subject를 건네 주면 아웃풋에 이벤트를 발생시킬 수도 있고
인풋에 발생한 이벤트를 모니터링 할 수도 있게 됩니다.

```swift
import XCTest
import RxSwift

class ThermometerTests: XCTestCase {
  let voltage = Variable(Board.initialVoltage)
  let start = PublishSubject<Void>()
  let stop = PublishSubject<Void>()

  lazy var boardMock: Board = { [unowned self] in
    return Board(voltage: self.voltage.asObservable(),
                 start: self.start.asObserver(), stop: self.stop.asObserver())
  }()

  var target: Thermometer!

  override func setUp() {
    super.setUp()
    voltage.value = Board.initialVoltage
    target = Thermometer(board: boardMock)
  }

  func testInitialRunningIsFalse() {
    var initialRunning = true
    target.running.subscribeNext {
      initialRunning = $0
    }.dispose()

    XCTAssertFalse(initialRunning)
  }

  func testStartWhenRunningTurnsIntoTrue() {
    var count = 0
    let disposable = start.subscribeNext {
      count += 1
    }
    target.toggleRunning.onNext(())
    disposable.dispose()

    XCTAssert(count == 1)
  }

  func testNotStartWhenRunningTurnsIntoFalse() {
    var count = 0
    let disposable = start.subscribeNext {
      count += 1
    }
    target.toggleRunning.onNext(())
    target.toggleRunning.onNext(())
    disposable.dispose()

    XCTAssert(count == 1)
  }

  func testRunningTurnsIntoTrue() {
    var running = false
    let disposable = target.running.subscribeNext {
      running = $0
    }
    target.toggleRunning.onNext(())
    disposable.dispose()

    XCTAssertTrue(running)
  }

  // ...
}
```

# 외부와의 데이터통신을 비동기화 처리하기

Board의 구현은 생략하고 있습니다 만, 여기는 USB 등의 외부 포트를 통해 통신을 할 것입니다.
이럴 경우엔 비동기 통신을 하는 것이 좋습니다. 좀 더 스마트폰 어플같은 느낌으로 인터넷을 통해 원격으로 온도측정한다고 생각해봅시다.

![](https://camo.qiitausercontent.com/9076bcb178952b116953e7cfe4eacacc3ff02941/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f35333830352f61643361383938312d363963372d393630632d396439642d6463613531303839383732312e706e67)

Board 안에 Server class를 구현해도 좋습니다만, 아예 Board를 Server로 재구현 해봅시다.
비동기 처리는 Observable로 처리하고자 합니다.

```swift
import RxSwift

final class Server {
  private let startUrl: NSURL
  private let stopUrl: NSURL
  private let voltageUrl: NSURL

  func start() -> Observable<Void> {
    return sendCommandToUrl(startUrl)
  }

  func stop() -> Observable<Void> {
    return sendCommandToUrl(stopUrl)
  }

  func getVoltage() -> Observable<Double> {
    return fetchJsonFromUrl(voltageUrl)
      .map(getVoltageFromJson)
  }

  init(baseUrl: String) {
    startUrl = NSURL(string: baseUrl + "start")!
    stopUrl = NSURL(string: baseUrl + "stop")!
    voltageUrl = NSURL(string: baseUrl + "voltage")!
  }
}

// ...
```

이런 식으로 비동기 처리를 할 Observable을 반환합니다. Thermometer는 이러한 비동기 처리를 수행하도록 수정합니다.
비동기 실행이 완료 될 때까지 버튼을 비활성화 할 수 있도록 starting, stopping property을 마련해 둡시다.
또한 버튼 타이틀은 서버 통신이 성공한 시점에서 변경 될 수 있도록 합시다.

```swift
final class Thermometer {
  private let startingVar = Variable(false)
  private let stoppingVar = Variable(false)

  // ...
  let starting: Observable<Bool>
  let stopping: Observable<Bool>

  init(server: Server) {
    starting = startingVar.asObservable()
    stopping = stoppingVar.asObservable()
    // ...

    toggleRunningSubject
      .withLatestFrom(running) { _, running in !running }
      .flatMapFirst { [startingVar, stoppingVar] newRunning -> Observable<Void> in
        let processing = newRunning ? startingVar : stoppingVar
        let function = newRunning ? server.start : server.stop
        return Observable.using({ () -> AnonymousDisposable in
            processing.value = true
            return AnonymousDisposable { processing.value = false }
          }, observableFactory: { _ in
            function()
          })
      }
      .subscribeNext { [runningVar] _ in
        let previousRunning = runningVar.value
        runningVar.value = !previousRunning
      }
      .addDisposableTo(disposeBag)

    // running = true の間は voltage を一定間隔で取得する
    // （実装は後で説明）
  }
}
```

toggleRunning 이벤트가 오면 Server의 start가 stop를 호출합니다.
그때에 using을 사용하여 처리가 완료 될 때까지 starting / stopping을 true로 설정해야 합니다.
처리 중에 버튼을 눌러도 무시하도록 flatMapFirst를 사용하여 비동기 처리를 수행하고 있습니다.
staring / stopping 중 하나가 true일때 버튼을 disable로 한다면 일어날 수 없지만,
여기에서 UI 구현을 하고 있지는 않기 때문에 넘어가겠습니다.

온도값을 가져오는 부분은 아래와 같습니다.

```swift
 static private let interval = 30.0
  private let intervalScheduler = ConcurrentDispatchQueueScheduler(globalConcurrentQueueQOS: .Default)
  // ...

  init(server: Server) {
    // ...

    temprature = Observable<Int>.interval(Thermometer.interval, scheduler: intervalScheduler)
      .withLatestFrom(running)
      .filter { running in running == true }
      .flatMapFirst { _ in server.getVoltage() }
      .map(convertToTemprature)
      .catchError { _ in Observable.empty() }
      .shareReplayLatestWhileConnected()
  }
```

temprature값의 변화가 일어나면 작업이 시작됩니다.
수많은 온도의 변화가 일어나더라도 실제로는 한개의 작업씩 진행을 시킵니다.
interval에서 일정한 간격으로 이벤트를 발생시켜 그 때 running이 true이면 서버에서 전압을 가져옵니다.
flatMapFirst를 사용하고 있기 때문에 이전 처리에 시간이 걸리는 경우는 다음 요청은 발행되지 않습니다.
그리고 얻은 전압을 온도로 변환합니다.

오류 처리는 단순히 Observable.empty()를 돌려주는 것으로 무마하고 있습니다.

이번에는 Server가 Observable을 반환하는 메서드를 제공하도록 했지만,
지금까지대로 Observable / Observer에서 교환하도록 놓고 내부에서 Observable을 생성하고 실행하도록 하는 디자인도 생각해 볼 수 있습니다.
즉, 비동기 처리 Observable을 실행하는 주체를 Thermometer와 Server 둘중에 무엇으로 할 것인가 입니다.

# 왜 입력을 Observer로 하는가?

RxSwfit의 RxExample에 보면 login화면 샘플이 있습니다. 이건 MVVM 패턴으로 되어 있으며, ViewController 가 ViewModel12에게 event를 통지하는데 있어 Observable을 전달하는 방법이 적혀있습니다.

이 문서에서는 Observable을 전달하는 방법이 아니라 Observer에 접속하는 방법으로 설명하겠습니다. 왜 그러냐면 Presenter Object의 파기와 구독해제 타이밍을 생각해보면 아실겁니다.

이 문서의 예를 보면 화면전환이 있습니다만 화면전환시 ViewController는 필요가 없을 시 파기되고 Presenter도 ViewController와 같이 파기 되버립니다.

아까의 예에서 Presenter가 Thermometer의 Observable을 전달하도록 했을 경우, subscribe 하는 것은 Thermometer가 되며 Presenter가 파기될 시, 해당 subscribe를 해제 하지 않으면 Observable이 파기되지 못합니다.

```swift
final class ViewController: UIViewController {
  // ...

  override func viewDidLoad() {
    // ...

    presenter.buttonTap = startStopButton.rx_tap
  }
}
```

```swift
final class Presenter {
  var buttonTap: Observable<Void>? {
    set {
      thermometer.toggleTap = newValue
    }
  }

  // ...
```

위 코드에서 thermometer.toggleTap 에게 전달되고 있는 것은 결국 startStopButton.rx.tap 이기에,
Thermometer가 toggleTap에게 건내주었던 Observable 의 구독을 헤제하지 않으면 startStopButton.rx_tap은 해제되지 못합니다.

「Observer Pattern에서 시작하는 RxSwfit입문」 에서 Variable은 자신이 release될때 onCompleted를 호출한다고 설명하였습니다.
구독해제하는 방법중 하나는, 이런식으로 onCompleted를 호출하는 것입니다.실제로 rx_tap은 button이 release될때 onCompleted를 호출하도록 되어 있습니다.
하지만 모든 Observable이 저런식으로 되어 있을 것이라고 말할 수 있을까요?

그리고 object 생성시 constructor에서 Observable을 전달 할 수 있다면 괜찮은데,
그렇지 못할땐 설정하기 전까지 nil인 것도 맘에 안듭니다.

RxExample에서는 ViewController와 ViewModel의 lifecycle이 같기 때문에 문제가 되지 않습니다.
lifecycle이 다른 class와 Observer 입력을 받은 경우 일때가 구독해제의 관리나 이해하는데에도 더 쉽습니다.

다만 Observer로 받는 경우의 단점은 그 실체가 되는 Subject를 준비해둬야 한다는 점입니다.
그렇다 한들 매번...

class간의 lifecycle이 일치하는가?
Object 해제시 소속된 Observable이 onCompleted를 호출하는가?

...중에서 뭘로 할까 생각하는거보다, 전부 하나의 구조로써 작동하는 편이 생각할 꺼리도 줄고 좋지 않습니까?

# 마치며

rx를 이용한 reactive programming 어플 설계에 대하여 date flow programming 를 활용하여 한번 시각화 해봤습니다.

또한 기존의 object지향의 class 분할을 이용하고 그것을 rx에 대응하도록 변환하는 방법도 알아보았습니다.

그리고 그것을 실제로 코드로 작성해보았습니다.

class 분할에 대해선 기존의 object 지향설계의 방법을 사용하는것이 가능했습니다만,class의 내부기능에 대해선 적용이 쉽지 않았습니다.
다음에는 object 지향적인 method의 기능이 rx의 operator와 어떤식으로 대응되고 있는지를 예를 들어 설명해보고자 합니다.

다음글「オブジェクト指向プログラミングからリアクティブプログラミングへ、そして関数型プログラミングとの関係」 으로 GO!

# 주석

1. 이것이 이 문서 내용의 상위 개념이며,이 문서는 그 예입니다. 이런 고차원적인 생각은 중요하다고 생각하며 보다 응용 범위도 넓습니다.

2. iOS 및 Android 개발이 가능한 그래픽 언어를 만들면 수요가 있을 것이다?
컴파일러 부분은 RxSwift과 RxJava를 사용한 코드로 변환하면 비교적 쉽게 달성 할 수 있을 것입니다. IDE 만드는 것이 힘들겠지만...

3. 일반적으로 마이크로 컨트롤러 보드를 통해 온도로 변환하도록 하겠지만 설명상으로 보자면 PC에서 map하는 것이라고 볼 수 있겠습니다.

4. UML 작성과 다르더라도 귀엽게 봐줍시다. Swift에 익숙하지 않은 사람들을 위해 설명하면 0이 흘러 나오는 개별 데이터를 나타냅니다.
결합 운영자 인 withLatestFrom는 입력 데이터가 2 개 있고, 두 번째 (여기선 running)값은 1입니다.

5. buttonTap 가 아니라 startStopButtonTap, labelText 가 아니라 tempratureLabelText 입니다만,
글씨가 너무 길어져 줄여 표현하였습니다.

6. iOS는 GCD가 있어서 스레드에서 작동에 대한 관리가 필요없기 때문에 Android보다 훨씬 편합니다.
하지만 병렬 처리에 오버 헤드가 있고, 많이 쪼갤시 성능이 떨어져버리는 것은 똑같습니다.

7. 적은양의 처리를 잘개 쪼개서 병렬처리를 하더라도 성능이 떨어지지 않도록 하면 되잖아라는 발상에서 나온것이 Erlang 입니다.
OS의 프로세스와는 다른 초경량 프로세스를 관리하는 방법을 VM에 제공하고 있으며, 병렬처리가 가능한 작업을 아주 작은 단위의 프로세스로 나눌 수 있습니다.
프로세스 간에 메모리 공유는 할 수 없으므로 서로가 메시지 통신을 하게끔 하는 구조입니다.
Erlang은 오래된 언어에서 보였던 문법적 버릇이 너무 많기 때문에 그것을 Ruby 느낌이 나도록 한 것이 최근에 뜨고있는 Elixir입니다.

8. iOS던 Android던 뷰의 변경은 메인 스레드에서만 가능합니다만
Presenter는 어느 스레드에서 이벤트가 진행되는 것인지에 대해선 관여하지 않게끔 되어 있습니다.

9. 메소드를 호출할때 마다 객체를 생성하는 것이기 때문에 성능 저하가 우려됩니다.

10. 테스트 대상의 Build Settings / Swift Compiler - Custom Flags / Other Swift Flags에 -DTEST을 추가합니다.

11. 설명을 한번 해보겠습니다. 사실 running과 함께 status라는 하나의 속성에 해 버리는 것이 간단하게 될까..라며
enum에서 Stop / Starting / Run / Stopping의 4 가지 상태를 표기하도록 하였습니다.

12. ViewModel은 Presenter와 같은 역할.

13. 이것은 Swift 소멸자가 있기 때문이라는 것도 큽니다.
가비지 컬렉터가 있는 언어는 구독해제 타이밍 관리가 어려워집니다.
finalize를 사용해선 안되겠습니다.
Android의 경우는 Activity와 Presenter 사이에서 화면 표시/비표시 타이미때 연결/해제를 하고
나머지는 Presenter에 포함한 단일 객체로 구독시키는 것이 편하지 않을까 생각합니다.
단 이미지 등의 대형 object를 Presenter에서 (BehaviorSubject 등을 사용하여) cache하는 것은 지양합시다.

# 추가내용

「외부와의 데이터통신을 비동기화 처리하기」에서 주석으로 작성하였던、starting, stopping 을 추가하는 것 뿐만 아니라、running 까지 통합하여 status 라고 하는 하나의 property 로 묶었을 때의 코드를 생각해 보았습니다. 기존코드를 살리는 편이 좋다고 생각하여 답글로 남깁니다.

일단 이 방식이 더 이해하기가 쉬운 것 같습니다. start, stop 처리중에 toggleRunning 이벤트가 발생하더라도 filter 에서 걸러지기 때문에 더 이상 flatMapFirst 가 아니라 flatMap 를 사용해도 충분해졌습니다.

코드 작성 후 깨달았습니다만, start/stop 에서 에러가 발생했을시 status를 원래대로 되돌릴 수 있게끔 에러처리를 안했네요. ^^;;

```swift
enum ThermometerStatus {
  case Stop
  case Starting
  case Run
  case Stopping

  func next() -> ThermometerStatus {
    switch self {
    case .Stop: return .Starting
    case .Starting: return .Run
    case .Run: return .Stopping
    case .Stopping: return .Stop
    }
  }
}

final class Thermometer {
  static private let Interval = 5.0
  private let disposeBag = DisposeBag()
  private let intervalScheduler = ConcurrentDispatchQueueScheduler(globalConcurrentQueueQOS: .Default)
  private let statusVar = Variable(ThermometerStatus.Stop)
  private let toggleRunningSubject = PublishSubject<Void>()

  let status: Observable<ThermometerStatus>
  let temprature: Observable<Double>

  let toggleRunning: AnyObserver<Void>

  init(server: Server) {
    status = statusVar.asObservable()
    toggleRunning = toggleRunningSubject.asObserver()

    toggleRunningSubject
      .withLatestFrom(status)
      .filter { $0 == .Stop || $0 == .Run }
      .map { $0.next() }
      .bindTo(statusVar)
      .addDisposableTo(disposeBag)

    status
      .filter { $0 == .Starting || $0 == .Stopping }
      .flatMapFirst { status -> Observable<Void> in
        if status == .Starting {
          return server.start()
        }
        return server.stop()
      }
      .withLatestFrom(status)
      .map { $0.next() }
      .bindTo(statusVar)
      .addDisposableTo(disposeBag)

    temprature = Observable<Int>.interval(Thermometer.Interval, scheduler: intervalScheduler)
      .withLatestFrom(status)
      .filter { $0 == .Run }
      .flatMapFirst { _ in server.getVoltage() }
      .catchError { _ in Observable.empty() }
      .shareReplayLatestWhileConnected()
  }
}
```
