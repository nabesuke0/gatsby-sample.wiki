```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section iOS β版リリース検知
    iOS β版リリース検知       :done,    des1, 2024-12-23, 1d

    section β版検証 (QAチーム)
    β版検証開始               :         des2, after des1, 1d
    β版検証完了               :         des3, after des2, 1d?

    section 不具合確認 (開発チーム)
    不具合確認                 :         des4, after des3, 1d

    section 修正対応
    修正可能？                 :         des5, after des4, 1d
    修正対応                   :         des6, after des5, 3d

    section リリース
    製品版リリース             :milestone, des7, after des6, 1d

    section 修正不可の場合
    関係各所連絡               :         des8, after des5, 1d
```

```mermaid
graph TD
    subgraph " "
        A[iOS β版リリース検知] --> B{β版検証 (QAチーム)}
        B -- 不具合なし --> I[製品版リリース]
        B -- 不具合あり --> C{不具合確認 (開発チーム)}
        C -- 修正可能？ --> D{修正対応}
        D --> I
        C -- 修正不可能？ --> E{関係各所連絡}
        E --> I
    end
```