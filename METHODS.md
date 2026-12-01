# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 1 冊、116 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。每幅依正面文字、背透和輔紙分辨處理，帳算、朱筆勾稽、抹改與反覆拍攝的書面都可回對原圖。全書記 2,663 欄，其中 1,640 欄有讀字或位置疑義，現有 2,670 個 □ 標記（可代表一字或一段）。主要用途為查找費目與定位原欄；金額加總前要逐項回查。

使用本機古籍 OCR 提供候選文字，再逐幅回到原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 116 canvases were inspected against the source images with AI assistance. Local OCR suggestions were consulted. The source-order index distinguishes visible front-side writing, folded inserts, show-through and repeated photographs. Of 2,663 recorded columns, 1,640 have uncertainty annotations. The 2,670 □ markers can represent a single character or an unresolved span. The draft is suitable for finding entries and locating images; figures and repeated views require checking before aggregation. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000914) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000914/manifest.json)

[日本國立國會圖書館《大小曆》](https://www.ndl.go.jp/koyomi/chapter2/s1.html)
