```uml
@startuml
Alice -> UserController: Authentication Request
UserController --> Alice: Authentication Response

Alice -> UserController: Another authentication Request
Alice <-- UserController: another authentication Response
@enduml
```