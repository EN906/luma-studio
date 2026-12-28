# Luma 映室 · Luma Studio

**[開啟中文版](https://luma-en906.idealhymn4096.chatgpt.site/?lang=zh)　·　[Open in English](https://luma-en906.idealhymn4096.chatgpt.site/?lang=en)**

[中文使用指南](#中文)　|　[English guide](#english)　|　[回報問題 · Issues](https://github.com/EN906/luma-studio/issues)

Luma 映室是為 iPhone 設計的網頁相片編輯器。可以替街景套用底片色調、修復望遠照片中的細節，或只圈選一小片水面調整倒影。照片在裝置上處理，可直接從 Safari 加到主畫面。

Luma Studio is a web photo editor for iPhone. Give a street scene a film look, refine a distant subject or trace a patch of water to edit just its reflection. Photos are processed on your device. Add Luma to your Home Screen from Safari.

**EN906 · 1.1**　[照片調校舊版 · Photo Retune](https://en906.github.io/photo-frame/)

這裡提供使用指南、網站連結與問題回報。舊版暫停開發，原網址保留。新版開發原始碼暫不公開。

This repository hosts the guide, links and issue tracker. Development has moved from Photo Retune to Luma. The original site remains available. Luma’s development source is private.

---

## 中文

[第一次使用](#第一次使用) · [預覽與比較](#預覽與比較) · [調色](#調色與風格) · [望遠](#數位放大修復) · [水面與倒影](#水面與倒影) · [玻璃與白平衡](#玻璃反光與白平衡) · [散景](#散景與對焦) · [相框與文字](#相框文字與浮水印) · [批次](#配方與批次編輯) · [輸出](#原尺寸輸出與儲存) · [離線](#離線使用與更新) · [常見問題](#常見問題) · [隱私與授權](#隱私與授權)

### 第一次使用

1. 用 iPhone 的 Safari/Google 開啟 [Luma 映室](https://luma-en906.idealhymn4096.chatgpt.site/)。想從主畫面開啟，點「分享」後選「加入主畫面」。如果看到「以網頁 App 打開」，保持開啟再點「加入」。
2. 首頁的海岸列車是示範圖，拍攝參數僅供排版參考。可以先試濾鏡，想存成品時請點「匯入照片」，從相簿選一張或多張原始照片。
3. 先在「修復」校正偏色或處理模糊，再到「風格」選底色、「濾鏡」挑效果、「調整」微調明暗。這些步驟都能跳過，新照片預設不加框。
4. 到「輸出」確認像素尺寸和格式，點「輸出這張」。成品出現後再點「存到相簿」，從分享選單選「儲存影像」。

**切換語言與外觀**　點齒輪開啟「映室設定」。深色、淺色及跟隨系統會立即生效。「下次開啟的語言」可選繁體中文或 English，先輸出手上的照片再重新開啟。只想讀另一種語言的說明，請點 [English](#english)。

### 預覽與比較

- **看修改差異**　使用「按住看原圖」暫時看原照，放開回到編輯結果。點「前後比較」可左右拖動分隔線，對準同一處檢查。想單獨比較修復，請用「按住看修復前」，其他色彩與版面會留下。
- **看細節**　兩指縮放、連點兩下或按加減鍵，預覽最多放大 8 倍。放大後用一指移動，塗抹期間改用兩指移動。放大預覽不會改變輸出尺寸。
- **看曝光**　點直方圖圖示。左、右兩個百分比分別表示預覽中至少一個色彩通道碰到最暗或最亮值的像素比例。若天空變成整片白色，先試著降低亮部，再看雲層是否仍有紋理。直方圖取自縮小的預覽，適合做快速判斷。

### 調色與風格

**風格** 有 14 種選擇，另有「原樣」。「膚色底調」主要改變皮膚底色，「氛圍」影響整張照片。人像可從「蜂蜜」開始，再看白衣和臉頰是否偏黃。風格會先套用，之後再疊上濾鏡和手動調整。

**濾鏡** 有 26 款模擬效果，另有「原色」。可從精選、德味、相機、底片和 CCD 挑選。用強度控制配方的色彩、顆粒、光暈與暗角。「場景適應」會依照片明暗和色彩調整配方。多數配方預設為 65%，德味為 25%。同一組照片需要固定色調時可設為 0%。選回「原色」仍保留風格和手動調整。

**調整** 可分開控制曝光、對比、飽和度與色溫。「色彩分級」可分別替暗部、中間調和亮部上色。「天空與地景」能分別調整天空與地面，先用「按住看天空範圍」檢查山稜和屋頂有沒有被誤選。質感和日期戳記也在這一頁。

| 拍攝情境 | 建議起點 | 放大檢查 |
| --- | --- | --- |
| 海邊日落 | 試「夕映」，再到「天空與地景」微降天空曝光 | 太陽周圍還有沒有色階，岸邊是否過暗 |
| 陰天街景 | 試「晨霧」，想要黑白則從「墨影」開始 | 灰牆和天空能否分出層次 |
| 室內人像 | 「膚色底調」搭配低強度「人像負片」 | 臉頰、嘴唇與白衣是否自然 |
| 夜間霓虹 | 試「夜燈柔暈」，先少加顆粒 | 招牌細字是否被光暈蓋過 |

這些效果模擬相機和底片的視覺特徵，拍攝光線、手機原有的降噪與銳化都會影響結果。

### 數位放大修復

到「修復」找到「數位放大修復」。先選模式，再點「點選主體看原尺寸」，在照片上點要檢查的位置，拖動分隔線對照局部。這個預覽單獨顯示望遠修復，最終色彩和相框請回主預覽確認。

| 模式 | 適合的照片 | 使用方式 |
| --- | --- | --- |
| 保真 | 建築、白天景物、輪廓清楚的照片 | 不啟用 AI，先少量降噪，觀察直線邊緣 |
| 文字保真 | 路牌、包裝、文件 | 不啟用 AI，調整「筆畫保護」，留意相鄰細筆畫有沒有連在一起 |
| 自然 | 一般手持遠景、旅行照片 | 依鏡頭資料和模糊程度調整 AI 參與量 |
| 極限望遠 | 數位放大後明顯鬆散的遠景 | 加強細節推估，對照欄杆、樹葉和屋瓦，出現重複紋理就退回「自然」 |

「修復倍率」描述要處理的模糊尺度，不能直接填入相機的 10× 或 25× 當作校正值。若暗部有彩色斑點，先調「色噪抑制」。只有主體需要加強時，可以限制 AI 範圍。**人名、門牌和數字請對照原圖。** 已經糊成一團的筆畫，AI 可能補錯。

### 水面與倒影

在「修復」打開「水面與倒影」。先選要處理的區域，再選效果。青色覆蓋顯示作用範圍，完成編輯後會隱藏。

- **水岸分層**　適合水平湖岸。選效果後在照片上點水岸線，線下套用。用「塗抹」補選，或「擦除」保護船和岸邊。移動水岸線會保留原來的筆畫。
- **局部**　適合彎曲河道或地面水窪。用「圈選」沿邊緣畫一圈，放手後填滿，也可用「塗抹」補細節。沒有選區時不會改變影像。畫錯可按「退一筆」或「清除筆畫」。
- **全圖**　修復作用於整張照片，適合滿版水面。可擦除需要保護的區域。合成倒影仍只會出現在倒影軸下方。

「水面」抑制亮斑並保留波紋，「鏡面」沿水平方向柔化波浪。「倒影」會把軸上方的景物鏡射到下方，是合成效果。局部倒影預設從選區頂端開始，也可點「點選倒影軸」指定位置。展開「羽化、反光與水波」可調整邊緣、反光抑制、平滑和倒影水波。

**範例｜保留岸邊小船，只讓湖中央平靜一點**

1. 第一層選「水岸分層」和「水面」，點出岸線，按「完成」。再用「擦除」沿小船和碼頭塗過。
2. 點「＋ 新增層」，在新層選「局部」與「鏡面」。用「圈選」框出湖中央，避開船身，按「完成」。
3. 降低「本層強度」，逐步增加「邊緣羽化」。點「隱藏此層」比較水波和接縫，再點「顯示此層」。
4. 需要額外倒影時，再加一層局部選區。對準岸線設定倒影軸，讓建築物和倒影的底部相接。

每張照片最多四層，依序疊加。切換圖層不會重排順序。完全過曝的水面無法還原已消失的景物。

### 玻璃反光與白平衡

隔著車窗拍照時，到「修復」的「玻璃反光」先試「自動去反光」，慢慢提高強度，觀察窗外本來就有的燈光。仍有室內燈影時，用「塗掉倒影」只塗殘留的亮斑，再按「塗掉」。局部填補會依周圍影像推測內容，請避開人臉和重要文字。

若整張偏藍或偏黃，可先用白平衡「自動」，或在照片上點一處本來應是白色或灰色、仍看得見紋理的物體。霓虹燈下的人像可試皮膚取樣，再限制校正範圍，保留背景的彩色燈光。

### 散景與對焦

開啟「散景」，點照片中希望清楚的主體。模擬光圈可從 f/0.95 調到 f/16，數字越小，背景通常越模糊。建議先從 f/4 看起。若耳朵、頭髮或眼鏡框一起模糊，先擴大「清楚範圍」，再用筆刷補回清楚區域。前景遮擋多時，也能調整前景模糊和光斑形狀。

### 相框文字與浮水印

- **照片**　確認相機、鏡頭、焦距、光圈、快門、ISO 和拍攝日期。若通訊軟體轉傳後遺失拍攝資訊，優先重新匯入原檔，或只補上確定的欄位。
- **相框**　打開畫框開關，從模糊背景、資訊條、底片、CCD、相紙和簡約邊框六款選擇。想保留純照片就關閉開關。
- **文字**　用參數欄位組合機型、焦距和曝光資料。資訊條、底片及 CCD 有固定排版，想自由調位置可改用相紙或簡約邊框。
- **浮水印**　不加框也能在照片上放文字、拍攝參數或圖案。分享前放大四角，確認浮水印和日期沒有壓住主體。

### 配方與批次編輯

點書籤圖示開啟「我的配方」，輸入名稱後儲存，最多 24 組。之後選另一張照片，點配方名稱即可套用。配方包含風格、濾鏡和調整，照片、文字與局部選區不會一起儲存。

一次最多可加入 30 張照片。匯入多張時，點縮圖切換，每張各自保留本次調整。要統一整組外觀，到「照片」的「多張照片」把本張調整套用到其他照片。水面選區和玻璃填補依照片分開，套用後請逐張檢查。若只想複製顏色，使用配方即可。

改動項目旁的 ↺ 可還原單項，區塊的「重設」只重設該區。「輸出」底部可重設整張照片。若提示列出現「復原」，可立即撤回剛才的操作。

### 原尺寸輸出與儲存

「輸出」分頁設定檔案規格，頂端的「輸出這張」或「全部輸出」才會產生成品。每次重新開啟預設使用原尺寸，預覽用的縮圖不會取代原檔。

| 選項 | 實際結果 |
| --- | --- |
| 長邊選「原圖」 | 例如匯入 8064 × 6048，無框時維持相同像素。加框時相片保留原尺寸，成品會更大 |
| 2048、3072、4096 | 控制整張成品的長邊，包含相框。無框且原圖較小時不會放大 |
| JPG | 品質預設 100，檔案仍經有損壓縮。適合一般相簿與分享 |
| PNG | 無損儲存編輯後的像素，檔案通常較大。適合保留調整結果再加工 |
| 色彩與拍攝資訊 | 在支援的裝置可選自動、Display P3 或 sRGB。可分別檢查拍攝資訊與位置是否寫入 |

選過較小尺寸後，可點「恢復原尺寸與最高品質」。輸出前看預估像素，完成後核對成品下方的實際尺寸、格式和檔案大小。若超過裝置上限，請先移除外框、一次處理一張，或自行選擇較短長邊。程式不會為了完成輸出而自動縮圖。

**HDR 與原尺寸是兩件事。** 調色、修復、加浮水印或使用 CCD 畫框後，預設不沿用原始 JPG 的 HDR 增益圖。強制沿用可能讓亮度和新色調不一致。保留像素尺寸也不保證保留原檔的位元深度、HDR 或所有拍攝資訊。

iPhone 上點「存到相簿」再選「儲存影像」，多張可用「全部存到相簿」。瀏覽器不支援檔案分享時，改用「下載這張」或「全部下載」。**關閉頁面前請先確認成品已存進相簿或檔案。**

### 離線使用與更新

第一次請連網開啟，在設定中確認「基本工具已可離線使用」。若從主畫面使用，也請從該圖示開啟並確認一次。景深、玻璃反光和局部填補模型可個別下載，或點「下載離線模型」，三項合計約 65 MB。等各列顯示「已儲存」再離線。

AI 望遠、景深和玻璃模型需要可用的 WebGL 2。空間不足時，瀏覽器可能清除快取。移除離線模型不會刪除照片或配方。更新時先存好成品，連網開啟一次，關閉所有 Luma 分頁和主畫面視窗，再重新開啟。

### 常見問題

- **找不到輸出按鈕？** 示範圖用來試效果，匯入自己的照片後才會顯示「輸出這張」。
- **看起來變糊？** 先核對相簿裡的像素和「輸出」選項。尺寸相同但細節太柔時，逐一關閉磨皮、柔光、散景和降噪，找出影響最大的設定。若只在傳送後變糊，請比對傳送前的成品。
- **局部倒影沒有出現？** 確認選到正確圖層、已顯示、本層強度大於零，而且選區有一部分位於倒影軸下方。
- **匯入失敗或無法使用 AI？** 照片格式支援取決於瀏覽器，可試 JPG 或 PNG。模型請連網下載，望遠可先用不需 AI 的「保真」或「文字保真」。
- **舊版的配方在哪裡？** 新舊站分開儲存資料，偏好與配方不會自動移轉。[照片調校舊版](https://en906.github.io/photo-frame/) 仍可開啟，後續更新集中在 Luma。

### 隱私與授權

相片及修復運算留在裝置上。連線載入網站、字型與模型會產生一般網路請求。瀏覽器可保存偏好、配方、標誌和浮水印，但不會把正在編輯的照片和筆畫自動存成專案。清除網站資料會移除這些本機設定。

公開分享前，請在「輸出」檢查「寫入位置」，也要看畫面上是否印有地名或日期。隱藏框內文字並不會移除檔案裡的定位資料。

Luma 映室由 EN906 維護。網頁版沿用照片調校的影像處理核心，使用 exifr 讀取拍攝資料、Real-ESRGAN 處理望遠細節、Depth Anything V2 Small 估算景深、LaMa 填補局部。各元件、模型與字型依各自授權使用。

[隱私權政策](https://luma-en906.idealhymn4096.chatgpt.site/privacy.html) · [元件與授權全文](https://luma-en906.idealhymn4096.chatgpt.site/licenses.html) · [回報問題](https://github.com/EN906/luma-studio/issues) · [舊版專案](https://github.com/EN906/photo-frame)

回報問題時請附上裝置、系統版本、原始尺寸、操作步驟和輸出設定。公開討論區請避開可辨識個資、地址與定位資訊。

---

## English

[Quick start](#quick-start) · [Preview](#preview-and-compare) · [Color](#color-and-style) · [Zoom](#digital-zoom-repair) · [Water](#water-and-reflections) · [Glass](#glass-and-white-balance) · [Blur](#blur-and-focus) · [Frames](#frames-text-and-watermarks) · [Batch editing](#recipes-and-batch-editing) · [Export](#full-resolution-export) · [Offline](#offline-use-and-updates) · [Troubleshooting](#troubleshooting) · [Privacy](#privacy-and-credits)

### Quick start

1. Open [Luma Studio in English](https://luma-en906.idealhymn4096.chatgpt.site/?lang=en) in Safari/Google on your iPhone. To launch it from your Home Screen, tap **Share**, choose **Add to Home Screen**, then tap **Add**. If Safari offers **Open as Web App**, leave it on.
2. Try a look on the sample coastal train. The image is generated and the camera settings are examples. Tap **Import photos** to edit and save your own pictures. Start with originals from your photo library when possible.
3. Use **Fix** for color casts or soft details. Choose a base in **Style**, try a look in **Filters**, then fine-tune the light in **Adjust**. Skip any step you don’t need. New photos start without a frame.
4. Check the pixel dimensions and format in **Export**. Tap **Export photo**, then **Save to Photos** and **Save Image** in the share sheet.

**Language and appearance**　Tap the gear to open **Studio settings**. Dark, Light and System take effect immediately. Choose English or 繁體中文 under **Language at next launch**. Save your edits before reopening. To read this guide in Chinese, jump to [繁體中文](#繁體中文).

### Preview and compare

- **Check a change.** Press and hold the original-view button to see the untouched image. Release to return to your edit. Tap **Compare** and drag the divider across a detail. In **Fix**, use **Hold for before** to compare the repair while keeping your other color and layout choices.
- **Inspect a detail.** Pinch, double-tap or use the zoom controls to enlarge the preview up to 8×. Drag with one finger to pan, or two while painting. Preview magnification has no effect on export size.
- **Read the histogram.** The left and right percentages show how many preview pixels reach the dark or bright limit in at least one color channel. If clouds look flat white, lower the highlights and see whether any texture returns. The histogram uses a smaller preview, so the numbers are approximate.

### Color and style

**Style** offers 14 styles plus **As shot**. Skin undertones mainly affect complexion. Mood styles affect the whole scene. For a portrait, try **Honey** and check whether cheeks or white clothes look too warm. Style is applied before the filter and manual adjustments.

**Filters** offers 26 looks plus **Original**, grouped under Picks, Classic, Camera, Film and CCD. Strength controls the look’s color and effects, including grain, glow and vignetting. **Adapt to scene** responds to light and color. It starts at 65% for most looks and 25% for Classic. Set it to 0% for a fixed treatment across a series. Switching back to Original keeps your style and manual edits.

**Adjust** controls exposure, contrast, saturation and temperature. Use **Color grading** to tint shadows, midtones and highlights separately. In **Sky and land**, hold the sky preview button to check rooflines and ridges before editing the sky and ground independently. Texture controls and the date stamp are here too.

| Scene | Starting point | What to check |
| --- | --- | --- |
| Sunset on the coast | Try Afterglow, then lower sky exposure slightly | Gradations around the sun and detail along the shore |
| Overcast street | Try Mist for soft color or Ink for monochrome | Separation between gray walls and sky |
| Indoor portrait | Pair a skin undertone with a subtle Portrait Print filter | Cheeks, lips and white clothing |
| Neon at night | Start with Night Halation and little extra grain | Small lettering around glowing signs |

These looks approximate camera and film characteristics. Lighting, in-camera noise reduction and sharpening all affect the result.

### Digital zoom repair

Open **Fix** and find **Digital zoom repair**. Choose a mode, select **Tap a subject to see it at full size**, then tap the area you want to inspect. Drag the divider across the detail. This close-up isolates the zoom repair. Check color and framing in the main preview.

| Mode | Best for | What to try |
| --- | --- | --- |
| Faithful | Buildings, daylight scenes and distinct outlines | Uses no AI. Start with light noise reduction and inspect straight edges |
| Text | Signs, labels and documents | Uses no AI. Adjust **Protect strokes** until adjacent strokes stay separate |
| Natural | Travel photos and handheld distant subjects | Varies the amount of AI processing according to lens information and blur |
| Extreme zoom | Distant scenes with very soft detail | Check railings, leaves and tiles for repeated patterns. Switch back to Natural if texture looks artificial |

**Repair scale** describes the scale of blur being treated. For a photo shot at 10× or 25×, start with the scale Luma suggests. For colored speckles in shadows, start with **Color noise**. You can limit AI processing to the subject. **Check names, street numbers and other critical text against the original.** If a stroke has disappeared, the model may guess it incorrectly.

### Water and reflections

Open **Fix** and find **Water & reflections**. Choose an area, then an effect. A turquoise overlay shows the selection during editing and disappears when you finish.

- **Shore** works well for a level shoreline. Select an effect, then tap the waterline. The effect applies below it. Paint to add areas or erase to protect a boat or pier. Moving the line keeps your marks.
- **Local** suits winding rivers and puddles. Trace an area with **Lasso** and release to fill it, or use **Paint** for small details. An empty selection changes no pixels. Use **Undo stroke** for the last mark or **Clear marks** to start over on this layer.
- **Full** applies repairs across the image. Erase areas you want to protect. A synthetic reflection still appears only below its axis.

**Water** reduces glare while preserving ripples. **Mirror** smooths waves horizontally. **Reflection** creates a synthetic reflection from the scene above the axis. In Local mode the axis starts at the top of the selection. Use **Set axis** to place it yourself. Expand **Feather, glare and waves** to refine the edge, glare, smoothing and waves.

**Example · Smooth the middle of a lake while keeping a boat sharp**

1. On the first layer choose **Shore** and **Water**. Tap the shoreline and finish. Use **Erase** over the boat and pier.
2. Tap **+ Layer**. On the new layer choose **Local** and **Mirror**. Use **Lasso** to outline the middle of the lake, avoiding the boat.
3. Reduce **Layer mix** and increase **Feather** gradually. Toggle **Hide** and **Show** to compare the waves and edges.
4. To add a reflection, use another local layer. Set the axis where the buildings meet the shoreline.

Each photo supports up to four layers, applied in order. Selecting a layer does not reorder it. No setting can recover detail lost to completely blown highlights.

### Glass and white balance

For a photo taken through a window, start in **Fix** with **Auto remove** under glass reflections. Raise the amount gradually and watch the lights outside the window. If an indoor reflection remains, use **Paint out** on the remaining patch and apply the fill. The fill estimates missing content from nearby pixels. Avoid faces and important text.

For a blue or yellow cast, try automatic white balance or sample a white or gray object that still has visible texture. For a portrait under neon lights, sample skin and limit the correction to the affected area to retain the colors in the background.

### Blur and focus

Open **Blur** and tap the subject you want to keep sharp. The simulated aperture ranges from f/0.95 to f/16. Smaller numbers generally give a softer background. Try f/4 first. If ears, hair or glasses go soft, widen **Sharp range**, then use the brush to restore missed edges. You can also adjust foreground blur and the shape of out-of-focus highlights.

### Frames, text and watermarks

- **Photo** shows the camera, lens, focal length, aperture, shutter speed, ISO and date when available. If a messaging app removed the metadata, import the original or fill in only the fields you know.
- **Frame** offers six layouts. Turn it on and choose Blurred backdrop, Info bar, Film, CCD, Instant paper or Simple border. Turn it off to keep the photo borderless.
- **Text** lets you combine camera settings with your own captions. Info bar, Film and CCD use fixed arrangements. Try Instant paper or Simple border for more control over placement.
- **Mark** adds text, camera settings or a graphic even without a frame. Check the corners at full size so a mark or date does not cover your subject.

### Recipes and batch editing

Tap the bookmark, give your recipe a name and save it. You can keep up to 24 recipes on this device. Tap a recipe name to apply it to another photo. Recipes include the filter, adjustments and style. They leave photos, text and masks out.

Add up to 30 photos and tap thumbnails to switch between them. Each keeps its edits during the session. In **Photo**, use the multi-photo option to copy the current adjustments to the other images. Water selections and glass fills stay with their own photos. Review each image after copying. For color alone, use a recipe.

Tap ↺ beside a changed control to restore just that setting. A section reset applies to that group. The bottom of **Export** lets you reset the entire photo. Where an **Undo** message appears, tap it promptly to reverse the action.

### Full resolution export

Use **Export** to set the file options, then tap **Export photo** or **Export all** at the top. Each new session starts at full size. Luma renders from the original file, keeping the small preview separate.

| Option | Result |
| --- | --- |
| Long edge set to **Full** | An 8064 × 6048 original stays at those dimensions without a frame. A frame adds pixels around the original image |
| 2048, 3072 or 4096 | Sets the long edge of the whole output, including the frame. Smaller unframed images stay at their original size |
| JPG | Defaults to quality 100. Compression is still lossy. Convenient for photo libraries and sharing |
| PNG | Stores the edited pixels losslessly. Typically larger, useful if you plan to edit again |
| Color and metadata | Choose Auto, Display P3 or sRGB on supported devices. Review shooting details and location separately |

After selecting a smaller size, tap **Restore full size and quality** to return to the original dimensions. Check the dimensions before export, then verify the actual size, format and file size below the result. If a device cannot handle the requested size, remove the frame, process one photo at a time or choose a shorter long edge. Luma does not silently reduce resolution to finish the export.

**HDR and pixel dimensions are separate.** After color edits, repairs, a watermark or a CCD frame, Luma skips the original JPG HDR gain map by default. Forcing it back on can give unexpected brightness. Keeping the pixel dimensions does not guarantee the original bit depth, HDR or every metadata field.

On iPhone, tap **Save to Photos** and choose **Save Image**. For multiple results use **Save all**. If file sharing is unavailable, use **Download** or **Download all**. **Check that the files are in Photos or Files before closing the page.**

### Offline use and updates

Open Luma while connected and look in Studio settings for **Essential tools are available offline**. If you launch from the Home Screen, check there too. Save Depth, Reflection and Inpainting individually or choose **Save models offline** for all three, about 65 MB in total. Wait until each row says **Saved**.

AI zoom, depth and glass models need WebGL 2. The browser can clear cached files when space is low. Removing models leaves photos and recipes alone. To pick up an update, save your work, open Luma online, close all Luma tabs and Home Screen windows, then reopen it.

### Troubleshooting

- **No export button?** The sample is for trying effects. Import your own picture to see **Export photo**.
- **A result looks soft?** Compare the saved dimensions with the export settings. If they match, turn off smoothing, glow, blur and noise reduction one at a time. If only a shared copy looks soft, check the file from before it was sent.
- **No local reflection?** Check that the right layer is visible, its mix is above zero and part of the selection lies below the reflection axis.
- **Import or AI unavailable?** Image support depends on browser decoding. Try JPG or PNG. Download models while online, or use Faithful or Text for zoom repair without AI.
- **Where are my old recipes?** The two sites keep their own settings. Recipes and preferences do not migrate automatically. [Photo Retune](https://en906.github.io/photo-frame/) remains available. Development continues in Luma.

### Privacy and credits

The editor processes photos on your device. Loading the site, fonts and models makes ordinary network requests. The browser can retain preferences, recipes, logos and watermarks. It does not automatically save an editable project with your photos and brush strokes. Clearing site data removes local settings.

Before posting, review **Write location** in **Export** and look for visible place names or dates. Hiding frame text does not strip location metadata.

EN906 maintains Luma Studio, which builds on Photo Retune’s image processing. Components include exifr for camera metadata, Real-ESRGAN for zoom detail, Depth Anything V2 Small for depth estimation and LaMa for local fills. Components, models and fonts keep their respective licenses.

[Privacy](https://luma-en906.idealhymn4096.chatgpt.site/privacy.html#english) · [Components and licenses](https://luma-en906.idealhymn4096.chatgpt.site/licenses.html) · [Report an issue](https://github.com/EN906/luma-studio/issues) · [Original project](https://github.com/EN906/photo-frame)

When reporting a problem, include your device, system version, original dimensions, steps and export settings. Keep personal information, addresses and location metadata out of public reports.
