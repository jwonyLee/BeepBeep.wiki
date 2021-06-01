```swift
class Entity: Object {
  @objc dynamic var nums: Int = 0
  @objc dynamic var title: String = "default"
}
```

예를 들어, 이렇게 생긴 Realm 엔티티 객체가 있다고 할 때 `nums`를 기본키로 설정하고 싶다면 다음과 같이 추가한다.

```swift
class Entity: Object {
    @objc dynamic var nums: Int = 0
    @objc dynamic var title: String = "default"

    override static func primaryKey() -> String? {
        return "nums"
    }
}
```

반대로 `title`을 기본키로 설정하고 싶다면, `primaryKey()`의 리턴값을 "title"로 변경해주면 된다.