```uml
@startuml
ユーザー -> UserController: detail()
UserController --> ユーザー: Authentication Response

ユーザー -> UserController: Another authentication Request
ユーザー <-- UserController: another authentication Response
@enduml
```