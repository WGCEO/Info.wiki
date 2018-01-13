## Variable이란


Variable은 RxSwift에서 제공되는 BehavireSubject의 Wrapper이며 값의 추출과 대입을 직관적으로  
행할수있는 Subjuect의 한가지입니다.  
MVVM에서 Stateful한 ViewModel의 property로서 사용하는 분들이 많지 않을까합니다.

```swift
// ExampleclassVM {
    letname= Variable("")
}
classVC {
    funcf() {
        textField.rx.text.orEmpty
            .bind(to:vm.name)
            .disposed(by:disposeBag)
    }
}
```
**RxSwift4 에서 Variable은 슬며시 depracte로 ...**  

어느날 RxSwift repository 코드를 읽고 있었더니 Deprecated.swift 라는 비추천 API를 모아두는 파일을 확인하고  
Variable이 기재 된것을 발견 했습니다.  
Warning이 나오지 않기에 눈치 채지 못했습니다만 아직까지 [공식](https://github.com/ReactiveX/RxSwift/issues/1501)에서는 Warning을 표시 하지 않을 방침인 모양입니다.  
그럼 Variable은 deprecated이 된 시대에 우리들은 어떻게 하면 좋을까요?

안전한 BehaviorSubject인 BehaviorRelay  
Variable의 deprecated와 동시에 추가된 BehaviorRelay는 BehaviorSubject의 Wrapper로 error가 흐르는일이 없고  
안전한 BehaviorSubject입니다. 이 점에서 보면  Variable과 거의 같은 특성을 지니고 있습니다.  
Variable에서는 property의 setter/ getter에서 값을 조작 하였으나 BehaviorRelay에서는 아래와 같이  
accept() 메서드와 value property로 접근 가능합니다.

```swift
letrelay= BehaviorRelay<Int>(value:0)
relay.asDriver()
    .drive(onNext: { value in
        print(value)
    })
    .disposed(by:disposeBag)
relay.accept(1) //setter
print(relay.value) //getter
```
Variable이 deprecated 되었으니 같은 성질을 가진 BehaviorRelay로 이주 하는것이 바른길이 되겠습니다.

## BehaviorRelay는 RxCocoa

지금 까지 Variable은 RxSwift 모듈의 일부 였습니다만 BehaviorRelay는 RXCocoa 모듈의 일부가 되었습니다.  
BehaviorRelay와 동시기에 개발되어 완전한 PublishSubject인 PublishRelay도 RxCocoa 입니다.  
이건 Relay는 특정 환경에서 요구되는것이고 [Reactive Extensions의 컨셉 외의 것이다](https://github.com/ReactiveX/RxSwift/issues/1502) 라는 이유인듯합니다  
그럼 RxCocoa에 포함 되는것이 적절한것인가? Relay에는 Cocoa에 의존은 없습니다.  
즉 이것들 Relay의 설계 바탕이 됐다고 생각되느 RxJava의 RxRelay는 Rxjava의 유틸리티 라는  
위치를 가지고 있으며 RXJava, RxAndroid에는 포함되어 있지 않습니다.  
이데로 RxCocoa에 포함되어 갈것같은 느낌이 듭니다만 RxReplay로서 분리 될지도 모릅니다.

BehaviorRelay로 변경은 해야할까?
지금 즉시라도 Variable에서 BehaviorRelay로 변경 해야 할것인가? 라는건 개인적으로는 조금 기다리자 라고 생각합니다.  
왜냐하면 Variable에서 제공 하는 bind(to:)라는 메서드가 아직 BehaviorRelay에는 제공 되지 않기 때문입니다.  
RxSwift 개발자도 (제데로 변경방법을 정하면 @availability 부쳐서 정말로 deprecated 해버릴게)라고  
하기 때문에 그때까지 기다려도 좋다고 생각합니다.  
아래와 같은 extension을 작성하여 bind(to:)를 쓸수도 있으므로 기다리지 못하겠다면 변경 합니다.  
(부작용을 알수없기 때문에 아직 사용하지 않았습니다만)

### 역주(kay): 

2018년 1월 13일 기준 bind(to:) 메서드는 개발 완료 되어 배포된 상태.  
또한 RxSwift의 방침상 Deprecated.swift에 등록된 메서드나 prpopery는  
점진적으로 확실하게 제거 될것이기 때문에 대체 방법으로 개발되고 안내된 방법을 통한 리팩토링을 추천하고있다.

```swift
extensionBehaviorRelay:ObserverType {
    publicfuncon(_ event:Event<Element>) {
        switch event {
        case .next(letvalue):
            accept(value)
        default:break
        }
    }
}
```
### 정리
이상 RxSwift4 에서 Variable과 BehaviorRelay에 관해서였습니다.  
@availability가 붙으면 대량의 워닝이 발생할 가능성이이 있기 때문에 준비해 두고 싶어지네요.  

#### [출처](http://tech.connehito.com/entry/variable-is-deprecated)