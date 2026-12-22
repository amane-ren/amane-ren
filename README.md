## アプリ・業務・部品の依存図

```mermaid
flowchart LR
  subgraph win-app_note["winapp / note"]
    direction LR
    note_app["app"]
    note_common["common"]
    note_func1["func1"]
    note_app --> note_common & note_func1
  end
  subgraph win-app_calc["winapp / calc"]
    direction LR
    calc_app["app"]
    calc_common["common"]
    calc_func1["func1"]
    calc_app --> calc_common & calc_func1
  end

  subgraph cs-biz-lib_custom1["cs-biz-lib / custom1"]
    direction LR
    custom1_lib["lib"]
    custom1_common["common"]
    custom1_func1["func1"]
    custom1_lib --> custom1_common & custom1_func1
  end
  subgraph cs-biz-lib_common["cs-biz-lib / common"]
    direction LR
    common_lib["lib"]
    common_lib_common["common"]
    common_lib_func1["func1"]
    common_lib --> common_lib_common & common_lib_func1
  end

  subgraph cs-mod-lib_json["cs-mod-lib / json"]
    direction LR
    json_if["cs-mod"]
    json_impl_1["json-sub1-mod"]
    json_impl_2["json-sub2-mod"]
    json_if --> json_impl_1 & json_impl_2
  end

  subgraph cs-mod-lib_db["cs-mod-lib / db"]
    direction LR
    db_if["cs-mod"]
    db_impl_1["db-sub1-mod"]
    db_impl_2["db-sub2-mod"]
    db_if --> db_impl_1 & db_impl_2
  end

  note_common --> custom1_lib
  note_func1 --> custom1_lib
  calc_common --> common_lib
  calc_func1 --> common_lib

  custom1_lib --> json_if & db_if
  common_lib --> json_if & db_if
  custom1_common --> json_if & db_if
  custom1_func1 --> json_if & db_if
  common_lib_common --> json_if & db_if
  common_lib_func1 --> json_if & db_if

  classDef dashed stroke-dasharray:5 5
  class note_common,note_func1,calc_common,calc_func1,custom1_common,custom1_func1,common_lib_common,common_lib_func1,json_impl_1,json_impl_2,db_impl_1,db_impl_2 dashed
```
