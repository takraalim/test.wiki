```uml
@startuml
ユーザー -> UserController: Authentication Request
UserController --> ユーザー: Authentication Response

ユーザー -> UserController: Another authentication Request
ユーザー <-- UserController: another authentication Response
@enduml
```