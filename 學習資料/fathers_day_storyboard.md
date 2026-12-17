# AI 短劇分鏡腳本：《一個父親的一天》（Google Flow 2 分鐘版）

## 1. 專案基本資訊 (Project Overview)

- **片名**：《一個父親的一天》（A Father's Day）
- **片長**：**2 分鐘（120 秒）**，共 12 個分鏡，**每個分鏡固定 10 秒**
- **製作工具**：**Google Flow**（使用 Ingredients 角色參考圖 + 10 秒連續運鏡與原生環境音提示詞）
- **畫面比例**：16:9（寫實電影感寬銀幕）
- **視覺風格**：寫實台灣生活電影感（Taiwanese Realistic Slice-of-Life Drama）、自然光影變化（晨光 → 辦公室冷白光 → 夜晚路燈與超商亮白光 → 居家暖黃光）、35mm 鏡頭質感
- **主題核心**：刻畫一位 50 歲台灣父親平凡卻充滿重擔的一天——從清晨出門、職場奔波、捨不得多花錢買麵包的節儉與沉默，到深夜回家獨自吃著桌上便當、洗漱後在晚上十一點入睡的背影，呈現無聲卻深沉的父愛與責任。
- **配樂與音效基調**：極簡寫實環境音為主（鬧鐘、水聲、機車引擎、鍵盤聲、刷卡聲、電視聲、吹風機聲），搭配內斂溫柔的單音鋼琴與大提琴點綴。

---

## 2. 角色設定與 Google Flow 一致性錨點 (Character Profile)

> [!TIP]
> **Google Flow 雙造型素材建議**：由於本片橫跨「日間職場」與「深夜居家」，建議在 Google Flow 的 **Ingredients** 中建立兩個角色變體：
> 1. `@Father_Work`（日間上班造型：素色深藍灰 Polo 衫或休閒襯衫、深色長褲——**右後口袋放有略顯舊的深棕色皮夾**、深色斜背電腦包）
> 2. `@Father_Home`（清晨與深夜居家造型：淺灰棉質圓領短袖居家服與深灰棉質長褲）

### 主角詳細規格
- **基本資料**：50 歲台灣男性（父親），身形略微厚實微胖、雙鬢夾雜些許白髮，眼神溫厚沉穩，眉宇間帶著中年人的責任感與一絲疲憊。
- **共用英文角色錨點（Character Prompt Anchor）**：
  - 上班造型 `@Father_Work`：`A 50-year-old Taiwanese father with short salt-and-pepper hair, slightly tired yet gentle eyes, natural facial lines, wearing a neat dark slate-blue collared polo shirt, dark charcoal trousers (with a worn brown leather wallet in the right back pocket), and carrying a black laptop shoulder bag.`
  - 居家造型 `@Father_Home`：`The same 50-year-old Taiwanese father with short salt-and-pepper hair, wearing a comfortable plain light-grey cotton t-shirt and dark grey lounge pants.`

---

## 3. 故事結構與時間軸總覽 (120s Story Arc)

| 鏡號 | 時間軸 | 劇情內容 | 場景與光影基調 |
| :--- | :--- | :--- | :--- |
| **Shot 01** | 00:00–00:10 | 早晨起床、浴室刷牙洗臉 | 臥室微亮晨光 → 浴室冷白燈 |
| **Shot 02** | 00:10–00:20 | 餐桌吃早餐、拿著電腦包出門 | 台灣公寓客廳清晨自然光 |
| **Shot 03** | 00:20–00:30 | 騎摩托車前往並駛入公司地下停車場 | 早晨街道陽光 → 昏暗地下停車場 |
| **Shot 04** | 00:30–00:40 | 辦公桌前敲擊鍵盤、看著螢幕打字 | 辦公室日光燈、螢幕藍白反光 |
| **Shot 05** | 00:40–00:50 | 中午在自己座位上吃便當、隨後趴著午睡 | 午休微暗的辦公室光線 |
| **Shot 06** | 00:50–01:00 | 下午與同事在會議室開一小時會、疲倦走回座位 | 玻璃會議室冷光 → 辦公區 |
| **Shot 07** | 01:00–01:10 | 工作到晚上 7:30 收電腦包、刷卡下班 | 深夜空曠辦公室（時鐘 19:30）→ 門禁刷卡機 |
| **Shot 08** | 01:10–01:20 | 走夜路進超商、看麵包、翻右後口袋皮夾搖頭離開 | 台灣夜晚街道 → 便利商店明亮白光 |
| **Shot 09** | 01:20–01:30 | 騎著機車在夜晚往回家的路上 | 城市夜晚路燈與車燈光影 |
| **Shot 10** | 01:30–01:40 | 回到家吃桌上留下的便當、邊看電視邊吃飯菜 | 微暗客廳、電視螢幕閃爍冷暖光 |
| **Shot 11** | 01:40–01:50 | 進浴室邊洗澡邊刷牙、出浴室吹乾頭髮、看時間 11:00 | 浴室水霧暖光 → 房間時鐘 23:00 |
| **Shot 12** | 01:50–02:00 | 進房間躺床滑一下手機、關燈睡覺 | 微暗臥室、手機螢幕微光 → 全暗 |

