```uml
@startuml
ユーザー -> UserController: detail()
Activate UserController

UserController --> UserController: Authentication Response

ユーザー -> UserController: Another authentication Request
ユーザー <-- UserController: another authentication Response
@enduml
```