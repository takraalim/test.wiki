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
map プルリクエスト {
}
}
package ローカル {
map 作業フォルダ {
branch => master
}
map PR用ブランチ {
branch => fixture/xxxx
}

}
wiki --> 作業フォルダ: ① clone
作業フォルダ -> PR用ブランチ: ② ブランチ作成
PR用ブランチ -up-> プルリクエスト: ③ push、プルリク作成
プルリクエスト -> master: ④ マージ
master -> 作業フォルダ: ⑤ pull
作業フォルダ -up-> wiki: ⑥ push
@enduml
```
[View共通化](View共通化)
[艦これ](艦これ)
