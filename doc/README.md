# kyufu-inflation-sim ドキュメント

## ディレクトリ構成

```text
kyufu-inflation-sim/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── README.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| 区分 | 名称 | 用途 |
|---|---|---|
| Runtime | nginx:alpine | 静的ファイル配信 |
| Frontend | Vanilla JavaScript | シミュレーション計算、SVG/Canvas 描画 |
| Graphics | SVG | 地図、業種バー、KPI グラフ |
| Effects | Canvas 2D | 背景パーティクル |

## コンテナレベルのデータフロー

```mermaid
flowchart TD
    Browser[Chrome / Recorder] -->|HTTP :8887| Nginx[nginx container]
    Nginx --> Index[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
    Index --> Browser
    Summary --> Browser
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Scenario[Scenario Parameters] --> Engine[Simulation Engine]
    PrefData[Prefecture Synthetic Data] --> Engine
    IndustryData[Industry Synthetic Data] --> Engine
    Engine --> HUD[HUD Counters]
    Engine --> Map[Prefecture Tile Map]
    Engine --> IndustryPanel[Industry KPI Panel]
    Engine --> Charts[Consumption / Inflation Charts]
    Engine --> CTA[Final Overlay]
    Particles[Canvas Particles] --> Map
```
