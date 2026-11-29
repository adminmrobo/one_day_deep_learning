**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 하루에 다 끝내는 딥러닝 서머리 노트 — 오후반

AI 연구실 해설 · 하루에 다 끝내는 시리즈 · 비전공자용

자매편: [하루에 다 끝내는 머신러닝 서머리 노트 — 오전반](https://adminmrobo.github.io/one_day_machine_learning/)

**바로 보기:** https://adminmrobo.github.io/one_day_deep_learning/

인턴 시아와 모아가 딥러닝 필기 노트 열한 장을 받았습니다. 박사의 쪽지시험은 내일입니다. 조수(하루), 초파리 연구원, 주판봇이 한 교시씩 맡아 시험에 나오는 것만 짚어 줍니다. 6교시를 마치면 종례 모의고사 열 문제를 풉니다. 코드와 수식을 몰라도 버튼만 눌러 따라갈 수 있습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 시간표

| 교시 | 내용 | 원 노트 | 도우미 |
|---|---|---|---|
| 1교시 | 딥러닝이란, 뉴런 한 개의 계산 | 1·2장 | 조수 |
| 2교시 | 활성화 함수 다섯 가지와 쓰는 자리 | 3장 | 초파리 연구원 |
| 3교시 | 순전파, 손실(벌점), 역전파, 경사 하강 | 4·5장 | 조수 |
| 쉬는 시간 | 대결 — 걸음 폭(학습률)을 키우면 빨리 끝날까 | — | 박사(심판) |
| 4교시 | 에폭·배치·이터레이션, 과적합, 조기 종료 | 5·6·10장 | 주판봇 |
| 5교시 | CNN — 합성곱, 풀링, 대표 구조, 전이 학습 | 7·8·10장 | 초파리 연구원 |
| 6교시 | RNN, LSTM, GRU, 트랜스포머 | 9·10장 | 주판봇 |
| 종례 | 모의고사 열 문제 (면접 질문 여섯 + 함정 넷) | 11장 | 박사 |

교시마다 「시험에 나오는 3줄」, 「왜 이 방법을 쓰나」, 조수의 수식 질문, 직접 해 보기, 박사의 쪽지시험 두 문제가 있습니다. 쪽지시험은 모두 23문항입니다.

## 노트 검산 — 원 노트와 다르게 쓴 일곱 곳

| 노트의 자리 | 원 노트 | 이 페이지 |
|---|---|---|
| 3장 비교표 | 소프트맥스는 출력층에서만 쓴다 | 주로 출력층에 쓴다 |
| 5.2 벌점 그림 | 확률 0.5에서 가장 낮은 U자 곡선 | 정답이 1이면 내려가기만, 0이면 올라가기만 하는 곡선 |
| 7.2 합성곱 예제 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (아홉 칸 중 일곱 칸이 다름) |
| 7.3 돋보기 이름 | Sharpen, Blur | 둘 다 윤곽선 찾기 계열 |
| 8.6 LeNet 출력 | 100 classes | 10가지 (숫자 0~9) |
| 11장 빠른 요약표 | GRU: 3 gates | GRU는 문 2개 |
| 11.2와 11.9의 표기 | 괄호가 열린 채 끝남 · 번호가 1 다음 3 | ŷ = f(z) · 번호 1, 2 |

## 읽을 때 알아 둘 점

- 직접 해 보기의 숫자는 페이지 안에서 계산한 **설명용 모형**의 값입니다. 실제 학습 기록이 아닙니다.
- 대결의 승패는 "벌점이 L = (w − 3)²인 골짜기에서 걸음 폭 0.1과 1.05를 견준" 결과입니다. 걸음 폭 0.5이면 한 걸음에 끝난다는 점도 대결 아래에 적었습니다.
- 원 노트(IT Hub Official 표시)의 게시 주소와 저자는 확인하지 못했습니다. 참고문헌의 쪽수·절 번호도 원문과 대조하지 않았습니다. 페이지의 「확인 필요 목록」에 모았습니다.
- 바탕은 하얀색입니다. 표지와 교시 머리의 신경망 구조 그림은 [신경망 도감](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)의 세포 색과 그리기 방식을 따라 코드로 그렸습니다. 표지의 여섯 그림을 누르면 그 교시로 갑니다. 일러스트 표지를 따로 받을 때의 지시문은 `docs/COVER_one_day_deep_learning.md`에 있습니다. 로봇은 주판봇만 씁니다.
- CNN을 더 자세히 보려면 [얼굴 알아맞히기 게임 — 20칸으로 배우는 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)으로 이어집니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 해설 페이지 (단일 파일, 외부 라이브러리 없음) |
| `docs/COVER_one_day_deep_learning.md` | 표지·교시 장면 그림 지시문 (표지 1 + 장면 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 모아 버전 표지: 공유 미리보기(1200×630)와 썸네일(600×400). 지금은 캐릭터 팩의 졸린 모아로 만든 임시 그림 |
| `cover_manifest.json` | 표지·온톨로지·언어 현황 (현황판 연결) |
| `KG_new_ids.json` | 시리즈 등록부에 더할 새 개념 ID |

## 저자와 권리

글 · 안상선 ((주)M-Robo 대표) · https://adminmrobo.github.io/who_am_i/who_am_i.html

캐릭터 이름·설정·그림 © 안상선. 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

# One-Day Deep Learning Summary Notes — Afternoon Session

AI Lab Explainer · One-Day series · for non-specialists

Companion: [Machine Learning in One Day: Summary Notes — Morning Session](https://adminmrobo.github.io/one_day_machine_learning/)

**Direct link:** https://adminmrobo.github.io/one_day_deep_learning/index.en.html

Interns Sia and Moa received eleven pages of deep learning handwritten notes. The Doctor's pop quiz is tomorrow. The Assistant (Haru), the Fruit Fly Researcher, and AbaBot each take one lesson and highlight only what will be on the exam. After Lesson 6 there is a ten-question end-of-day mock exam. You can follow along with just the buttons, no code or math needed.

## Languages

This series is available in the original Korean and six translations.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in your browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language version. Opening a translated address takes you straight there.
- Add `?lang=en` (or similar) to the end of the address to open a specific language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Read it now](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Timetable

| Period | Content | Original notes | Helper |
|---|---|---|---|
| Period 1 | Deep learning: the math of a single neuron | Chapters 1–2 | Assistant |
| Period 2 | Five activation functions and where each is used | Chapter 3 | Fruit Fly Researcher |
| Period 3 | Forward pass, loss (penalty), backpropagation, gradient descent | Chapters 4–5 | Assistant |
| Break | Showdown — will a bigger step size (learning rate) finish faster? | — | Doctor (referee) |
| Period 4 | Epochs, batches, iterations, overfitting, early stopping | Chapters 5, 6, 10 | AbaBot |
| Period 5 | CNN: convolution, pooling, standard architectures, transfer learning | Chapters 7, 8, 10 | Fruit Fly Researcher |
| Period 6 | RNN, LSTM, GRU, Transformer | Chapters 9–10 | AbaBot |
| Closing | Mock exam: ten questions (six interview questions + four traps) | Chapter 11 | Doctor |

Each period has a "3 lines for the exam" summary, a "why this method" section, the assistant's questions about the formulas, a hands-on exercise, and two quick quiz questions from the Doctor. There are 23 quiz questions in total.

## Notes check: seven places where this differs from the original notes

| Where it appears in the notes | Original notes | This page |
|---|---|---|
| Chapter 3 comparison table | Softmax is used only in the output layer | Mainly used in the output layer |
| Section 5.2 penalty figure | A U-shaped curve with its lowest point at probability 0.5 | For a target of 1 the curve only goes down; for a target of 0 it only goes up |
| Section 7.2 convolution example | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (seven of the nine cells differ) |
| Section 7.3 filter names | Sharpen, Blur | Both belong to the edge-detection family |
| Section 8.6 LeNet output | 100 classes | 10 classes (digits 0–9) |
| Chapter 11 quick summary table | GRU: 3 gates | A GRU has two gates |
| Notation in Sections 11.2 and 11.9 | Unclosed parenthesis at the end · numbering goes from 1 straight to 3 | ŷ = f(z) · numbering 1, 2 |

## Things to keep in mind while reading

- The numbers in the hands-on exercises are values from an **illustrative model** calculated on this page. They are not records from real training runs.
- The showdown result comes from comparing step sizes 0.1 and 1.05 on a valley whose penalty is L = (w − 3)². A step size of 0.5 finishes in one step, and that is also noted below the showdown.
- I could not confirm the publication URL or the author of the original notes (marked IT Hub Official). The page numbers and section numbers in the references have not been checked against the originals. These are collected in the page's "Items to confirm" list.
- The background is white. The neural-network structure figures on the cover and at the top of each period follow the cell colors and drawing style of the [Neural Network Atlas](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html), redrawn in code. Clicking the six figures on the cover takes you to that period. The instructions for a separate illustrated cover are in `docs/COVER_one_day_deep_learning.md`. The only robot used is AbaBot.
- To look at CNNs in more depth, see [Face Guessing Game — learning CNNs with 20 cells](https://adminmrobo.github.io/cnn_face_game_lab/).

## Files

| Files | Content |
|---|---|
| `index.html` | Explainer page (single file, no external libraries) |
| `docs/COVER_one_day_deep_learning.md` | Figure instructions for the cover and scene illustrations (1 cover + 7 scenes) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa version cover: share preview (1200×630) and thumbnail (600×400). Currently a placeholder made with the sleepy Moa from the character pack |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series registry |

## Author and rights

Text · Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# 一天学完的深度学习摘要笔记 — 下午班

AI实验室解说 · 一天学完系列 · 面向非专业读者

姊妹篇：[一天学完的机器学习摘要笔记 — 上午班](https://adminmrobo.github.io/one_day_machine_learning/)

**直接查看：** https://adminmrobo.github.io/one_day_deep_learning/index.zh.html

实习生西娅和茉雅拿到了十一页的深度学习手写笔记。博士的小测验在明天。助手（Haru）、果蝇研究员、算盘宝各负责一节课，只挑出考试会考的内容。完成第6节课后，要做十题的课后模拟测验。不懂代码和公式也能只靠按钮跟着学。

## 语言

本系列可以用韩语原版和6种外语版阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：第一次访问韩语页面时，如果浏览器语言是受支持的语言，就会切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等，即可直接以该语言打开。
- 译文文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即阅读](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 课表

| 节 | 内容 | 原笔记 | 助手 |
|---|---|---|---|
| 第1节课 | 深度学习是什么，神经元一个的计算 | 第1、2章 | 助手 |
| 第2节课 | 五种激活函数及其使用场景 | 第3章 | 果蝇研究员 |
| 第3节课 | 前向传播、损失（罚分）、反向传播、梯度下降 | 第4、5章 | 助手 |
| 课间休息 | 对决——迈步大小（学习率）调大，会不会更快结束？ | — | 博士（裁判） |
| 第4节课 | 轮次·批次·迭代、过拟合、提前停止 | 第5、6、10章 | 算盘宝 |
| 第5节课 | CNN——卷积、池化、代表性结构、迁移学习 | 第7、8、10章 | 果蝇研究员 |
| 第6节课 | RNN、LSTM、GRU、Transformer | 第9、10章 | 算盘宝 |
| 结业 | 模拟考十题（面试题六道 + 陷阱题四道） | 第11章 | 博士 |

每节都有「考试必背三行」、「为什么用这个方法」、助手的公式提问、动手试一试，以及博士的小测。小测共23题。

## 笔记验算——与原笔记不同的七处

| 笔记位置 | 原笔记 | 本页 |
|---|---|---|
| 第3章对比表 | Softmax 只用于输出层 | 主要用于输出层 |
| 5.2 惩罚图 | 概率 0.5 处最低的 U 形曲线 | 标签为1时只下降、为0时只上升的曲线 |
| 7.2 卷积例子 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（九格中有七格不同） |
| 7.3 放大镜名称 | Sharpen, Blur | 两者都属于轮廓检测类 |
| 8.6 LeNet 输出 | 100 classes | 10 种（数字 0~9） |
| 第11章快速总结表 | GRU: 3 gates | GRU 有 2 扇门 |
| 11.2 与 11.9 的记号 | 括号未闭合就结束 · 编号从1跳到3 | ŷ = f(z) · 编号 1、2 |

## 阅读时须知

- 动手试一试中的数字是本页内计算的**说明用模型**的数值，并非实际训练记录。
- 对决的胜负，是在 "罚分为 L = (w − 3)² 的山谷中，比较迈步 0.1 与 1.05" 的结果。迈步 0.5 时一步即可结束，这一点也写在对决下方。
- 未能核实原笔记（IT Hub Official 标注）的发布地址与作者。参考文献的页码与节号也未与原文对照。已在页面的「待核实清单」中列出。
- 背景为白色。封面与各节标题的神经网络结构图，按照[神经网络图鉴](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)的神经元颜色与绘制方式，用代码绘制。点击封面上的六张图可跳转到对应章节。若需单独获取插画封面，其指令见 `docs/COVER_one_day_deep_learning.md`。机器人仅使用算盘宝。
- 若想更深入了解 CNN，可前往[猜脸游戏——用20格学 CNN](https://adminmrobo.github.io/cnn_face_game_lab/)。

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | 解说页面（单一文件，无外部库） |
| `docs/COVER_one_day_deep_learning.md` | 封面与课堂场景图的绘制说明（封面 1 + 场景 7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | 茉雅版封面：分享预览（1200×630）与缩略图（600×400）。目前为使用角色包中犯困的茉雅制作的临时图 |
| `cover_manifest.json` | 封面、本体论与语言现状（连接现状看板） |
| `KG_new_ids.json` | 待加入系列登记册的新概念 ID |

## 作者与权利

文字 · 安相善（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定与插画 © 安相善。未经许可不得使用。

---

<a id="ja"></a>

# 一日で終わるディープラーニングのサマリーノート — 午後の部

AI研究室解説 · 一日で終わるシリーズ · 非専門家向け

姉妹編: [一日で終わる機械学習のサマリーノート — 午前の部](https://adminmrobo.github.io/one_day_machine_learning/)

**すぐ見る:** https://adminmrobo.github.io/one_day_deep_learning/index.ja.html

インターンのシアとモアが、ディープラーニングの手書きノート十一枚を受け取りました。博士の小テストは明日です。助手（ハル）、ショウジョウバエ研究員、アバボットが一限ずつ担当し、試験に出るところだけを押さえていきます。6限を終えると、終礼の模擬試験十問に取り組みます。コードや数式を知らなくても、ボタンを押すだけで追いかけられます。

## 言語

このシリーズは、韓国語の原本と外国語版6種類で見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [ここから見る](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## 時間割

| 時限 | 内容 | ワークノート | ヘルパー |
|---|---|---|---|
| 1時限目 | ディープラーニングとは、ニューロン1個の計算 | 1・2章 | 助手 |
| 2時限目 | 活性化関数の5種類と使う場所 | 3章 | ショウジョウバエ研究員 |
| 3時限目 | 順伝播、損失（罰点）、誤差逆伝播法、勾配降下 | 4・5章 | 助手 |
| 休み時間 | 対決 ― 歩幅（学習率）を大きくすると速く終わるか | — | 博士（審判） |
| 4時限目 | エポック・バッチ・イテレーション、過学習、早期終了 | 5・6・10章 | アバボット |
| 5時限目 | CNN ― 畳み込み、プーリング、代表的な構造、転移学習 | 7・8・10章 | ショウジョウバエ研究員 |
| 6時限目 | RNN、LSTM、GRU、Transformer | 9・10章 | アバボット |
| 終礼 | 模擬試験10問（面接質問6問＋ひっかけ4問） | 11章 | 博士 |

各時限には「試験に出る3行」「なぜこの方法を使うのか」、助手の数式の質問、手を動かしてみる、博士の小テスト2問があります。小テストは全部で23問です。

## ノートの検算 ― 原典ノートと違う書き方をした7か所

| ノートの位置 | ワークノート | このページ |
|---|---|---|
| 3章の比較表 | ソフトマックスは出力層だけで使う | 主に出力層で使う |
| 5.2 罰点の図 | 確率0.5で最も低いU字の曲線 | 正解が1なら下がるだけ、0なら上がるだけの曲線 |
| 7.2 畳み込みの例題 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1（9マスのうち7マスが違う） |
| 7.3 虫眼鏡の名前 | Sharpen, Blur | どちらも輪郭検出の仲間 |
| 8.6 LeNetの出力 | 100 classes | 10種類（数字0〜9） |
| 11章 早見表 | GRU: 3 gates | GRUは扉が2つ |
| 11.2と11.9の表記 | 括弧が開いたまま終わっている · 番号が1の次に3 | ŷ = f(z) · 番号1, 2 |

## 読むときに知っておくこと

- 手を動かしてみるの数字は、ページの中で計算した**説明用のモデル**の値です。実際の学習記録ではありません。
- 対決の勝ち負けは、「罰点が L = (w − 3)² の谷で、歩幅0.1と1.05を比べた」結果です。歩幅0.5なら一歩で終わることも対決の下に書きました。
- 原典ノート（IT Hub Official 表示）の掲載アドレスと著者は確認できていません。参考文献の頁・節番号も原文と照合していません。ページの「要確認リスト」にまとめました。
- 背景は白です。表紙と時限見出しの神経網構造図は、[神経網図鑑](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html)のセルの色と描き方に合わせてコードで描きました。表紙の6つの図を押すと、その時限に進みます。イラストの表紙を別に受け取るときの指示文は `docs/COVER_one_day_deep_learning.md` にあります。ロボットは アバボット だけを使います。
- CNNをさらに詳しく見るには、[顔当てゲーム — 20マスで学ぶCNN](https://adminmrobo.github.io/cnn_face_game_lab/)へ進めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部ライブラリなし） |
| `docs/COVER_one_day_deep_learning.md` | 表紙・時限の場面画の指示文（表紙1 + 場面7） |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | モア版の表紙：共有プレビュー（1200×630）とサムネイル（600×400）。今はキャラクターパックの眠そうなモアで作った仮の絵 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状（現状ボードとの接続） |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 著者と権利

文 · アン・サンソン（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクター名・設定・絵 © アン・サンソン。許可なく使用することはできません。

---

<a id="uz"></a>

# Bir kunda tugatiladigan chuqur oʻrganish xulosa daftari — tushdan keyingi smena

AI laboratoriyasi tushuntirishlari · Bir kunda tugatish seriyasi · texnik boʻlmaganlar uchun

Hamkor qism: [Bir kunda tugatadigan mashinaviy oʻrganish xulosa konspekti — ertalabki qism](https://adminmrobo.github.io/one_day_machine_learning/)

**Shu yerdan koʻrish:** https://adminmrobo.github.io/one_day_deep_learning/index.uz.html

Stajyor Sia va Moa chuqur oʻrganish boʻyicha oʻn bir bobli qoʻlyozma konspektni oldi. Doktorning kichik imtihoni ertaga. Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot har darsni alohida tushuntiradi va faqat imtihonga kiradigan narsalarni ajratib koʻrsatadi. 6-darsdan keyin yakuniy 10 ta savolli sinov bor. Kod va formulalarni bilmasangiz ham, tugmalarni bosib ketma-ketlikni kuzatishingiz mumkin.

## Til

Bu seriya asl koreys matni va oltita chet tilidagi nashr bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerdan koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerdan koʻrish](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerga qarang](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Dars jadvali

| Dars | Mazmun | Asl daftar | Yordamchi |
|---|---|---|---|
| 1-dars | Chuqur oʻrganish nima, bitta neyronning hisobi | 1–2-boblar | yordamchi |
| 2-dars | Faollashtirish funksiyasining beshta turi va ularni qayerda ishlatish | 3-bob | Meva pashshasi tadqiqotchisi |
| 3-dars | Oldinga tarqalish, yoʻqotish (jarima), teskari tarqalish, gradient tushishi | 4–5-boblar | yordamchi |
| Tanaffus | Bellashuv — qadam uzunligini (oʻrganish tezligini) oshirsak tez tugaydimi | — | Doktor (hakam) |
| 4-dars | Epoxa, batch, iteratsiya, haddan tashqari moslashish, erta toʻxtatish | 5, 6 va 10-boblar | AbaBot |
| 5-dars | CNN — konvolyutsiya, pooling, tipik tuzilmalar, transfer oʻrganish | 7, 8 va 10-boblar | Meva pashshasi tadqiqotchisi |
| 6-dars | RNN, LSTM, GRU, Transformer | 9 va 10-boblar | AbaBot |
| Yakuniy mashgʻulot | Sinov savollari: oʻn savol (intervyu savollari oltita + chalgʻituvchi savollar toʻrtta) | 11-bob | Doktor |

Har bir darsda «Imtihonda chiqadigan 3 qator», «Bu usul nega ishlatiladi», yordamchining formula boʻyicha savoli, oʻzingiz qilib koʻring mashqi va doktorning ikkita qisqa testi bor. Qisqa testlar jami 23 ta savoldan iborat.

## Daftar tekshiruvi — asl daftardan farq qiladigan yettita joy

| Daftardagi oʻrni | Asl daftar | Bu sahifa |
|---|---|---|
| 3-bob solishtirma jadvali | Softmax faqat chiqish qatlamida ishlatiladi | Asosan chiqish qatlamida ishlatiladi |
| 5.2 jarima chizmasi | Ehtimollik 0.5 da eng past U shaklidagi egri chiziq | Toʻgʻri javob 1 boʻlsa faqat pastga, 0 boʻlsa faqat yuqoriga tushadigan egri chiziq |
| 7.2 konvolyutsiya misoli | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (toʻqqiz katakdan yettitasi boshqacha) |
| 7.3 bÿiyinchi nomlari | Sharpen, Blur | Ikkalasi ham chekka topish guruhiga kiradi |
| 8.6 LeNet chiqishi | 100 classes | 10 ta (0 dan 9 gacha raqamlar) |
| 11-bob tez xulosa jadvali | GRU: 3 gates | GRU da ikkita eshik bor |
| 11.2 va 11.9 dagi belgilar | Qavs ochiq holda tugaydi · raqamlash 1 dan keyin 3 | ŷ = f(z) · raqamlar 1, 2 |

## Oʻqishda bilib olish kerak boʻlgan narsalar

- «Oʻzingiz qilib koʻring» dagi raqamlar sahifada hisoblangan **tushuntirish uchun model** qiymatlari. Bular haqiqiy oʻquv yozuvlari emas.
- Bellashuvning natijasi — yoʻqotish L = (w − 3)² boʻlgan vodiyda qadam uzunligi 0.1 va 1.05 ni solishtirish natijasidir. Qadam uzunligi 0.5 boʻlsa, bir qadamda tugashi ham bellashuv ostida yozilgan.
- Asl daftar (IT Hub Official belgisi bilan)ning nashr manzili va muallifini tasdiqlay olmadik. Adabiyotlar roʻyxatidagi sahifa va bob raqamlari ham asl matn bilan solishtirilmagan. Sahifadagi «Tekshirish kerak roʻyxati»da toʻplangan.
- Fon oq rang. Muqova va dars sarlavhalaridagi neyron tarmoq tuzilmasi chizmalari [Neyron tarmoq atlasi](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html) dagi hujayra ranglari va chizish usuliga asoslanib kod bilan chizilgan. Muqovadagi oltita rasmni bosganda oʻsha darsga oʻtiladi. Alohida illyustrativ muqova uchun koʻrsatma `docs/COVER_one_day_deep_learning.md` faylida. Robot sifatida faqat AbaBot ishlatiladi.
- CNN ni batafsil koʻrish uchun [Yuz topish oʻyini — 20 katakda CNN oʻrganish](https://adminmrobo.github.io/cnn_face_game_lab/) ga oʻting.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Tushuntirish sahifasi (yagona fayl, tashqi kutubxonasiz) |
| `docs/COVER_one_day_deep_learning.md` | Muqova va dars sahnasi rasmlari koʻrsatmasi (muqova 1 + sahna 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Moa versiyasi muqovasi: ulashish uchun oldindan koʻrinish (1200×630) va kichik rasm (600×400). Hozircha personaj toʻplamidagi uyquchan Moa bilan vaqtinchalik rasm |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat paneli bilan bogʻlanadi) |
| `KG_new_ids.json` | Seriya reestriga qoʻshiladigan yangi tushuncha ID si |

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Personaj nomlari, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Глубокое обучение за один день: краткий конспект — дневная смена

Пояснения AI-лаборатории · серия «За один день» · для непрофессионалов

Парная часть: [Машинное обучение за один день: утренний конспект](https://adminmrobo.github.io/one_day_machine_learning/)

**Открыть:** https://adminmrobo.github.io/one_day_deep_learning/index.ru.html

Стажёрки Сия и Моа получили одиннадцать страниц конспекта по глубокому обучению. Завтра контрольная у Доктора. Ассистент (Хару), Исследователь-дрозофила и АбаБот объясняют по одному уроку и выделяют то, что будет на экзамене. После шестого урока — мини-экзамен из десяти вопросов. Код и формулы знать не нужно: достаточно нажимать кнопки.

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она остаётся открытой.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть на нужном языке.
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Смотреть сразу](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Расписание

| Урок | Содержание | Конспект | Помощник |
|---|---|---|---|
| Урок 1 | Что такое глубокое обучение: вычисление одного нейрона | Главы 1–2 | ассистент |
| Урок 2 | Пять функций активации и где они применяются | Глава 3 | Исследователь-дрозофила |
| Урок 3 | Прямое распространение, функция потерь (штраф), обратное распространение ошибки, градиентный спуск | Главы 4–5 | ассистент |
| Перемена | Поединок — выиграет ли тот, кто увеличит шаг (скорость обучения)? | — | Доктор (судья) |
| Урок 4 | Эпохи, батчи, итерации, переобучение, ранняя остановка | Главы 5, 6, 10 | АбаБот |
| Урок 5 | CNN — свёртка, пулинг, типовые архитектуры, transfer learning | Главы 7, 8, 10 | Исследователь-дрозофила |
| Урок 6 | RNN, LSTM, GRU, трансформер | Главы 9–10 | АбаБот |
| Окончание занятий | Пробный экзамен из десяти вопросов (шесть вопросов с собеседования + четыре ловушки) | Глава 11 | Доктор |

В каждом уроке есть «3 строки, которые попадутся на экзамене», «Почему выбран этот метод», вопросы ассистента о формулах, практика «сделай сам» и две мини-проверки от Доктора. Всего мини-проверок 23.

## Проверка конспекта: семь мест, где текст отличается от оригинального конспекта

| Место в конспекте | Конспект | Эта страница |
|---|---|---|
| Сравнительная таблица главы 3 | Софтмакс используется только в выходном слое | Обычно используется в выходном слое |
| Рисунок штрафа из 5.2 | U-образная кривая с минимумом при вероятности 0,5 | Кривая, которая только падает при ответе 1 и только растёт при ответе 0 |
| Пример свёртки из 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (отличаются семь из девяти клеток) |
| Названия «увеличительных стёкол» из 7.3 | Sharpen, Blur | Оба относятся к поиску контуров |
| Выход LeNet из 8.6 | 100 classes | 10 вариантов (цифры 0–9) |
| Сводная таблица главы 11 | GRU: 3 gates | В GRU два затвора |
| Обозначения в 11.2 и 11.9 | Скобка открыта и не закрыта · номер идёт 1, затем 3 | ŷ = f(z) · номера 1, 2 |

## На что обратить внимание при чтении

- Числа в разделе «сделай сам» — значения **поясняющей модели**, посчитанные на этой странице. Это не реальные результаты обучения.
- Итог поединка — результат сравнения шагов 0,1 и 1,05 на «долине», где штраф L = (w − 3)². Шаг 0,5 завершает обучение за один ход, это тоже записано под поединком.
- Адрес публикации и автор оригинального конспекта (отметка IT Hub Official) не проверены. Номера страниц и разделов в списке литературы также не сверены с оригиналом. Вопросы собраны в «Список требующих проверки» на странице.
- Фон белый. Схемы структур нейросетей на обложке и в заголовках уроков нарисованы кодом по стилю клеток и манере из [Атласа нейросетей](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Шесть рисунков на обложке ведут к соответствующим урокам. Инструкция для отдельной иллюстрированной обложки лежит в `docs/COVER_one_day_deep_learning.md`. Роботы — только АбаБот.
- Чтобы подробнее разобрать CNN, перейдите к [Игре «Угадай лицо» — CNN за 20 клеток](https://adminmrobo.github.io/cnn_face_game_lab/).

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, без внешних библиотек) |
| `docs/COVER_one_day_deep_learning.md` | Инструкции для рисунков обложки и сцен уроков (обложка 1 + сцены 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Версия обложки с Моа: превью для соцсетей (1200×630) и миниатюра (600×400). Сейчас временный рисунок с сонной Моа из набора персонажей |
| `cover_manifest.json` | Обложка, онтология, статус языков (связь с панелью статуса) |
| `KG_new_ids.json` | Новые ID понятий для реестра серии |

## Автор и права

Текст · Ahn Sangsun (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена персонажей, их описания и рисунки © Ahn Sangsun. Использование без разрешения запрещено.

---

<a id="vi"></a>

# Ghi chú tổng kết học sâu trong một ngày — ca chiều

Giải thích Phòng thí nghiệm AI · loạt một ngày · dành cho người không chuyên

Bản anh em: [Ghi chú tổng kết học máy trong một ngày — ca sáng](https://adminmrobo.github.io/one_day_machine_learning/)

**Xem ngay:** https://adminmrobo.github.io/one_day_deep_learning/index.vi.html

Thực tập sinh Sia và Moa nhận được mười một trang ghi chú học sâu. Tiến sĩ sẽ kiểm tra nhanh vào ngày mai. Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot mỗi người phụ trách một tiết, chỉ ra những gì sẽ có trong đề. Sau tiết 6 là mười câu thi thử cuối buổi. Không cần biết code hay công thức, chỉ cần bấm nút là theo được.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu phía trên hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/one_day_deep_learning/index.vi.html) |
<!-- /i18n:langtable -->

## Thời khóa biểu

| Tiết | Nội dung | Sổ ghi chép gốc | Trợ giúp |
|---|---|---|---|
| Tiết 1 | Học sâu là gì: phép tính của một nơ-ron | Chương 1·2 | Trợ lý |
| Tiết 2 | Năm hàm kích hoạt và nơi dùng từng hàm | Chương 3 | Nhà nghiên cứu Ruồi giấm |
| Tiết 3 | Lan truyền thuận, hàm mất mát (điểm phạt), lan truyền ngược, hạ gradient | Chương 4·5 | Trợ lý |
| Giờ ra chơi | Đối đầu — tăng bước đi (tốc độ học) thì có xong nhanh hơn không? | — | Tiến sĩ (trọng tài) |
| Tiết 4 | Epoch·batch·iteration, quá khớp, dừng sớm | Chương 5·6·10 | AbaBot |
| Tiết 5 | CNN — tích chập, pooling, cấu trúc tiêu biểu, học chuyển giao | Chương 7·8·10 | Nhà nghiên cứu Ruồi giấm |
| Tiết 6 | RNN, LSTM, GRU, Transformer | Chương 9·10 | AbaBot |
| Tổng kết cuối ngày | Đề thi thử mười câu (sáu câu phỏng vấn + bốn câu bẫy) | Chương 11 | Tiến sĩ |

Mỗi tiết có «3 dòng cần nhớ cho bài kiểm tra», «Vì sao chọn cách này», câu hỏi công thức của trợ lý, phần tự làm thử, và hai câu kiểm tra nhanh của Tiến sĩ. Tổng cộng có 23 câu kiểm tra nhanh.

## Kiểm tra lại sổ — bảy chỗ đã viết khác với sổ gốc

| Vị trí trong sổ | Sổ ghi chép gốc | Trang này |
|---|---|---|
| Bảng so sánh chương 3 | Softmax chỉ dùng ở lớp đầu ra | Chủ yếu dùng ở lớp đầu ra |
| Hình điểm phạt 5.2 | Đường cong chữ U thấp nhất tại xác suất 0.5 | Đường cong chỉ đi xuống khi nhãn đúng là 1, chỉ đi lên khi nhãn là 0 |
| Ví dụ tích chập 7.2 | 0·1·0 / 1·2·1 / 0·1·0 | −1·1·2 / −2·0·3 / 0·−2·1 (bảy trên chín ô khác nhau) |
| Tên kính lúp ở mục 7.3 | Sharpen, Blur | Cả hai đều thuộc nhóm tìm đường viền |
| Đầu ra LeNet ở mục 8.6 | 100 classes | 10 loại (chữ số 0~9) |
| Bảng tóm tắt nhanh chương 11 | GRU: 3 gates | GRU có 2 cổng |
| Ký hiệu ở mục 11.2 và 11.9 | Ngoặc mở rồi kết thúc · số thứ tự nhảy từ 1 sang 3 | ŷ = f(z) · số thứ tự 1, 2 |

## Điều cần biết khi đọc

- Các số trong phần tự làm thử là giá trị của **mô hình minh họa** được tính ngay trong trang. Đây không phải nhật ký huấn luyện thực tế.
- Kết quả đối đầu là kết quả so sánh bước đi 0.1 và 1.05 trên thung lũng có điểm phạt L = (w − 3)². Với bước đi 0.5 thì xong chỉ trong một bước, điều này cũng được ghi dưới phần đối đầu.
- Chưa xác nhận được địa chỉ đăng và tác giả của sổ ghi chép gốc (đóng dấu IT Hub Official). Số trang và số mục trong tài liệu tham khảo cũng chưa được đối chiếu với bản gốc. Các mục này đã được gom vào «Danh sách cần kiểm tra» trên trang.
- Nền màu trắng. Hình cấu trúc mạng nơ-ron ở bìa và đầu mỗi tiết được vẽ bằng mã, theo màu tế bào và cách vẽ của [Sách ảnh mạng nơ-ron](https://adminmrobo.github.io/neural_network_atlas/0_neural_network_essence.html). Bấm vào sáu hình trên bìa để sang tiết tương ứng. Chỉ dẫn vẽ bìa minh họa riêng nằm trong `docs/COVER_one_day_deep_learning.md`. Chỉ dùng robot AbaBot.
- Muốn tìm hiểu CNN kỹ hơn, xem [Trò đoán khuôn mặt — học CNN qua 20 ô](https://adminmrobo.github.io/cnn_face_game_lab/).

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp duy nhất, không dùng thư viện ngoài) |
| `docs/COVER_one_day_deep_learning.md` | Chỉ dẫn vẽ bìa và cảnh tiết học (bìa 1 + cảnh 7) |
| `assets/og_one_day_dl_pm.jpg` · `assets/thumb_one_day_dl_pm.webp` | Bản bìa Moa: ảnh xem trước khi chia sẻ (1200×630) và ảnh thu nhỏ (600×400). Hiện là ảnh tạm vẽ từ Moa buồn ngủ trong bộ nhân vật |
| `cover_manifest.json` | Bìa, bản thể (ontology), tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới cần thêm vào danh bạ loạt sách |

## Tác giả và quyền

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình vẽ © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.
