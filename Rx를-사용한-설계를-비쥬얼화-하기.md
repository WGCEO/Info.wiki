# 시작하며

리액티브 프로그래밍에서 어플리케이션을 설계하려면 어떻게 하면 좋을까요?  
할수있는한 직관적으로 이해할수 있도록 비쥬얼화해서 해설 합니다.  

지금까지 RXSwift에 대해서 이하의 기사를 써왔습니다.

1. オブザーバーパターンから始めるRxSwift入門  
2. RxSwift入門(2) 非同期処理してみる  
3. RxSwiftを深く理解する  
4. RxSwiftの機能カタログ  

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
데이터가 흐르는 배선이 Obserbable이고 거기에 처리를 적용하는것이 operator입니다.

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
Rx 자체가 오브젝트 지향 언어용ㅇ의 라이브러리이기도 하고 즉슨 옵서버 패턴이기 때문입니다.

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