---

## 4. 詳細 10 秒分鏡腳本 (Detailed 10s Storyboard for Google Flow)

### Shot 01｜清晨甦醒：起床與刷牙洗臉
- **時間軸**：00:00 – 00:10（10 秒）
- **景別與運鏡**：中景（Medium Shot）接無縫轉場至浴室鏡前中近景
- **10 秒動作節奏**：
  - `0–4s`：清晨六點半，微弱晨光透過窗簾縫隙照進臥室。50 歲的父親關掉鬧鐘，有些吃力卻習慣性地從床上坐起身。
  - `4–10s`：畫面轉至浴室洗手台鏡前，他拿著牙刷刷牙，隨後掬起一把冷水用力洗臉、抬頭看著鏡中微白雙鬢的自己。
- **音效 / 配樂**：手機鬧鐘震動與鈴聲、水流聲、刷牙摩擦聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Cinematic 10-second sequence of @Father_Home (50-year-old Taiwanese man, short salt-and-pepper hair, wearing a plain light-grey cotton t-shirt). First, in a dimly lit Taiwanese bedroom at dawn, he wakes up, turns off a bedside alarm, and sits up slowly on the edge of the bed. Smooth transition to him standing at a bright bathroom sink mirror, brushing his teeth and then splashing cold water onto his face, looking quietly at his reflection. Realistic morning lighting, authentic ambient sound of alarm, running tap water, and brushing teeth.`

---

### Shot 02｜早晨餐桌：安靜的早餐時光
- **時間軸**：00:10 – 00:20（10 秒）
- **景別與運鏡**：中全景（Medium Wide Shot）/ 緩慢橫移（Slow Pan）
- **10 秒動作節奏**：
  - `0–6s`：父親已換好上班服裝，獨自坐在台灣公寓餐桌前，安靜地吃著簡單的早餐（夾蛋吐司與一杯溫豆漿/黑咖啡）。
  - `6–10s`：他快速吃完最後一口，擦了擦嘴，看了一眼手錶後起身，拿起黑色電腦包準備出門。
- **音效 / 配樂**：餐具輕碰聲、安靜的早晨公寓環境音、輕柔單音鋼琴前奏緩緩進入。
- **Google Flow 提示詞 (Prompt)**：
  > `Slow horizontal pan medium wide shot inside a cozy, lived-in Taiwanese apartment dining area in the early morning sunlight. @Father_Work (50-year-old Taiwanese man, short salt-and-pepper hair, wearing a dark slate-blue collared polo shirt and dark charcoal trousers) sits quietly at the dining table eating a simple breakfast of toast and a cup of warm soy milk. After finishing, he wipes his mouth, glances at his wristwatch, stands up, and picks up his black laptop shoulder bag. Natural morning window light, realistic slice-of-life atmosphere, subtle clinking dishes.`

---

### Shot 03｜早班通勤：騎摩托車進公司地下停車場
- **時間軸**：00:20 – 00:30（10 秒）
- **景別與運鏡**：側面跟拍（Tracking Shot）→ 地下停車場入口迎拍
- **10 秒動作節奏**：
  - `0–5s`：早晨陽光下，父親戴著安全帽、背著電腦包，騎著台灣常見的深色速克達摩托車在通勤車陣中平穩行駛。
  - `5–10s`：他轉彎順著車道斜坡騎進略顯昏暗的公司地下停車場，在停車格停妥機車、熄火並準備下車。
- **音效 / 配樂**：摩托車低沉引擎聲、清晨街道車流聲、進入地下室後的回音感。
- **Google Flow 提示詞 (Prompt)**：
  > `Cinematic tracking shot in morning daylight transitioning into a dimly lit underground parking garage in Taiwan. @Father_Work wearing a half-face motorcycle helmet and his dark slate-blue polo shirt rides a practical Taiwanese scooter along a busy morning city street, carrying his black laptop bag at his feet. He turns and rides smoothly down the concrete ramp into a fluorescent-lit corporate underground parking lot, pulls into a scooter parking space, and turns off the engine. Realistic motion, authentic scooter engine sound transitioning to underground echo.`

---

### Shot 04｜職場日常：辦公桌前敲擊鍵盤打字
- **時間軸**：00:30 – 00:40（10 秒）
- **景別與運鏡**：中近景（Medium Close-up）/ 緩慢側面推鏡（Slow Push-in）
- **10 秒動作節奏**：
  - `0–5s`：在典型台灣辦公室隔間座位上，父親挺直背坐著，雙手在黑色鍵盤上快速敲擊打字。
  - `5–10s`：他專注地盯著電腦螢幕上的數據報表，螢幕微光映在臉上，眉頭微皺地思索了一下，繼續專注輸入資料。
- **音效 / 配樂**：清脆連續的鍵盤敲擊聲、滑鼠點擊聲、辦公室遠處隱約的印表機與電話聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Medium close-up with a slow camera push-in inside a realistic Taiwanese corporate office cubicle. @Father_Work (50-year-old Taiwanese man, dark slate-blue polo shirt) sits at his cluttered desk with folders and a coffee mug. His hands type steadily on a black computer keyboard while his eyes focus intently on the bright dual computer monitors reflecting light onto his face. He pauses briefly to think, rubs his brow slightly, and resumes typing. Cool fluorescent office lighting, realistic ambient typing and muffled office background noise.`

