# 耳語轉正常語音樣本（MeanVC2）

用 MeanVC2 把中文耳語轉成正常語音的試聽頁。開啟 `index.html`（或 GitHub Pages 網址）就可以比較：

- 耳語輸入
- 舊流程：原始 fastu2pp 內容編碼器 ＋ 微調 DiT（model_18000）
- 新流程：在耳語上微調過的 fastu2pp 編碼器（enc_500）＋ 預訓練 DiT
- 同一位說話人的真實正常語音

在 AISHELL6-Whisper 測試集的 100 句上，新流程的字錯誤率（CER，Paraformer-large 辨識）從 51.0% 降到 33.1%，說話人相似度從 0.47 提升到 0.71。

## 來源與授權

- 語音資料：[AISHELL6-Whisper](https://huggingface.co/datasets/SMIIP-lab/AISHELL6-Whisper)，授權為 CC BY-NC-SA 4.0。
- 轉換模型：[MeanVC2](https://github.com/ASLP-lab/MeanVC2)（ASLP-lab）。
- 本 repo 的音檔是上述資料的衍生作品，同樣以 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 授權，僅限非商業用途，詳見 `LICENSE`。
