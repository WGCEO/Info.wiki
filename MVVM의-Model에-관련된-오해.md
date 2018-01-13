### MVVM의 모델에 관련된 오해

최근 가끔 화제가 되고있어서 써둡니다. MVVM의 모델에 관해서 오해하기 쉬운 부분의 이야기입니다.  
최근 자주 논의되고있는 async/await의 이야기와는 관계가 없습니다. 
또한 이야기는 이하의 슬라이드를 이해하고 있는것을 전제로 합니다.

[GUI 아키텍여 패턴의 기초에서부터 MMVM 패턴으로](https://www.slideboom.com/presentations/591514/GUIアーキテクチャ)

#### 공유하고 싶은 이해(GOAL)

* ViewModel은 Model의 그림자
* Model에 관한 ViewModel이 행하는것은 이벤트에 대한 반응과 반환값이 없는 메소드의 호출 밖에 없는점

여기에 관하여 이해를 공유 할수있도록 설명 해 나가도록 하겠습니다.

#### ViewModel은 Model의 그림자

슬라이드에서도 끈질기가 썼씁니다만 MVX(MMVM이나 MVC/MVP등)의 Model은 매우 비대해지고  
어플리케이션간에서 돌려 쓰는 경우란 없습니다. Model은 UI를 의식 하지 않는다??  
아뇨 몇번이나 이야기 합니다만 **의식 할 필요는 있습니다.** 다만 UI개발지식이 필요없는 영역이  
Model이라는것 뿐입니다. 이건 MVVM에 한정되지 않고 MVX라고 할수있는 모든것의 공통점입니다.  

(물론 이 Model이라는 것은 DomainModel이나 DataModel과는 아무 관련도 없습니다.  
어느쪽이든 MVX 계통의 Model은 포함될 뿐입니다)

MVVM에 있어서는 기본적으로 ViewModel 서로간에 조작을 가할 필요가 없습니다.   
소유관계는 있다면 있습니다만 애초에 **ViewModel은 Model**의 그림자입니다.  
그리고 또한 View는 ViewModel의 그림자이기도 합니다.