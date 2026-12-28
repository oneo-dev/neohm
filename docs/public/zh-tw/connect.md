---
title: 連線到 Home Assistant
description: 在 Home Assistant 中建立存取權杖，並用它連線 NeoHM。
group: 開始使用
order: 3
---

NeoHM 需要兩樣東西：Home Assistant 的網址，以及允許它存取的權杖。

## 建立存取權杖

1. 在瀏覽器中打開 Home Assistant，點一下側邊欄底部你的名字，進入個人設定。
2. 打開**安全性**分頁，找到**永久有效存取權杖**。
3. 點一下**新增權杖**，取一個名稱，例如 `NeoHM`。
4. 複製權杖。Home Assistant 只會顯示這一次。

## 連線 NeoHM

1. 啟動 NeoHM。連線成功之前，它打開時會顯示**設定**。
2. 在 **Home Assistant** 下的**網址**中，填寫你在瀏覽器中使用的網址，包括連接埠：

   ```text
   http://homeassistant.local:8123
   ```

3. 把權杖貼到**存取權杖**。
4. 點一下**連線**。NeoHM 會顯示找到了多少裝置，例如**已連線，共 12 個裝置**。
5. 點一下右上角的按鈕關閉設定，就能看到你的裝置。

如果 macOS 詢問是否允許 NeoHM 尋找區域網路中的裝置，請選擇允許。

如果看到錯誤，請在[疑難排解](troubleshooting.md)中查詢。

## 選擇合適的網址

| 在哪裡使用 NeoHM | 網址範例 |
| --- | --- |
| 在家 | `http://homeassistant.local:8123` |
| 在家，但名稱無法使用 | `http://192.168.1.20:8123` |
| 外出 | `https://home.example.com` |

- 網址沒有以 `http://` 或 `https://` 開頭時，NeoHM 會使用 `http://`。
- 不要加上儀表板的路徑，例如 `/lovelace`。
- NeoHM 只儲存一個網址。如果電腦經常帶出門，請填寫在哪裡都能用的網址。

## 換到另一個 Home Assistant

在**設定**中填寫另一個網址和權杖，再點一下**連線**。

## 保管好權杖

權杖能做你的 Home Assistant 帳號能做的一切。

- NeoHM 把它以明文儲存在電腦上，位於個人檔案夾的 `.neohm` 檔案夾中，只有你的使用者帳號能讀取。
- NeoHM 只會把它傳送到你填寫的網址。
- 要收回 NeoHM 的存取權，請在 Home Assistant 個人設定中刪除這個權杖。
