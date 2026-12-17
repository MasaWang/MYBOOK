# MYBOOK｜OceanAI / Artibird 文件庫

OceanAI 是系統名。Artibird 是硬體產品名。Artibird 沒有系統規格書。

資料夾按編號排列，也是約束順序。上面的規格約束下面的規格。書稿沿用同一套概念，不改規格條文。工程規格書標題裡的「OceanAI / Artibird」表示系統如何整合 Artibird 硬體；這份仍是 OceanAI 的系統工程規格。

## 跨冊文件關係矩陣

`01` 架構規格 v1.1 約束 `02` 工程規格 v1.0，再往下是 `03`–`06` 的產品規格。`07` 是架構敘事的分冊，`08` 是同一套故事的整合單檔，`09` 是《智慧之海》。`07`–`09` 不改 `01`–`06`。

`02A`–`02H` 掛在 `02` 下面，不取代 `02` 的 19 章。除了已標成 v1.0 的 Runtime 規格，其餘尚未批准，也不改現網程式。

軟體工程師查現網：[iot-docs](https://github.com/KristampsWong/iot-docs)。硬體工程師查產品規格和硬體：[product-data](https://github.com/MasaWang/artibird-engineering/tree/main/product-data)。

## 文件

| 順序 | 文件 | 是什麼 |
|------|------|--------|
| 01 | [OceanAI系統架構規格書](01-OceanAI系統架構規格書/README.md) | 架構規格 v1.1 |
| 02 | [OceanAI系統工程規格書](02-OceanAI系統工程規格書/README.md) | 工程規格 v1.0，19 章 |
| 02A | [Runtime系統規格書](02-OceanAI系統工程規格書/02A-OceanAI%20Runtime系統規格書/README.md) | v1.0。繼承 01、02 的第六章，不取代這兩章。D01 尚未採用 |
| 02B | [雲端共用基礎服務規格書](02-OceanAI系統工程規格書/02B-OceanAI雲端共用基礎服務規格書/README.md) | v0.2 候選，v0.1 保留。尚未批准 |
| 02C | [分散式時間架構與時間可靠性工程規格書](02-OceanAI系統工程規格書/02C-OceanAI分散式時間架構與時間可靠性工程規格書/README.md) | 工程審閱稿 v1.0，v0.1 保留 |
| 02D | [深海計算運維與診斷視覺引擎工程規格書](02-OceanAI系統工程規格書/02D-OceanAI深海計算運維與診斷視覺引擎工程規格書/README.md) | 審閱稿 v1.1。不改 emqxMP |
| 02E | [智能系統架構規格書](02-OceanAI系統工程規格書/02E-OceanAI智能系統架構規格書/README.md) | 草案 v0.2 |
| 02F | [雲端運行服務架構與可觀測性整合工程規格書](02-OceanAI系統工程規格書/02F-OceanAI雲端運行服務架構與可觀測性整合工程規格書/README.md) | 工程草案 v1.0 |
| 02G | [運行智能體工程規格書](02-OceanAI系統工程規格書/02G-OceanAI運行智能體工程規格書/README.md) | 工程草案 v1.0 |
| 02H | [運行可靠性智能研究計劃](02-OceanAI系統工程規格書/02H-OceanAI運行可靠性智能研究計劃/README.md) | 研究提案 v0.2，工程草案 v0.1 |
| 03 | [Artibird產品工程規格書](03-Artibird產品工程規格書/README.md) | 產品工程規格。另有 Hub、Gate、Sync 草案 v0.1，不取代 A01 |
| 04 | [Artibird產品商業規格書](04-Artibird產品商業規格書/README.md) | 產品商業規格。另有 Hub 商業 v2.0、v2.3，不取代已有定稿 |
| 05 | [Artibird產品型錄](05-Artibird產品型錄/README.md) | 產品型錄 v1.0 |
| 06 | [Artibird SKU與型號命名規範](06-Artibird%20SKU與型號命名規範/README.md) | SKU 與型號命名規範 v1.0 |
| 07 | [OceanAI系統架構](07-OceanAI系統架構/README.md) | 架構敘事書稿。不是規格書 |
| 08 | [OceanAI系統](08-OceanAI系統/README.md) | 《讓空間協同為一》整合單檔 |
| 09 | [智慧之海](09-智慧之海/README.md) | 哲學專書。不替代 01–06 |

每份文件有章節 Markdown 和 `README.md`，並保留 `完整版.md` 與原始 `.docx`。
