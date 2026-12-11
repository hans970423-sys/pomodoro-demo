# My Customized Pomodoro / 我的改造版番茄鐘

- **Live Website / 網站連結**: https://hans970423-sys.github.io/pomodoro-demo/
- **Repository / 專案連結**: https://github.com/hans970423-sys/pomodoro-demo

## What I Changed / 我做了哪些修改

1. Changed the interface text and status messages to Traditional Chinese.（將介面文字與狀態提示改為繁體中文）
2. Changed the overall color scheme to an eye-friendly dark mode.（將整體配色改為護眼的深色模式）
3. Added a mode toggle button for "50 min Focus / 10 min Break", keeping the original 25/5 mode.（新增「50 分鐘專注 / 10 分鐘休息」切換模式按鈕，並保留原本的 25/5 模式）
4. Added a completed-session counter and a progress bar.（新增已完成專注次數計數與進度條）
5. Displayed my last name and the last three digits of my student ID (Hung · 093) on the page.（在網頁上顯示姓氏與學號末三碼 Hung · 093）

The original countdown timer, Start / Pause / Reset buttons, browser tab countdown title, and completion sound are preserved in a single `index.html` file.

## AI Tool & Model / 使用的 AI 工具與模型

- Muse (Muse Spark)

## Prompt Used / 使用的指令

> 我是一個沒有程式基礎的大一學生，這是我從 GitHub Fork 的番茄鐘 index.html 程式碼。請幫我做以下修改：1. 將介面文字與狀態提示改為繁體中文。2. 將整體配色改為護眼的深色模式（Dark Mode）。3. 新增一個「50 分鐘專注 / 10 分鐘休息」的切換模式按鈕。4. 在網頁上清楚顯示我的姓氏與學號末三碼「Hung · 093」。請維持單一 index.html 檔案架構，保留原本的倒數計時、開始／暫停／重置按鈕、分頁標題倒數與結束提示音，不要改壞，並給我修改後的完整 index.html 程式碼，讓我可以直接貼回 GitHub。

## Credit / 致謝

Forked from [hollowmanx-coder/pomodoro-demo](https://github.com/hollowmanx-coder/pomodoro-demo), licensed under the MIT License. The original `LICENSE` file is kept in this repository.
# Pomodoro Timer Demo / 番茄鐘示範專案

A clean, single-file Pomodoro Timer web app created for **Week 12 (Fork & Remix with AI)** of the Freshman AI Course.
這是一個專為大一 AI 課程 **第 12 週（Fork 與 AI 改造實作）** 設計的極簡單一檔案番茄鐘網頁小程式。

## Live Demo / 線上展示

* **Live Website**: https://hollowmanx-coder.github.io/pomodoro-demo/
* **Repository**: https://github.com/hollowmanx-coder/pomodoro-demo

## Features / 功能特色

* **Focus (25 min) & Short Break (5 min)** mode switcher（專注 25 分鐘 / 休息 5 分鐘切換）
* **Start / Pause / Reset** controls（開始 / 暫停 / 重置）
* Gentle sound notification when the timer finishes（倒數結束柔和提示音）
* **All-in-One `index.html`**: HTML, CSS, and JavaScript are in a single file with clear landmark comments, making it easy to read and modify with AI（結構、外觀、邏輯全部寫在同一個 `index.html`，方便給 AI 閱讀與修改）

## How to Fork & Remix / 如何 Fork 並改造成自己的版本

1. **Fork** this repository to your own GitHub account.
   點擊右上角的 **Fork**，將此專案複刻到自己的帳號下。
2. Go to **Settings → Pages**, set Branch to **`main`**, and click **Save** to preview the original version.
   到自己副本的 **Settings → Pages**，將 Branch 設為 **`main`** 並儲存，先確認原版能正常打開。
3. Open `index.html`, click **Copy raw file**, and ask AI to customize it (for example: Traditional Chinese UI, Dark Mode, or a 50/10 study mode).
   點開 `index.html` 複製程式碼，請 AI 幫你改成繁體中文、深色模式或新增 50/10 分鐘模式。
4. Click **Edit this file** (`✏️`), paste your updated code, and **Commit changes**.
   回到 GitHub 點擊編輯貼上修改後的程式碼並提交。

## License / 授權條款

This project is licensed under the [MIT License](LICENSE).
本專案採用 [MIT License](LICENSE) 開源授權，歡迎自由 Fork、學習與改造！
