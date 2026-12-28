# 小行星軌道數據探究平台 | Asteroid Orbit Explorer

## 🔗 [點這裡直接開啟網頁 | Open the web app](https://xun73.github.io/asteroid_classification/)

https://xun73.github.io/asteroid_classification/

不用安裝，用電腦或平板的瀏覽器就能使用。<br>
No installation needed. It runs in the browser on a computer or tablet.

[中文說明](#中文說明) | [English](#english)

---

## 中文說明

這是一個專為高中地球科學教學設計的互動式大數據探究工具。本平台能處理來自國際小行星中心 (Minor Planet Center, MPC) 的原始數據，讓學生透過動態視覺化圖表，深入探索太陽系小行星的軌道特性與族群分佈。

### 🌟 程式特色

1.  **多維度大數據分析**：
    - 支援解析 MPC 的 `MPCORB.DAT` 格式數據，以及 `CometEls.txt` 彗星軌道檔。
    - 可針對小行星的半長軸 (a)、離心率 (e)、軌道傾角 (i) 以及絕對星等 (H) 等關鍵參數進行自由配對。

2.  **專業級動態視覺化**：
    - 整合 **Plotly.js** 高效能繪圖庫，即使處理上萬筆小行星數據仍能保持極佳的互動流暢度。
    - 支援區域縮放、拖曳平移與數據點資訊即時顯示（Hover Data）。
    - 軌道俯視圖：以當天日期推算行星、小行星與彗星的位置，並投影到黃道面。

3.  **地科教學導向設計**：
    - 內建小行星族群自動分類系統，可快速辨識：
        - **NEA (近地小行星)**
        - **Main Belt (主小行星帶)**
        - **Trojans (特洛伊群)**
        - **TNO (海王星外天體)**
    - 可依族群上色與篩選；天體太多時會優先畫出稀少族群。
    - 木星特洛伊依與木星的黃經差分為 L4（希臘營）與 L5（特洛伊營）。
    - 分類依目前軌道的 a、e、i 範圍粗略判斷；正式的小行星族須以固有軌道根數分析，因此會混入部分背景小行星。
    - 透過圖表互動，學生可直觀觀察到「柯克伍德空隙 (Kirkwood Gaps)」等複雜的軌道共振現象。

4.  **高效能本地處理 (Client-side)**：
    - 採用純客戶端處理技術，檔案讀取與運算皆在使用者瀏覽器中完成。
    - 介面會依瀏覽器語言自動顯示繁體中文或英文，也可以按右上角的按鈕切換。
    - 無須安裝任何軟體，建議使用電腦或平板（不適合手機的小螢幕）。

### 🚀 操作流程

1.  開啟[線上版](https://xun73.github.io/asteroid_classification/)，會自動載入示範資料（約 3 萬顆小行星），也可以切換成彗星示範資料。教室沒有網路時，請先下載整個專案，再開啟 `index.html`。
2.  設定您想探究的 X 軸與 Y 軸參數。
3.  根據需求篩選族群或調整顏色模式，展開科學探究。
4.  想看完整資料時，前往 [MPC 官方下載區](https://www.minorplanetcenter.net/data) 取得 `MPCORB.DAT`（約 300 MB），再拖曳到網頁上。

### 📁 離線使用的必要檔案

請把整個資料夾一起複製，只複製 `index.html` 會無法使用：

- `index.html`：主程式
- `libs/`：繪圖與版面程式庫
- `data/`：示範資料。小行星取自 `MPCORB.DAT`，主帶抽樣、稀少族群優先保留，因此點的疏密不代表真實比例

### 🛠 技術架構
- **Core**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Visualization**: Plotly.js
- **Data Source**: Minor Planet Center (MPC)

### 👨‍🏫 作者資訊
**吳秉勳 (Bing-Syun Wu)**
台中市立惠文高中 地球科學科
專注於將科學數據轉化為具備啟發性的教育工具。

---

## English

An interactive data exploration tool for high school Earth science classes. It reads raw data from the Minor Planet Center (MPC) and lets students explore the orbits and classes of asteroids through interactive charts.

### 🌟 Features

1.  **Explore large datasets**
    - Reads the MPC `MPCORB.DAT` format and the comet orbit file `CometEls.txt`.
    - Plot any pairing of key parameters, such as semi-major axis (a), eccentricity (e), inclination (i) and absolute magnitude (H).

2.  **Interactive charts**
    - Built with **Plotly.js**, with zooming, panning and details on hover.
    - Top-down orbit view: estimates today's positions of planets, asteroids and comets, projected onto the ecliptic plane.

3.  **Designed for teaching**
    - Classifies objects automatically, including:
        - **NEAs** (near-Earth asteroids)
        - **Main Belt** asteroids
        - **Trojans**
        - **TNOs** (trans-Neptunian objects)
    - Color and filter by class. When there are too many objects to draw, rare classes are drawn first.
    - Jupiter Trojans are split into L4 (Greek camp) and L5 (Trojan camp) by their difference in ecliptic longitude from Jupiter.
    - Classes are rough estimates based on ranges of the current a, e and i. Formal asteroid families are identified using proper orbital elements, so some background asteroids will be included here.
    - Students can see orbital resonance effects such as the Kirkwood gaps directly in the charts.

4.  **Runs entirely in your browser**
    - Files are read and processed on your own device and are not uploaded.
    - The interface is in Traditional Chinese or English, chosen from the browser language. You can also switch with the button at the top right.
    - Best on a computer or tablet; not suited to phone screens.

### 🚀 How to use

1.  Open the [web app](https://xun73.github.io/asteroid_classification/). Demo data (about 30,000 asteroids) loads automatically, and you can switch to the comet demo data. For a classroom without internet access, download the whole project first and open `index.html`.
2.  Choose the parameters for the X and Y axes.
3.  Filter by class or change the color mode, and start exploring.
4.  To see the full dataset, get `MPCORB.DAT` (about 300 MB) from the [MPC data page](https://www.minorplanetcenter.net/data) and drag it onto the page.

### 📁 Files needed for offline use

Copy the whole folder. `index.html` will not work on its own.

- `index.html`: the main program
- `libs/`: charting and styling libraries
- `data/`: demo data. The asteroids come from `MPCORB.DAT`; the main belt is sampled and rare classes are kept first, so the density of points does not show true proportions.

### 🛠 Built with
- **Core**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Visualization**: Plotly.js
- **Data source**: Minor Planet Center (MPC)

### 👨‍🏫 Author
**Bing-Syun Wu (吳秉勳)**
Earth Science Teacher, Taichung Municipal Hui-Wen High School, Taiwan
