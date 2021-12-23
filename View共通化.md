```uml
@startuml
ユーザー -> UserController: detail()
Active UserController
UserController --> ユーザー: Authentication Response

ユーザー -> UserController: Another authentication Request
ユーザー <-- UserController: another authentication Response
@enduml
```