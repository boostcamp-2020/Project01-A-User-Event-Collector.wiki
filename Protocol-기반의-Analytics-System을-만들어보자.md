
### 목표

- 이벤트를 로깅하는것은 매우쉬워야한다 (UIKit view controller 기준 "한줄") (SwiftUI view/view model 기준 "한줄")
- 이벤트를 어딘가에 보낼수 있어야한다 (BE 서버, CoreData ... )
- 테스트 가능해야한다
- 이벤트를 새로 추가/제거/수정 하는것이 쉬워야한다.

### 피하고자 하는것

**싱글톤**

- 가장 편한 방법이 될수도 있지만, 최대한 피하고, Dependency Injection을 이용하자

**스트링**

- 물론 결국 저장되고 보내지는 형태는 string이야 하겠지만, 이벤트 자체의 identifier가 string이 된다면, 나중에 유지보수가 매우 힘들어 질 것이다.

### **큰 흐름**

구현하고자 하는 analytics system(분석 시스템)은 크게 3가지로 나뉘어있다.

1. `AnalyticsEvent`
    - analytics system이 제공하는 모든 **이벤트들**.
    - ~~enum으로 정의되어 있다.~~ 프로토콜로 정의되어 있다.
2. `AnalyticsManager`
    - 이벤트를 로깅하기 위한 최상단 API, 실제로 로깅을하지는 않고,
    - `AnalyticsEngine`을 이용하여 보낼것이다.
3. `AnalyticsEngine`
    - 직접적으로 로깅 전송/저장을 담당한다.
    - 프로토콜로 정의 ( Engine을 갈아끼우는것을 쉽게 하기 위해서 )

## `AnalyticsEvent`

