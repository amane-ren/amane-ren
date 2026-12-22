## アプリ・ライブラリ・部品の依存図

```mermaid
flowchart LR
  subgraph "win-app / note (カレー)"
    direction LR
    note_app["app"]
    note_features["common<br/>func1"]
    note_app --> note_features
  end
  subgraph "win-app / calc (カレー)"
    direction LR
    calc_app["app"]
    calc_features["common<br/>func1"]
    calc_app --> calc_features
  end

  subgraph "cs-lib / custom1 (ルー)"
    direction LR
    custom1_lib["lib"]
    custom1_features["common<br/>func1"]
    custom1_lib --> custom1_features
  end
  subgraph "cs-lib / common (ルー)"
    direction LR
    common_lib["lib"]
    common_features["common<br/>func1"]
    common_lib --> common_features
  end

  subgraph "cs-mod / json (スパイス)"
    direction LR
    json_if["cs-mod"]
    json_impls["json-sub1-mod<br/>json-sub2-mod"]
    json_if --> json_impls
  end

  subgraph "cs-mod / db (スパイス)"
    direction LR
    db_if["cs-mod"]
    db_impls["db-sub1-mod<br/>db-sub2-mod"]
    db_if --> db_impls
  end

  note_features --> custom1_lib
  calc_features --> common_lib

  custom1_features --> json_if & db_if
  common_features --> json_if & db_if

  classDef dashed stroke-dasharray:5 5
  class note_features,calc_features,custom1_features,common_features,json_impls,db_impls dashed
```
