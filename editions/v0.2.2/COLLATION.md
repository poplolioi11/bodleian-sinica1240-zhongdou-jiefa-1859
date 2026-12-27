> v0.2.2 沿用[前版](https://doi.org/10.5281/zenodo.24156751)的底本與原有範圍。新增訂正見[定點校記](ERRATA.md)，下文保留歷史紀錄。
> See the [v0.2.2 errata](ERRATA.md) for this revision. The earlier records are retained below.

# 獨立AI校讀範圍與限制

固定v0.1.0初錄先封存，再以兩批未見初錄的Gemini作獨立影像讀字。實際模型gemini-3.8-flash-high，各批3幅，合計6幅讀字影像。六幅讀字影像為f02–f07；全部8來源影像的版式及排除範圍另由主代理盤點。獨立模型讀圖數不等於人類覆核數。

主代理完成69個欄文／題署單位全量比較及原圖裁定，另處理字形與原刻點位置。39個單位字串變更（含字形與刻點），不是39個錯字或準確率。既有15筆實見版心與頁碼獨立保存，沒有為補全版心憑他面補字。CORRECTIONS.json逐單位保留前後字串、原因、來源影像hash及未解疑讀。

9筆疑讀保留原理由與候選，涵蓋字形、附筆文字性質與刻點位置未定；不強行以語意校正。原刻小斜點以U+3001編碼，未添加現代句讀。沒有重建原圖字形或圖式。

原生Codex實際細分型號未回報，actual_model保持null；私有三維追溯維持incomplete，不冒稱完整型號紀錄。兩批Gemini及主代理均為AI工作，沒有真人雙校、專家審定、同儕審查或人工金標準確率測量。工程格式及來源一致性檢查不證明文字正確。

本版定位為醫學史文獻數位化與可續校的原文資料。掃描、裁片、提示、技能、私有程式及完整工作紀錄不公開。

## v0.2.1 targeted source review

Targeted non-blind review only: 1 specified occurrences; 1 adopted character corrections; 0 source readings retained. Candidates were exposed. No new independent full-book reading, human/expert review or measured character accuracy is claimed. See CORRECTIONS.json.
