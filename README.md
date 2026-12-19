# clevr_cogen_a_train-part4（CLEVR 計數 70K，第 4／4 個）

這個 repo 放：`train-00025-of-00027.parquet` part00～part09、`train-00026-of-00027.parquet` part00～part09。

CLEVR 計數 70K 整份 13.24 GB，分成 4 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 數圖裡有幾個物體 |
| 訓練步驟 | ⑦ RL |
| 規模 | 70,000 題 |
| 用到的訓練框架 | ms-swift、EasyR1 |
| 授權 | 頁面沒標示 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `clevr_cogen_a_train/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[leonardPKU/clevr_cogen_a_train](https://huggingface.co/datasets/leonardPKU/clevr_cogen_a_train)，revision `d5a8da66aa97c9c19ebe4075b7c7f777fef850a6`，2026-12-18 下載，收錄 28 個檔案、13,238,306,115 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`clevr_cogen_a_train/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 364 | part1 |
| `data/train-00000-of-00027.parquet` | 489,952,663 | part1:00-09 |
| `data/train-00001-of-00027.parquet` | 489,961,421 | part1:00-09 |
| `data/train-00002-of-00027.parquet` | 489,924,382 | part1:00-09 |
| `data/train-00003-of-00027.parquet` | 490,334,645 | part1:00-09 |
| `data/train-00004-of-00027.parquet` | 490,572,337 | part1:00-09 |
| `data/train-00005-of-00027.parquet` | 490,758,868 | part1:00-09 |
| `data/train-00006-of-00027.parquet` | 490,443,093 | part1:00-09 |
| `data/train-00007-of-00027.parquet` | 490,175,766 | part1:00-09 |
| `data/train-00008-of-00027.parquet` | 490,982,605 | part1:00-02,part2:03-09 |
| `data/train-00009-of-00027.parquet` | 490,478,987 | part2:00-09 |
| `data/train-00010-of-00027.parquet` | 489,840,191 | part2:00-09 |
| `data/train-00011-of-00027.parquet` | 490,289,572 | part2:00-09 |
| `data/train-00012-of-00027.parquet` | 490,045,023 | part2:00-09 |
| `data/train-00013-of-00027.parquet` | 490,206,581 | part2:00-09 |
| `data/train-00014-of-00027.parquet` | 490,281,874 | part2:00-09 |
| `data/train-00015-of-00027.parquet` | 490,406,683 | part2:00-09 |
| `data/train-00016-of-00027.parquet` | 489,927,780 | part2:00-05,part3:06-09 |
| `data/train-00017-of-00027.parquet` | 491,082,212 | part3:00-09 |
| `data/train-00018-of-00027.parquet` | 490,787,363 | part3:00-09 |
| `data/train-00019-of-00027.parquet` | 490,032,404 | part3:00-09 |
| `data/train-00020-of-00027.parquet` | 489,866,548 | part3:00-09 |
| `data/train-00021-of-00027.parquet` | 490,306,875 | part3:00-09 |
| `data/train-00022-of-00027.parquet` | 490,346,940 | part3:00-09 |
| `data/train-00023-of-00027.parquet` | 490,102,039 | part3:00-09 |
| `data/train-00024-of-00027.parquet` | 490,724,547 | part3:00-09 |
| `data/train-00025-of-00027.parquet` | 490,098,664 | part4:00-09 |
| `data/train-00026-of-00027.parquet` | 490,375,688 | part4:00-09 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-part1) | 10 個檔案（`README.md`～`train-00008-of-00027.parquet` part00～part02） | 4.08 GB |
| [part2](https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-part2) | 9 個檔案（`train-00008-of-00027.parquet` part03～part09～`train-00016-of-00027.parquet` part00～part05） | 4.08 GB |
| [part3](https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-part3) | 9 個檔案（`train-00016-of-00027.parquet` part06～part09～`train-00024-of-00027.parquet` part00～part09） | 4.10 GB |
| [part4](https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-part4) | `train-00025-of-00027.parquet` part00～part09、`train-00026-of-00027.parquet` part00～part09 | 980.5 MB |

## 還原

全部 4 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 4); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-part$i.git; done
mkdir -p clevr_cogen_a_train-full
for i in $(seq 1 4); do cp -r clevr_cogen_a_train-part$i/clevr_cogen_a_train clevr_cogen_a_train-full/; done
cp clevr_cogen_a_train-part1/{MANIFEST.tsv,SHA256SUMS} clevr_cogen_a_train-full/
cd clevr_cogen_a_train-full
for p in $(find clevr_cogen_a_train -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `clevr_cogen_a_train/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./clevr_cogen_a_train")` 讀，或直接讀裡面的檔案。
