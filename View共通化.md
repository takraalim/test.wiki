```uml
@startuml
ユーザー -> UserController: detail()
UserrController --> ユーザー: Authentication Response

ユーザー -> UserController: Another authentication Request
ユーザー <-- UserController: another authentication Response
@enduml
```