---

### Shot 05｜午休片刻：座位上吃便當與趴著午睡
- **時間軸**：00:40 – 00:50（10 秒）
- **景別與運鏡**：中景（Medium Shot）/ 固定鏡頭微推進
- **10 秒動作節奏**：
  - `0–5s`：中午十二點半，辦公室關閉了部分大燈顯得較為昏暗安靜。父親留在自己座位上，低頭一口一口吃著紙盒便當。
  - `5–10s`：畫面柔和推進，便當盒已蓋上放在一旁，他將雙臂交疊枕在辦公桌上，閉上眼睛安靜地趴著午睡。
- **音效 / 配樂**：塑膠湯匙/筷子輕碰便當盒聲、午休辦公室安靜的冷氣運轉白噪音。
- **Google Flow 提示詞 (Prompt)**：
  > `Medium shot in a half-lit, quiet Taiwanese office during lunch break. @Father_Work sits alone at his office desk eating a traditional Taiwanese paper-box bento lunch with chopsticks. Mid-shot gently transitions to moments later: the closed bento box sits aside, and the 50-year-old father rests his head on his folded arms on the desk, closing his eyes for a brief midday nap. Soft dim afternoon office lighting, peaceful yet weary atmosphere, subtle air conditioner hum.`

---

### Shot 06｜午後重擔：一小時會議與疲倦歸位
- **時間軸**：00:50 – 01:00（10 秒）
- **景別與運鏡**：會議室中景 → 走廊跟拍回座位
- **10 秒動作節奏**：
  - `0–5s`：下午玻璃會議室裡，幾位同事圍坐討論，簡報投影光線打在桌上。父親低頭認真記錄筆記，神情逐漸顯露疲態（暗示漫長的一小時會議）。
  - `5–10s`：會議結束散會，父親拿著筆記本與筆，肩膀微微下沉、疲倦地走回自己的辦公座位坐下，深吸一口氣繼續面對電腦工作。
- **音效 / 配樂**：會議室低沉交談聲、翻紙聲、椅子拉開聲、沉重的腳步聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Cinematic two-beat sequence in a Taiwanese office. First, inside a glass-walled conference room during a long afternoon meeting, @Father_Work sits among colleagues around a table, taking notes tiredly while a projector casts light across the room. Next, the meeting ends and he walks wearily down the office aisle carrying his notebook, his shoulders slightly slumped, returning to his own desk and sitting down to resume work. Realistic office lighting, subtle muffled meeting chatter and tired footsteps.`

---

### Shot 07｜晚上七點半：收拾電腦包、刷卡下班
- **時間軸**：01:00 – 01:10（10 秒）
- **景別與運鏡**：中景跟拍（Medium Follow）→ 門禁刷卡機特寫轉中景
- **10 秒動作節奏**：
  - `0–5s`：窗外天色已全黑，辦公室大多數座位都已空了。牆上時鐘顯示 `7:30`（晚上七點半），父親疲憊地關上筆電、收進黑色電腦包，背起包離開座位。
  - `5–10s`：他走到公司大廳出口的門禁刷卡機前，拿起掛在胸前或口袋的識別證「嗶」一聲刷完下班卡，推開玻璃門走入夜晚。
- **音效 / 配樂**：拉鍊拉上聲、門禁刷卡機清脆的「嗶」聲、玻璃門開關聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Medium tracking shot at 7:30 PM inside a mostly empty, quiet Taiwanese office with dark night windows and a wall clock reading 7:30. @Father_Work closes his laptop, packs it into his black shoulder bag, and stands up tiredly from his desk. He walks to the office exit and taps his employee ID badge against the electronic card reader to clock out with a beep, then pushes open the glass door into the night. Realistic evening office lighting, authentic card-reader beep and footsteps.`