처음에 생각했던것은 enum이었다....([참고](https://www.swiftbysundell.com/articles/building-an-enum-based-analytics-system-in-swift/#lets-get-coding))

```swift
enum AnalyticsEvent {
    case loginScreenViewed
    case loginAttempted
    case loginFailed(reason: LoginFailureReason)
    case loginSucceeded
    case messageListViewed
    case messageSelected(index: Int)
    case messageDeleted(index: Int, read: Bool)
}
```

그리고 해당 event를 매핑할떄는 computed properties를 이용해야한다. 

```swift
extension AnalyticsEvent {
    var name: String {
        switch self {
        case .loginScreenViewed, .loginAttempted,
             .loginSucceeded, .messageListViewed:
            return String(describing: self)
        case .loginFailed:
            return "loginFailed"
        case .messageSelected:
            return "messageSelected"
        case .messageDeleted:
            return "messageDeleted"
        }
    }
}

extension AnalyticsEvent {
    var metadata: [String : String] {
        switch self {
        case .loginScreenViewed, .loginAttempted,
             .loginSucceeded, .messageListViewed:
            return [:]
        case .loginFailed(let reason):
            return ["reason" : String(describing: reason)]
        case .messageSelected(let index):
            return ["index" : "\(index)"]
        case .messageDeleted(let index, let read):
            return ["index" : "\(index)", "read": "\(read)"]
        }
    }
}
```

하지만 이렇게할때 두가지 문제 점이 있었습니다

1. AnalyticsEvent 하나 추가 할때 마다 name과 meta data를  switch self하면서 지정해줘야한다
2. 현재 앱에서 존재하는 모든 이벤트가 하나에 모여있다

그래서 protocol과 struct를 이용하는게 좋다고 생각이 들었다 ([참고1](https://matt.diephouse.com/2017/12/when-not-to-use-an-enum/) & [참고2](https://davedelong.com/blog/2017/12/07/misusing-enums/))

```swift
protocol AnalyticsEvent {
    var name: String { get }
    var metadata: [String: String] { get }
}

struct PlayerEvent: AnalyticsEvent {
    var name: String
    var metadata: [String: String]
    
    private init(name: String, metadata: [String: String] = [:]) {
        self.name = name
        self.metadata = metadata
    }
    
    static func trackPlayed(_ trackID: Int) -> PlayerEvent {
        return PlayerEvent(
            name: "trackPlayed",
            metadata: ["trackID": "\(trackID)"]
        )
    }
		.
		.
		.
```

이때  struct 내에서 type method를 쓰면 매우 편리하다! 

[https://docs.swift.org/swift-book/LanguageGuide/Methods.html](https://docs.swift.org/swift-book/LanguageGuide/Methods.html) (기억을 한번 되살려보면...)

이렇게 할때의 장점은 event를 새로 추가하는게 쉬워졌고, 관련되어있는 이벤트끼리 묶어 줄수 있다는 접이다.

또, 다음과 같이 필요한 이벤트만 찾아볼수 있다는 점이다.

![image](https://user-images.githubusercontent.com/64558078/101330696-46534e00-38b6-11eb-9103-7216359bbbf4.png)


참고 했던 [사이트의](https://matt.diephouse.com/2017/12/when-not-to-use-an-enum/) 말을 빌려보자면...

> But where the enum required two large computed properties, the struct has a simple init and its data is localized to a small func or let. (And as of today, it’s much easier to make the struct version Equatable/Hashable.) -Matt Diephouse

## `AnalyticsEngine`

먼저 프로토콜부터 구현을 하자면

```swift
protocol AnalyticsEngine: class {
    func sendAnalyticsEvent(named name: String, metadata: [String : String])
}
```

이렇게 프로토콜로 빼놓으면 다양한  engine을 갈아끼우는것이 매우 편리해진다

테스르 할떄는 테스트용엔젠, 

디버깅할때는 디버깅용 엔진

오프라인일때는 coredate, 온라인일때는 backend server .. 등 그떄그때 필요한 엔진을 사용하면된다.

현재 **디버깅**용으로 만든 엔진은 다음과 같다

```swift
class MockAnalyticsEngine: AnalyticsEngine {

    func sendAnalyticsEvent(named name: String, metadata: [String: String]) {
        print("\(name)")
        metadata.forEach { key, value in
            print("ㄴ \(key) : \(value)")
        }
    }
    
}
```

## `AnalyticsManager`

마지막으로 event와 engine을 이어줄 manager를 구현해보자

이친구가 engine을 가지고
이벤트를 받으면 해당 engine한테 넘겨주는 역할을 하게된다.

```swift
class AnalyticsManager {
    private let engine: AnalyticsEngine

    init(engine: AnalyticsEngine) {
        self.engine = engine
    }

    func log(_ event: AnalyticsEvent) {
        engine.sendAnalyticsEvent(named: event.name, metadata: event.metadata)
    }
}
```

## 사용하기!

먼저 최상위 파일인 App에  AnalyticsManager를 만들어줍니다.

```swift
struct MiniVibeApp: App {
    
    let manager = AnalyticsManager(engine: MockAnalyticsEngine())

    var body: some Scene {
        WindowGroup {
            CustomTabView(manager: manager)
        }
    }
}

```

그리고 해당 manager를 inject 해줍니다.

```swift
struct CustomTabView: View {
        
    private let manager: AnalyticsManager

    init(manager: AnalyticsManager) {
        self.manager = manager
    }
'
'
'
```
마지막으로 로깅을 위해서는 manager를 불러서 해주면된다.

```swift
struct TodayView: View {
    private let manager: AnalyticsManager

    init(manager: AnalyticsManager) {
        self.manager = manager
    }

'
'
'
		.onAppear(perform: {
		            manager.log(ScreenEvent.screenViewed(.today))
		            viewModel.fetchAll()
		        })
```

이렇게 순수하게 로깅을 위한 코드는 

`manager.log(ScreenEvent.screenViewed(.today))` 한줄이 된다




### 참고 자료
https://www.swiftbysundell.com/articles/building-an-enum-based-analytics-system-in-swift/#lets-get-coding

https://matt.diephouse.com/2017/12/when-not-to-use-an-enum/

https://davedelong.com/blog/2017/12/07/misusing-enums/