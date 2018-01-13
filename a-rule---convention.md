# Convention / Rules #
공용으로 지켜야 할 코딩 규칙과 관습을 설명합니다.

아래의 규칙 중 일부는 공식 [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)에 따르고 있습니다.

# work flow

### 협업과 업무관리는 GitHub를 사용한다. [GitHub Tutorial](https://github.com/tadkim/infra/wiki/GitHub-::--깃허브-사용법-2)

#### 1.이터레이션(전체회의/작업리뷰/마일스톤 설정/업무 할당)

**이터레이션 회의는 2주마다 목요일에 전체 참석으로 함.**

**마일스톤은 예외적인 경우를 제외하고 2주간격으로 설정하여 업무량을 산출함.**

(업무할당은 지원자 우선으로 할당 하되 추천인이 있는 경우 본인 결정에 따라 가부를 결정함.)

**각기 할당한 업무 단위로 issue를 등록한다.**

**issue의 제목에는 업무 시간 단위를 접두사 로 표기한다.**

업무시간 단위는 H 시간 단위, D 일 단위, W 주 단위 로 구분하여 작성한다.

시간단위가 8시간이 넘어서는 경우 일 단위(D)로 표기 하고

일단위가 5 단위 이상인 경우 주(W) 단위로 표기 한다.

**예시:**

[4H] 메모 상세 보기 View 작업.

[2D] 클라우드 공유 튜토리얼 작성.

[1W] RxSwift 치트 시트 작성.

**각 이슈에는 업무 내용에 따른 알맞은 라벨을 부친다.**

작업 중요도 라벨과 이슈타입을 반드시 표기한다.

(이슈타입: 평시 업무인 경우, 버그인경우, 도움을 필요로 하는 경우, 핫픽스로 긴급히 리뷰가 필요한 경우 등)

#### 2.issue 처리

각기 맡은 issue의 처리가 끝났다고 판단 되면 완료 라벨을 표시한다. 

완료처리 된 issue에 해당하는 변경사항은 pull request를 통하여 리뷰한다.

리뷰는 팀원 각자에게 일임 하되 모든 팀원은 모든 pull request 대응해야하며

대응시간은 업무 시간 구분으로 [2D]를 넘겨서는 안된다.

(리뷰마다 각 의문점이나 개선 요구 사항을 코멘트로 남길것.)

각 리뷰는 리뷰 참가자 중 절반 이상 이 납득한 경우 수락 한다.

(수락 하는 경우 👍 표시, 거절 하는 경우 👎 )

리뷰가 거절 되는 경우 기존의 의슈는 closed 처리하고

거절된 이유가 명시된 새 이슈를 등록 하여 다시 작업한다. (기존 이슈 링크를 걸것을 추천한다.)

#### 3.Study day

매주 금요일은 통상업무를 하지 않으며 스터디 데이로 정한다.

학습 내용은 매 이터레이션에 결정한다. 

(예외적으로 학습이 빠르게 완료되었으며 이터레이션 날짜를 넘긴 경우 돌아오는 금요일에 주제를 다시 정한다.)

학습은 큰 주제 (예시: CloudKit Framework)를 바탕으로

각 작은 주제별로 팀원들이 나누어 학습한다.

각 학습일 마다 업무 종료 두시간 전에 학습정리/교류회 로 정리한다.


## 공용 규칙 ##
#### 1. Case convention 
type, protocol 의 경우에만 **Upper**CamelCase를 사용하며 

이외의 경우 **lower**CamelCase를 사용한다 

다만 알려진 약어나 이니셜의 경우에는 예외적으로 적용한다 


예시:

```swift 
var utf8Bytes: [UTF8.CodeUnit]
var isRepresentableAsASCII = true
var userSMTPServer: SecureSMTPServer 
```

#### 2. Indentation, Line break

한 파일당 주석을 제외한 코드가 400줄 이상인 경우 반드시 분리하여 작성한다.

특별한 경우가 아니라면 기본 들여쓰기를 사용한다.

코드 블럭 시작에서 첫줄은 개행한다

코드 블럭 마지막 한줄을 개행한다

코드에 유의미한 변화가 있는 경우 두줄 개행한다.

코드가 아직 작성중이거나 추가 할 사항이 있는 경우 세줄 개행하고 가능하면 주석을 작성한다.

예시: 프로퍼티의 용도 혹은 타입별 묶음, 프로세스 단위, 펑션의 끝

프로퍼티의 경우 유의미한 변화가 없는경우 바로 밑에 추가한다.

객체의 단위의 경우 기능적으로 유의미한 어간 변화가 있는경우 개행하며 (high order function 참조)

인자 라벨 단위 개행의 경우 코드가 모니터 기준 절반을 넘어서면 개행한다.

예시: 

```swift
public init(font: Font, textColor: Color = Color(red: 51/255, green: 51/255, blue: 51/255, alpha: 1), dotColor: Color = Color.lightGray, effectColor: Color, headIndent: CGFloat = 30, tailIndent: CGFloat = -20, mutableAttrString: NSMutableAttributedString, textView: TextView?) {

public init(font: Font,
                textColor: Color = Color(red: 51/255, green: 51/255, blue: 51/255, alpha: 1),
                dotColor: Color = Color.lightGray,
                effectColor: Color,
                headIndent: CGFloat = 30,
                tailIndent: CGFloat = -20,
                mutableAttrString: NSMutableAttributedString,
                textView: TextView?) {
```

#### 3. Shape
**initializer**

특별한 이유가 없다면 최대한 심플한 형태를 유지한다.

**property, func**

property는 구현체의 맨위부터 선언하고 static, let, var 순으로 기술하고 

computed나 lazy의 경우 properties의 맨아래에 선언한다. 

computed는 lazy에 우선 하여 기술한다.


func는 init계통 부터 선언하고 상시 properties의 바로 아래쪽에 배치한다.

convenience init을 선언한다면 디펄트 init계통의 위쪽에 선언하고 배치한다.

#### access control

private를 지정하는경우 목적이나 스팩이 확실한 경우에 한정한다.

코드의 배치는

oepn, public, internal, private 순서로 하되 

private의 경우 코드 블럭의 맨 하단에 배치한다.

 
## 명명 규칙 ##
#### 1. 명확한 사용법과 의미가 드러나도록 작성할것.
#### 2. 가능한한 접두사를 사용하지 말것.
#### 3. 같은 역할을 수행하며 하는 펑션은 이름을 공유해서 사용할수 있다. 
예시: 다른언어의 method overloading 에 해당.
#### 4. 언어 자체 예약어를 사용하지 않는다.
예외: 문맥상 default등의 예약어가 반드시 필요한 경우 

예시: NotificationCenter.default