---

### Shot 08｜夜路與超商：望著麵包與右後口袋的皮夾
- **時間軸**：01:10 – 01:20（10 秒）
- **景別與運鏡**：跟拍進入超商 → 貨架前中近景（捕捉皮夾與搖頭神情）
- **10 秒動作節奏**：
  - `0–3s`：父親背著電腦包走在燈光微暗的台灣夜晚街道上，接著推門走進燈火通明的 24 小時便利商店。
  - `3–7s`：他站在麵包貨架前看著包裝麵包，猶豫了一下，伸出右手從「褲子右後口袋」翻出磨損的深棕色皮夾，打開看了一眼裡面的紙鈔與零錢。
  - `7–10s`：他看著皮夾沉默了一秒，無奈又節儉地輕輕「搖了搖頭」，將皮夾塞回右後口袋，什麼也沒買就轉身走出便利商店。
- **音效 / 配樂**：街道夜風聲、便利商店經典的自動門「叮咚」進門聲、皮夾翻動聲、低沉溫柔的大提琴獨奏響起。
- **Google Flow 提示詞 (Prompt)**：
  > `Emotional cinematic sequence at night. @Father_Work walks along a quiet Taiwanese night street carrying his laptop bag and enters a brightly lit convenience store. Standing in front of the bread shelf, he looks at the packaged bread, pauses, and reaches into his right back trouser pocket to pull out a worn brown leather wallet. He opens the wallet, peers inside at the few bills, and quietly shakes his head with a restrained, selfless sigh. He puts the wallet back into his right back pocket and walks out of the store empty-handed. Cool bright store lighting contrasting with the dark street, convenience store door chime.`

---

### Shot 09｜夜歸之路：騎著機車回家
- **時間軸**：01:20 – 01:30（10 秒）
- **景別與運鏡**：夜間動態跟拍（Night Tracking Shot）
- **10 秒動作節奏**：
  - `0–5s`：夜晚的城市馬路上，黃色路燈與來往車燈化作溫暖散景，父親戴著安全帽騎著摩托車在夜色中往家的方向騎去。
  - `5–10s`：他轉進安靜的住宅區巷弄，夜風吹動他的衣領，眼神雖疲倦卻朝著家的方向堅定前行。
- **音效 / 配樂**：夜晚平穩的機車引擎聲、風切聲、大提琴與鋼琴交織出溫暖微酸的旋律。
- **Google Flow 提示詞 (Prompt)**：
  > `Atmospheric night tracking shot on a Taiwanese city road. @Father_Work, wearing his helmet and carrying his black laptop bag, rides his scooter homeward through warm glowing streetlights and soft bokeh headlights. He turns into a quieter residential alley, the night breeze ruffling his polo shirt collar, his expression tired yet steady as he heads home. Warm amber streetlamp lighting, cinematic shallow depth of field, steady scooter sound.`

---

### Shot 10｜深夜餐桌：桌上的便當與電視聲
- **時間軸**：01:30 – 01:40（10 秒）
- **景別與運鏡**：客廳中全景（Medium Wide Shot）/ 緩慢推近（Slow Push-in）
- **10 秒動作節奏**：
  - `0–4s`：回到安靜的家中，客廳只開著一盞微黃的燈，餐桌上擺著一份留給他的便當。他放下電腦包，拉開椅子坐下打開便當。
  - `4–10s`：他打開電視，在電視螢幕閃爍的光影與播報聲陪伴下，安靜地低頭一口一口吃著桌上的飯菜，臉上帶著回到家的放鬆與一絲孤寂。
