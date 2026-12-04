---
layout: default
title: "#01 映像、雜湊驗證與手動救回被刪除的 PDF"
---

# #01 映像、雜湊驗證與手動救回被刪除的 PDF

> 2026/11/30–12/03 ｜ FTK Imager 8.3.1.6、ImHex 1.38.1、PowerShell ｜ Windows 11 Home

[← 回到筆記目錄](../)

建一顆 64 MB 的虛擬磁碟，放一個 PDF 進去再刪掉。用 FTK Imager 做整顆磁碟的映像（逐 byte 複製，連已刪除的區域一起）並驗證雜湊，再用十六進位編輯器 ImHex 找出被刪的 PDF，手動切出來。救回的檔案跟原檔 SHA256 完全一致。

| 項目 | 數值 |
|---|---|
| 原檔大小 | 28,178 bytes（`0x6E12`） |
| 原檔 SHA256 | `1DF4FFA0272958CB73374645655F1D74B13C5D70D95EF2ABD3E3AD9F830D91D2` |
| 映像 MD5／SHA1 | 來源與映像皆 Match |
| PDF 位置 | `0x410A00` ～ `0x417811` |
| 救回檔 SHA256 | 與原檔相同 |

操作本身幾分鐘就跑完，真正花時間的是確認工具來源與檔案邊界，後面整理了幾個踩坑點和準備帶去問的問題。

## 1. 記下原檔的雜湊和大小

SHA256 之後拿來比對救回的檔案，大小決定要切多長。

```powershell
Get-FileHash .\TEST.pdf -Algorithm SHA256
(Get-Item .\TEST.pdf).Length
```

![原始檔案的 SHA256 與大小](../assets/img/01-original-hash.png)

## 2. 準備證物

用 Windows 磁碟管理建一顆 64 MB 的 VHD 虛擬磁碟，格式化成 FAT32。放進 `TEST.pdf` 後刪除：

![刪除後磁碟是空的](../assets/img/02-deleted.png)

FAT32 刪檔只改目錄紀錄，內容還在原位，直到被新資料蓋掉。

## 3. 唯讀掛載

Windows 掛上磁碟時可能自己寫東西進去，蓋掉被刪的資料。沒有硬體寫入阻擋器，所以把 VHD 中斷連結，再勾「唯讀」重新連結：

![以唯讀方式掛載證物](../assets/img/03-readonly.png)

## 4. FTK Imager 建立映像

系統管理員身分執行 → File → Create Disk Image → Physical Drive → 選 64 MB 的 `PHYSICALDRIVE1`（`PHYSICALDRIVE0` 是系統碟）→ 格式 Raw (dd) → 填案件資訊 → 勾 Verify images after they are created → Start。

![FTK Imager 建立映像](../assets/img/04-ftk-create.png)

FTK Imager 會對來源和映像各算一次 MD5、SHA1，兩邊一致才是 Match：

![驗證結果：MD5、SHA1 皆為 Match](../assets/img/05-ftk-verify.png)

## 5. 在 ImHex 找 PDF

打開 `evidence01.001`，搜尋 PDF 檔頭 `%PDF-`（hex：`25 50 44 46 2D`），在 `0x410A00` 找到：

![在 0x410A00 找到 PDF 檔頭](../assets/img/06-pdf-header.png)

檔尾用大小反推，減 1 是因為檔頭那個 byte 也算在內：

```
0x410A00 + 0x6E12 − 1 = 0x417811
```

跳過去剛好是 `%%EOF` 的最後一個 `F`，後面全是 `00`：

![檔尾 %%EOF 結束於 0x417811](../assets/img/07-pdf-trailer.png)

## 6. 切出檔案並比對

用 PowerShell 照位址複製，比手動拖選準：

```powershell
$img = [IO.File]::ReadAllBytes("$PWD\evidence01.001")
$out = New-Object byte[] 28178
[Array]::Copy($img, 0x410A00, $out, 0, 28178)   # 從檔頭開始複製 28178 bytes
[IO.File]::WriteAllBytes("$PWD\recovered.pdf", $out)
Get-FileHash .\recovered.pdf, .\TEST.pdf -Algorithm SHA256
```

![救回檔案與原檔的 SHA256 相同](../assets/img/08-recovered-hash.png)

![救回的 PDF](../assets/img/09-recovered-pdf.png)

## 卡住的地方

**HxD 官網掛掉**：連幾天打不開，`winget` 也回 502。第三方站的是別人重新打包的版本，不敢用。改從 GitHub Releases 下載 ImHex，自己算 SHA256 跟頁面上公布的比對過才裝。

**檔頭位址是 512 的倍數，不是 4096**：參考的指南寫 4096，但 64 MB 的 FAT32 一個叢集只有 512 bytes。

**PDF 裡有兩個 `%%EOF`**：Word 匯出的 PDF 在第一個 `%%EOF` 後面還接了一段 trailer。切到第一個就停的話檔案會少一截，所以結尾以原檔大小為準。最後一個 `%%EOF` 後面也沒有換行字元（`0D 0A`），所以不用多選。

## 還想問的

1. 唯讀掛載是作業系統層級的，硬體寫入阻擋器差在哪？
2. SSD 的 TRIM 會不會讓刪掉的資料很快就消失？
3. 檔案被分散存放時，只靠「檔頭＋大小」會切錯，要怎麼處理？
4. 真實案件沒有原檔可以比，要怎麼確定檔尾？
5. Raw 和 E01 實務上怎麼選？
