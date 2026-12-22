## アプリ・業務・部品の依存図

```mermaid
flowchart LR
  subgraph WIN_NOTE["WinApp / note"]
    NOTE[" "]
  end
  subgraph WIN_CALC["WinApp / calc"]
    CALC[" "]
  end

  subgraph LIB_CUSTOM1["CsBizLib / custom1"]
    CUSTOM1[" "]
  end
  subgraph LIB_COMMON["CsBizLib / common"]
    COMMON[" "]
  end

  subgraph CODE_JSON["CsModLib / json"]
    direction LR
    JSON_IF["JsonMod"]
    JSON_IMPL_1["JsonSub1Mod"]
    JSON_IMPL_2["JsonSub2Mod"]
  end

  subgraph CODE_DB["CsModLib / db"]
    direction LR
    DB_IF["DbMod"]
    DB_IMPL_1["DbSub1Mod"]
    DB_IMPL_2["DbSub2Mod"]
  end

  NOTE -.-> CUSTOM1
  CALC -.-> COMMON

  CUSTOM1 -.-> JSON_IF & DB_IF
  COMMON -.-> JSON_IF & DB_IF

  JSON_IF -.-> JSON_IMPL_1 & JSON_IMPL_2
  DB_IF -.-> DB_IMPL_1 & DB_IMPL_2