- **音效 / 配樂**：塑膠盒蓋打開聲、電視新聞或綜藝節目的模糊背景人聲、筷子夾菜聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Medium wide shot inside a quiet, dimly lit Taiwanese apartment living room at night. @Father_Work arrives home, sees a prepared bento meal waiting on the dining table, sets down his bag, and sits down to eat. He turns on the television, and the flickering cool glow of the TV screen illuminates his face as he quietly eats the rice and dishes while watching TV alone in the peaceful dark room. Warm single dining lamp, poignant yet comforting mood, muffled TV audio and clinking chopsticks.`

---

### Shot 11｜洗去疲憊：浴室洗澡刷牙、吹乾頭髮看時間
- **時間軸**：01:40 – 01:50（10 秒）
- **景別與運鏡**：浴室霧氣中近景 → 房內鏡前中景（特寫時間 11:00）
- **10 秒動作節奏**：
  - `0–5s`：吃完飯後他起身進浴室，在溫熱的蓮蓬頭水柱與水霧中，一邊洗澡一邊拿著牙刷刷牙，徹底洗去一天的疲勞。
  - `5–10s`：洗完澡換上居家服走出浴室，站在鏡前用吹風機吹乾頭髮，隨後放下吹風機，抬頭看了一眼牆上時鐘或手錶——時間已是 **晚上 11:00（23:00）**。
- **音效 / 配樂**：蓮蓬頭強烈水聲、吹風機「呼呼」運轉聲、吹風機關掉後的安靜滴答聲。
- **Google Flow 提示詞 (Prompt)**：
  > `Two-part nighttime routine sequence. First, inside a steamy bathroom, the 50-year-old Taiwanese father stands under a warm running showerhead, brushing his teeth while showering to wash away the day's exhaustion. Next, wearing @Father_Home (plain light-grey cotton t-shirt), he steps out of the bathroom and uses a hairdryer to blow-dry his damp salt-and-pepper hair. He turns off the hairdryer and glances at a clock showing 11:00 PM. Realistic indoor warm lighting, authentic shower water and hairdryer sounds.`

---

### Shot 12｜深夜十一點：看手機與關燈睡覺
- **時間軸**：01:50 – 02:00（10 秒）
- **景別與運鏡**：臥室床邊中近景（Medium Close-up）→ 緩慢拉遠並暗場收尾
- **10 秒動作節奏**：
  - `0–5s`：晚上十一點，父親走進臥室躺在床上，打開手機滑看了一會兒（螢幕微光照亮他溫柔的臉龐，彷彿看著家人的訊息或照片，嘴角露出一抹淡淡的微笑）。
  - `5–10s`：他放下手機，伸手關掉床頭燈，整個房間瞬間陷入柔和的黑暗，他在棉被中翻身沉沉睡去，結束忙碌的一天。
- **音效 / 配樂**：手機鎖屏「喀」聲、床頭開關「啪」聲、最後一個溫柔的鋼琴餘音漸弱至完全安靜。
- **Google Flow 提示詞 (Prompt)**：
  > `Intimate closing shot in a quiet, darkened Taiwanese bedroom at 11:00 PM. @Father_Home (50-year-old Taiwanese man in light-grey cotton t-shirt) lies in bed under a blanket, scrolling through his smartphone for a few moments. The soft blue glow of the phone illuminates his tired face as a faint, tender smile crosses his lips. He places the phone on the nightstand, reaches over to switch off the bedside lamp, plunging the room into peaceful darkness as he closes his eyes to sleep. Slow camera pull-back, gentle piano note fading into silence.`

---

## 5. Google Flow 實戰製作建議 (Workflow Tips)

1. **關鍵細節的視覺提示（避免 AI 漏掉動作）**：
   - **Shot 08（右後口袋皮夾與搖頭）** 是全片的情感轉折點：在 Google Flow 中若單次生成動作太複雜，可先用 **Frames to Video** 或生成一張「他站在超商麵包架前、手持打開的舊皮夾」的關鍵靜態圖，再讓影片從該畫面延續「看皮夾 → 搖頭 → 轉身離開」的動作，準確率會大幅提升。
   - **Shot 07（19:30）與 Shot 11（11:00 PM）** 的時間呈現：AI 影片對時鐘數字有時會產生誤差，建議若生成畫面中的時鐘數字不夠清晰，可在後製剪輯時加上簡潔的右上角/左下角微透明時間字幕（例如 `19:30`、`23:00`），敘事會更有紀錄片般的寫實張力。
2. **聲音與剪輯節奏**：
   - Google Flow 生成的 10 秒片段通常自帶環境音，建議將 12 段影片匯入剪映 / Premiere / CapCut 後，額外鋪上一條貫穿全片的極簡鋼琴配樂（在 Shot 08 超商搖頭、Shot 10 獨自吃便當、Shot 12 關燈睡覺時稍微拉高情緒），整體 2 分鐘短劇的感染力會非常動人。
