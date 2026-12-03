---
title: NSYSU-AP專案組討論區

---

[TOC]

## 前言
- 本文檔由Rix所寫，內容不保證完全正確，僅提供校務通專案組組員使用、討論
- 可前往美化後網頁版查看，模板由Gemini 4 Hydrogen生成 --> [專案組討論區網頁版](https://remixfan0912.github.io/NSYSU-AP-Discussion/)

## 討論No.1 : 安裝環境 (2026/10/1)
#### Windows安裝步驟 : 
1. 下載choco : 參考 [Chocolatey官網](https://chocolatey.org/install)
    - 以系統管理員打開PowerShell，輸入 `Get-ExecutionPolicy`
        - 如果回傳 `Restricted`，請繼續輸入下方指令
        ```
        Set-ExecutionPolicy RemoteSigned
        ```
        - 再來輸入
        ```
        Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
        ```
    - 上述執行成功後即安裝完成！輸入 `choco -v` 可以是否成功安裝。
2. 下載fvm
    - 安裝部分 : 
        - 打開cmd，輸入 `choco install fvm`
        - 安裝完成後，輸入 `fvm -v` 確認是否成功安裝
3. 下載flutter SDK
    - 安裝部分 : 
        - 打開cmd，輸入 `fvm install 3.44.8` --> 3.44.8是NSYSU-AP目前使用的版本。
        - 完成下載後輸入 `fvm list` 查看是否成功安裝
        - 由於flutter SDK已經包含Dart SDK，因此不需要再去下載Dart SDK！
    - 設定部分 : 
        - 繼續在終端機輸入 `fvm global 3.44.8`，意思是設定全域都使用flutter 3.44.8。輸入完會生成一個default資料夾，日後使用flutter指令都會連結到它。
        - **建立連結** : 先找到fvm資料夾位置，預設會在 `C:\Users\<你的User名稱>`，找到fvm點進去找到bin，複製路徑，`C:\Users\<你的User名稱>\fvm\default\bin`。
        - 打開 「編輯系統環境變數」。
        -  點「環境變數」 --> 找到PATH : 
        ![image](https://hackmd.io/_uploads/S1ajZhd9zl.png)
        - **先連點PATH**，再按新增，填入剛剛的路徑。
4. 下載Android Studio Jellyfish
    - 先到 [Android Studio歷史存檔](https://developer.android.com/studio/archive)，同意條款後，找到Jellyfish 2023.3.1 Patch 2的版本。
    - 如果顯示「找不到頁面」，要記得將語言改成英文再刷新網頁 : 
    ![螢幕擷取畫面 2026-09-29 132331](https://hackmd.io/_uploads/r1xFjpdcfl.png)
    ![image](https://hackmd.io/_uploads/S1cAjpdqGe.png)
    - 根據你的系統點擊下載。
5. 開啟Android Studio後的設定
    - 設定SDK Manager，把圖中有勾的都勾起來 : 
    ![image](https://hackmd.io/_uploads/Sy3Shpd9zl.png)

#### macOS安裝步驟 : 
1. 下載Homebrew : 參考 [Homebrew官網](https://brew.sh/)
    - 打開終端機(Terminal)，輸入下方指令
        ```bash
        /bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
        ```
    - 上述執行成功後即安裝完成！輸入 `brew -v` 確認是否成功安裝。
2. 下載fvm
    - 安裝部分 : 
        - 打開終端機，先輸入 `brew tap leoafarias/fvm`
        - 接著輸入 `brew install fvm`
        - 安裝完成後，輸入 `fvm -v` 確認是否成功安裝
3. 下載flutter SDK
    - 安裝部分 : 
        - 打開終端機，輸入 `fvm install 3.44.8` --> 3.44.8是NSYSU-AP目前使用的版本。
        - 完成下載後輸入 `fvm list` 查看是否成功安裝
        - 由於flutter SDK已經包含Dart SDK，因此不需要再去下載Dart SDK！
    - 設定部分 : 
        - 繼續在終端機輸入 `fvm global 3.44.8`，意思是設定全域都使用flutter 3.44.8。輸入完會生成一個default資料夾，日後使用flutter指令都會連結到它。
        - **建立連結** : 先找到fvm資料夾位置，macOS預設會在 `~/fvm/default/bin`。
        - 打開終端機，輸入 `open ~/.zshrc` (若是舊版macOS請替換為 `~/.bash_profile`)。
        - 在檔案的最下方加入這行環境變數設定 : 
        ```bash
        export PATH="$HOME/fvm/default/bin:$PATH"
        ```
        - 存檔關閉後，在終端機輸入 `source ~/.zshrc` 讓設定生效。
4. 下載Android Studio Jellyfish
    - 先到 [Android Studio歷史存檔](https://developer.android.com/studio/archive)，同意條款後，找到Jellyfish 2023.3.1 Patch 2的版本。
    - 如果顯示「找不到頁面」，要記得將語言改成英文再刷新網頁 : 
    ![螢幕擷取畫面 2026-09-29 132331](https://hackmd.io/_uploads/r1xFjpdcfl.png)
    ![image](https://hackmd.io/_uploads/S1cAjpdqGe.png)
    - 根據你的Mac系統晶片（Intel 或 Apple Silicon / Mac with Apple chip）點擊對應版本下載。
5. 開啟Android Studio後的設定
    - 點選上方選單 `Android Studio` -> `Settings`，設定SDK Manager，把圖中有勾的都勾起來 : 
    ![image](https://hackmd.io/_uploads/Sy3Shpd9zl.png)
    
#### Linux安裝步驟 : 沒


## 討論No.2 : Flutter架構 & 頁面推進 (2026/11/5)
- 本次討論重點 : 
    - **一個專案的基本長相** : 
        #### 打包後要運行的平台工具包，不太會動到
        - `android/` ： 將flutter APP運行在Android上必要的工具包。
        - `ios/`： 與 `android/` 類似，包含 iOS 特定的檔案，能夠運行於Apple的平台上。
        - `web/`： 運行 Flutter App在 web 中所需的文件。
        - `Linux/、Windows/、macos/`： 針對桌面app的專案，跟ios、android工具包一個道理。
        #### 核心部分
        - `lib/`： Flutter App核心，程式在這執行。
        - `test/`： Dart 的單元測試，~~我都懶得測~~
        - `pubspec.yaml`： 其中要放入專案的依賴資源、Flutter 版本等。
    - **了解一個頁面的基本架構** : 
        - `runApp` : 將flutter app渲染到各個平台上的啟動點，放置於 `void main`（Dart程式的進入點）。
        - 何謂Widget？
        - `StatelessWidget` vs. `StatefulWidget`
        - State與StatefulWidget
        - BuildContext
    - **常見的Widget** : 
        - MaterialApp : 以Material Design Pattern為主，作為Widget Tree的根部設定
        - Scaffold : Each頁面的鷹架，flutter將其打包成底下樣式
        ![image](https://hackmd.io/_uploads/SyZFBX_Czx.png)
        - Navigator : 管理頁面結構，根據context做stack的push、pop動作




## 討論No.3 : 後端基本認識、API試打 (2026/11/12)
- 本次討論重點 : 
    - **Dio套件使用** : GET/POST、Request Body
    - **async與await** : 認識何謂非同步執行緒與使用方式
    - **iBus API試打** : JWT token、帶Authorization、取得Response
        - 先以Postman做測試，練習打API流程，建立基本Request、Response內容
        - 應用於Dio套件中，試著印出內容
    - **Parsing response raw data** : 使用jsonObject做decode、取得Map物件後解析，嘗試取值
    - **搭配ElevatedButton** : onPressed觸發打API
- 本次參考內容
    - [校務通PR - fix(bus): 遷移校車資料來源至 iBus+ API](https://github.com/nsysu-code-club/NSYSU-AP/pull/169)
- 自行查閱重點 : 
    - Generics - 泛型設計
    - JSON取值/結構
    - 非同步async執行方式

## 討論No.4 : 資料封裝與Widget呈現 (2026/11/26)
#### 連結上次討論的API
- iBus+ API資料如何呈現？
- 接續上次提問 : 
    - 何謂Generics？
    - GET/POST是甚麼？
    - JSON是甚麼？
- 思考 : 我要如何把JSON格式連結到Widget並呈現？
    - 提示 : 參考NSYSU-AP的 `...helpers/...model/...page`
#### 一個資料封裝的類別該怎麼設計？
- 過濾掉我們不需要的資料！
    - 看看postman打API給的data結構，找出自己要的資料key-value
- 透過iBus+ 回傳的公車資料，找出幾個有用的資料 : 
    - 站點名稱
    - 剩餘抵達分鐘數
    - 預計抵達確切時間
    - 每站的站牌順序
    - 公車車牌
- 為這些資料設計相對應成員
    - eg. `final int estimateMinutes` ...。
- 接著寫下建構子、設計包裝流程（傳入json取出相對應資料後傳入參數建構式）

#### 設計StatelessWidget？
- 此處開始請discuss with your friends
- 為何要設計Widget？不是有model了嗎？
    - model只是將json資料轉成dart格式，但沒有渲染效果
- 如何設計一個StatelessWidget包裝一個站點的長相？
    - 是時候展現 ~~Build~~ With AI 的設計啦~
    - 請打開你的 摳ㄉㄟˉ斯、克勞德、反重力、格勞克 來實作看看吧

#### 如何把StatelessWidget放到頁面上？
- 想想為何我不把model直接渲染到頁面，而是先獨立一個StatelessWidget呢？
- 接下來請繼續打開你的AI好朋友，我們來試著把Widget放到頁面中吧！
    - 線索 : `ListView.builder`、`ListTile`

## 討論No.5 : 選組Grouping (2026/12/3)
```
Bug Fix: Missing iOS Notification

Improvement and DevOps CICD: Fork PR Android CI broken(NSY-81) / Linux(NSY-79) / Revive macOS(NSY-13)

Feature: 通識講座(NSY-58)/成績總覽(NSY-12)/新地圖(NSY-11)/選課小助手行動版(NSY-88)

[Cloudflare / TypeScript] Worker / Backend: Discord Bot(NSY-89) / Notification in general(NSY-90)
```

#### git部分
- 先確認手邊的程式碼是最新的社團主倉庫版本！
    - 先 `git remote -v` 看看 `origin` 是不是 `nsysu-code-club/NSYSU-AP`
    - 記得先 `git fetch` 把最新進度拉下來，從最新的 **`master`** 切出自己的分支再開始寫
    - 完成後發 PR 的目標分支一樣選 **`master`**！


#### 1. Bug Fix：Missing iOS Notification
##### 為什麼 iOS 通知會「不見」？
- 思考 : iOS 跟 Android 不太一樣，通知收不到通常不是「完全沒寫」，而是**系統權限沒拿到**或**設定檔漏了一塊**
- 步驟 :
    - 步驟 1 : 檢查 iOS 設定檔有沒有允許背景推播？
        - 線索 : `ios/Runner/Info.plist`（找看看有沒有背景模式相關設定）、`Runner.entitlements`
    - 步驟 2 : 檢查程式啟動時，有沒有先初始化 Firebase 才去註冊推播？有沒有真的向使用者「跳窗要權限」？
        - 線索 : `lib/main.dart`、`lib/pages/home_page.dart`、`AppDelegate.swift`
    - 步驟 3 : 打開你的 AI 好朋友（摳ㄉㄟˉ斯、克勞德、反重力、格勞克）把這幾個檔案丟給他健檢一下，修完後拿實機或模擬器測看看有沒有順利跳通知！

#### 2. Improvement & DevOps CICD
##### 為何要做 DevOps？不是程式能跑就好嗎？
- 思考 : 如果 CI 壞了，或是漏掉某個平台，大家每次改完程式碼合進去都像在抽盲盒
- 此處開始請 discuss with your friends，把三個平台拆開來分析：

##### Fork PR Android CI broken (NSY-81)
- 思考 : 為什麼我們自己發 PR 的時候 Android CI 會過，但別人 Fork 發 PR 或 Dependabot 更新就會紅燈？
    - 提示 : GitHub Actions 為了安全，不會把「機密金鑰」交給外部 Fork PR！
- 步驟 :
    1. 去 `.github/workflows/ci.yml` 找看看 `build_android` 哪一步在解密金鑰
    2. 思考一下——CI 只是要確認「編譯不會爆」，真的需要正式上架用的簽章嗎？
    3. 讓 CI 在「沒有密碼」的時候自動跳過解密，並調整 `android/app/build.gradle` 改用 debug 簽章或無簽章完成編譯測試！

##### Linux (NSY-79)
- 思考 : Flutter 號稱跨平台，為什麼目前 `README.md` 的 Linux 還沒打勾？
- 步驟 :
    1.找一台 Linux，確認現有專案裡哪些套件（例如 Firebase、通知、WebView）在 Linux 不支援，記得加上平台判斷避免打開直接閃退
    2. 參考 `.github/workflows/ci.yml` 的 Windows / Android 寫法，補上 Linux 的建置流程與編譯環境安裝
    3. 確認綠燈編過後，把 `README.md` 的 Linux 勾起來！

##### Revive macOS (NSY-13)
- 思考 : `chore/devops-and-deps-update` 分支已經先幫 macOS 處理好一部分環境升版了，還缺什麼？
- 步驟 :
    1. 先看過現有 `macos/` 設定與 `chore/devops-and-deps-update` 改了什麼（部署版本、CocoaPods、桌面 WebView 進入點）
    2. 在 `.github/workflows/ci.yml` 補上 `build_macos` 的自動編譯檢查
    3. 確認 `cd.yml` 與 `macos/fastlane/` 的打包流程是否需要跟著更新，讓 macOS 正式復活！


#### 3. Feature 功能開發
- 先思考：**我的功能需不需要去爬學校網站？**
    - 需要爬蟲的（**通識講座 NSY-58**、**成績總覽 NSY-12**）走 **A 路線**
    - 偏畫面呈現與互動的（**新地圖 NSY-11**、**選課小助手行動版 NSY-88**）走 **B 路線**

##### A 路線：爬蟲 ＋ 畫面類（通識講座 NSY-58 / 成績總覽 NSY-12）
1. 參考 `packages/nsysu_crawler/docs/endpoint-catalog.md`，先用瀏覽器開發者工具（F12）找出學校系統打的是哪個網址、GET 還是 POST、回傳 HTML 還是 JSON？
2. 參考既有的 `...helpers / ...models / ...parsers` 架構，設計好要抓的資料欄位，並寫好解析邏輯與單元測試
3. 是時候展現 ~~Build~~ With AI 的設計啦～把 Model 交給 AI 幫你做出對應的 `Page` 與美美的 `StatelessWidget` 卡片，最後接上選單入口！

##### B 路線：互動 ＋ 體驗類（新地圖 NSY-11 / 選課小助手行動版 NSY-88）
1. 此處開始請 discuss with your friends——想清楚使用者在「手機小螢幕」上怎麼操作才不會卡手？
    - 提示 : 要用原生 Flutter 元件重刻、地圖套件，還是搭配 WebView？先看過原本的 `school_map_page.dart` 或 `constants.dart` 裡的網址
2. 打開你的 AI 好朋友，把想法跟操作動線描述給他，先做出第一版可互動的介面雛形
3. 接上現有資料與頁面導航，在手機模擬器上滑看看順不順暢！


#### 4. Worker 專案 `apcfwk1`
##### 為什麼要把東西搬上 Cloudflare Worker？
- 思考 : 如果把爬蟲直接寫在手機 App 裡，以後學校或高雄公車一改版，是不是又要重新打包送審等好幾天？
    - 而且 500 個學生同時查公車，叫每個人的手機各自去打學校，伺服器不就炸了嗎？
- 此處開始請跟 **AP 端組員** 先約好「API 要長什麼樣子（網址與 JSON 格式）」！

##### iBus API 改由 `apcfwk1` 寫並串接
- **Worker 端（`apcfwk1`）步驟**：
    1. 看看 `apcfwk1` 的 `src/app.ts`，了解請求怎麼進來（路由概念）
    2. 新增一支公車邏輯檔（如 `src/services/ibus.ts`），把原本 `bus_helper.dart` 拿 Token 和抓班次的邏輯用 TypeScript `fetch` 寫出來
    3. 新增公車路由（如 `src/routes/bus.ts`），實作 **「查 Cache → No-hit 才去抓 → 存 Cache → 回傳」**，並掛載到 `src/app.ts`
    4. 補上測試跑過 `npm test`，執行 `wrangler deploy` 部署上 Cloudflare 拿到正式網址！
- **AP 端（`NSYSU-AP`）步驟**：
    1. 修改 `packages/nsysu_crawler/lib/src/helpers/bus_helper.dart`，把原本直連 iBus+ 的網址換成 Worker 網址（UI 頁面不用改！）
    2. 更新對應測試與文件，跑過 `dart test` 確認資料正常顯示

##### Notification in general (NSY-90)
- 思考 : 為什麼我們不能把 Discord Bot Token 或 Webhook 網址直接寫死在 Flutter App 裡？
    - 提示 : APK / IPA 是可以被反編譯看光光的！
- 步驟 :
    1. Discuss with your friends——確認要透過這支系統通報什麼（App 內意見回饋？還是爬蟲壞掉自動回報？）
    2. 在 Cloudflare Worker 開一個接收回報的 API 端點，將機密的金鑰／Webhook 藏在 Cloudflare 環境變數，整理好格式後轉發到 Discord
    3. 回到 `NSYSU-AP`，將回報入口（例如 `setting_page.dart` 或錯誤回報流程）串接到 Worker 端點，測試 Discord 頻道有沒有順利收到通知！