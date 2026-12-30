# AI Games | ألعاب الذكاء الاصطناعي

Five free browser games that teach children and teenagers how AI works, in Arabic and English.

**Play: https://qcri-creative-space.github.io**

| Game | Ages | What players do | What they learn | Play |
|---|---|---|---|---|
| **The Legendary Pearl** | 7–10 | Teach Marjan, a diving robot, to find oysters with pearls | How AI learns from labeled examples, and why varied data matters | [English](https://qcri-creative-space.github.io/games/legendary-pearl-en.html) · [العربية](https://qcri-creative-space.github.io/games/legendary-pearl-ar.html) |
| **Survival Island** | Children | Show Robo each job once, then survive 3 nights with his helpers | How an AI agent learns from your example | [English](https://qcri-creative-space.github.io/games/survival-island-en.html) · [العربية](https://qcri-creative-space.github.io/games/survival-island-ar.html) |
| **Survival Island: Cinematic Edition** | Children | The same game with movie-style scenes, a camera that follows your explorer, and controller support | The same lessons as Survival Island | [English](https://qcri-creative-space.github.io/games/survival-island-cinematic-en.html) · [العربية](https://qcri-creative-space.github.io/games/survival-island-cinematic-ar.html) |
| **Survival Island: Adventure Edition** | Children | The same game with realistic explorers, natural movement, a close camera and a jungle island | The same lessons as Survival Island | [English](https://qcri-creative-space.github.io/games/survival-island-adventure-en.html) · [العربية](https://qcri-creative-space.github.io/games/survival-island-adventure-ar.html) |
| **Souq Detective** | 12–15 | Solve 8 cases in the souq and train Baseer, a robot partner | How to tell real content from AI fakes and scams | [English](https://qcri-creative-space.github.io/games/souq-detective-en.html) · [العربية](https://qcri-creative-space.github.io/games/souq-detective-ar.html) |

## Before you play

- Survival Island and Souq Detective need a computer with a keyboard. Move with W A S D, use or talk with E, and jump with Space.
- The Cinematic and Adventure Editions also work with a PlayStation or Xbox controller. Drag with the mouse to look around. They need a newer computer; if one runs slowly, play the original Survival Island instead.
- The Adventure Edition is a bigger download, so it can take longer to open the first time. Hold Shift to run faster.
- The Legendary Pearl doesn't need a keyboard to play.
- There is nothing to install and no account to create.
- The games ask for a name to use in the story. It isn't saved or sent anywhere.
- You need an internet connection. If you're using a school or library network, open each game there before your session.

## For developers

Each game is a single HTML file with no build step. The Adventure Edition also loads its people, animals and pictures from `games/adventure/`.

```
index.html   landing page
images/      pictures for the landing page
games/       one file per game and language (-en, -ar)
             adventure/ holds the data for the Adventure Edition
```

To run the site on your computer, start a local server in this folder, then open http://localhost:8000:

```bash
python3 -m http.server
```

Fonts load from Google Fonts. All three Survival Island games and Souq Detective also load three.js r128 from cdnjs.

When you change a game, change both its English and Arabic files.

---

<div dir="rtl" lang="ar">

## بالعربية

خمس ألعاب مجانية تعمل في المتصفح، وتعلّم الأطفال واليافعين كيف يعمل الذكاء الاصطناعي، بالعربية والإنجليزية.

**للّعب: https://qcri-creative-space.github.io**

- **[اللؤلؤة الأسطورية](https://qcri-creative-space.github.io/games/legendary-pearl-ar.html)** (من 7 إلى 10 سنوات): علّم مرجان، الروبوت الغوّاص، كيف يجد المحار الذي فيه لؤلؤ، واكتشف كيف يتعلّم الذكاء الاصطناعي من الأمثلة.
- **[جزيرة البقاء](https://qcri-creative-space.github.io/games/survival-island-ar.html)** (للأطفال): علّم روبو كل مهمة مرة واحدة، ثم حاول البقاء على قيد الحياة ثلاث ليالٍ مع مساعديه.
- **[جزيرة البقاء: النسخة السينمائية](https://qcri-creative-space.github.io/games/survival-island-cinematic-ar.html)** (للأطفال): اللعبة نفسها بمشاهد كالأفلام، وتعمل بلوحة المفاتيح أو بيد التحكّم.
- **[جزيرة البقاء: نسخة المغامرة](https://qcri-creative-space.github.io/games/survival-island-adventure-ar.html)** (للأطفال): اللعبة نفسها بشخصيات واقعية وحركة طبيعية وجزيرة مليئة بالأشجار.
- **[محقّق السوق](https://qcri-creative-space.github.io/games/souq-detective-ar.html)** (من 12 إلى 15 سنة): حُلّ 8 قضايا في السوق، ودرّب شريكك بصير على التمييز بين الحقيقي وما صنعه الذكاء الاصطناعي.

### قبل اللعب

- تحتاج جزيرة البقاء ومحقّق السوق إلى حاسوب بلوحة مفاتيح.
- تحتاج النسخة السينمائية ونسخة المغامرة إلى حاسوب حديث. إذا كانت إحداهما بطيئة، فالعب جزيرة البقاء الأصلية بدلًا منها.
- نسخة المغامرة أكبر حجمًا، فقد يستغرق فتحها وقتًا أطول في المرة الأولى.
- لا حاجة إلى تثبيت أي برنامج أو إنشاء حساب.
- تطلب الألعاب اسمًا لاستخدامه في القصة فقط، ولا تحفظه ولا ترسله إلى أي مكان.
- يلزم الاتصال بالإنترنت.

</div>
