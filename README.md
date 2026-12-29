# 💬 [繁中討論群](https://discord.gg/epKAhCpd7c)

[![加入 Discord 繁中討論群](https://img.shields.io/badge/Discord-%E9%BB%9E%E6%88%91%E5%8A%A0%E5%85%A5-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/epKAhCpd7c)

---

# AbyssMod

ドットアビスX（DMM Game Player 版）繁體中文漢化 MOD。

## 第一次安裝

1. 從 [Releases](../../releases/latest) 下載 `AbyssMod-x.y.z.zip`（不是 Source code）。
2. 解壓到遊戲資料夾（有 `ドットアビスX.exe` 的那層）。
3. 照常開遊戲。第一次會多跳一個黑色視窗跑一兩分鐘，等它跑完、遊戲出現中文就好了。

## 從舊版 2.1.0_fix 升級

只要換一個檔案就好，不用重裝：

1. 關掉遊戲。
2. 從 [Releases](../../releases/latest) 下載 `AbyssMod.dll`（約 135 KB，不用下載整包）。
3. 覆蓋到遊戲資料夾的 `BepInEx\plugins\AbyssMod\AbyssMod.dll`。
4. 照常開遊戲。

這樣設定檔、翻譯快取、dump 都會保留，BepInEx 也不用重新生成檔案。升級後第一次開遊戲會再完整下載一次翻譯，之後就會直接用本地快取。

不建議舊版玩家下載整包直接覆蓋：整包裡的 `AbyssMod.cfg` 和 dump 會蓋掉自己的，dump 是 mod 記錄的「還沒翻譯的原文」。
