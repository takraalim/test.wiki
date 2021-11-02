[GitHub の Markdown (GFM) でPlantUMLを表示するChrome拡張](https://dev.classmethod.jp/articles/chrome-extension-plantuml-in-github-markdown/)

```uml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```

```
@startuml
package BFXX_Server {
map ソース {
}
map wiki {
}
}
@enduml
package BFXX_Server_Wiki {
map master {
}
}
package ローカル {
map 作業フォルダ {
}
}
wiki --> 作業フォルダ:①clone
@enduml
```
