<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#0a1a30">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>ماجراجوی دانش</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;700;900&display=swap');
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden}
body{font-family:Vazirmatn,Tahoma,sans-serif;background:#05060f;color:#fff;
  touch-action:manipulation;user-select:none;-webkit-user-select:none;
  padding:env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}

#app{position:fixed;inset:0;display:flex;flex-direction:column;
  background:radial-gradient(ellipse at 50% 30%,#1a2a4a 0%,#0a1a30 40%,#05060f 100%)}

/* ===== ستاره‌های پس‌زمینه ===== */
.stars{position:absolute;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.star{position:absolute;background:#fff;border-radius:50%;
  box-shadow:0 0 4px #fff,0 0 8px #73c8ff88;
  animation:starPulse 3s ease-in-out infinite}
@keyframes starPulse{0%,100%{opacity:.3;transform:scale(1)}50%{opacity:.9;transform:scale(1.3)}}

/* ===== HUD بالا ===== */
.top-bar{position:relative;z-index:10;padding:12px 14px;
  display:flex;align-items:center;justify-content:space-between;
  background:#05060fcc;backdrop-filter:blur(10px);
  border-bottom:1px solid #00e5ff33}
.hud-item{display:flex;align-items:center;gap:6px;
  background:#00e5ff15;border:1px solid #00e5ff44;border-radius:10px;
  padding:6px 12px;font-size:12px;font-weight:900;color:#00e5ff}
.hud-item.score{color:#ffd45c;background:#ffd45c15;border-color:#ffd45c44}
.hud-item.lives{color:#ff2a6d;background:#ff2a6d15;border-color:#ff2a6d44}
.hud-item.timer{color:#5fdcb4;background:#5fdcb415;border-color:#5fdcb444}

/* ===== نوار پیشرفت ===== */
.progress-wrap{position:relative;z-index:10;height:5px;background:#1a2540;overflow:hidden}
.progress-bar{height:100%;width:0%;
  background:linear-gradient(90deg,#00e5ff,#ffd45c,#ff2a6d);
  transition:width .4s ease;box-shadow:0 0 15px #00e5ff88}

/* ===== صفحه سوال ===== */
.question-screen{flex:1;display:flex;flex-direction:column;padding:16px;position:relative;z-index:5;overflow-y:auto}
.question-num{font-size:11px;color:#6b7a9e;font-weight:700;margin-bottom:8px;letter-spacing:2px}
.question-text{font-size:clamp(16px,4.5vw,22px);font-weight:900;line-height:1.7;
  color:#fff;margin-bottom:20px;text-shadow:0 2px 10px #0008;
  background:linear-gradient(135deg,#1a2540,#0a1225);
  border:1px solid #00e5ff22;border-radius:14px;padding:18px;
  box-shadow:0 4px 20px #0006,inset 0 1px 0 #ffffff11}
.question-text::before{content:'❓ ';margin-left:4px;color:#ffd45c}

/* ===== گزینه‌ها ===== */
.options{display:flex;flex-direction:column;gap:10px}
.option{background:linear-gradient(145deg,#1a2540,#0a1225);
  border:2px solid #00e5ff22;border-radius:14px;padding:14px 16px;
  font:inherit;font-weight:700;font-size:clamp(13px,3.5vw,16px);
  color:#c8d4ff;cursor:pointer;text-align:right;
  display:flex;align-items:center;gap:12px;
  transition:.15s;position:relative;overflow:hidden;
  -webkit-tap-highlight-color:transparent;touch-action:manipulation}
.option::before{content:'';position:absolute;inset:0;
  background:linear-gradient(90deg,transparent,#00e5ff22,transparent);
  transform:translateX(-100%);transition:.4s}
.option:hover::before{transform:translateX(100%)}
.option:active{transform:scale(.98);border-color:#00e5ff}
.option .badge{width:28px;height:28px;border-radius:50%;
  background:#00e5ff22;border:1px solid #00e5ff55;
  display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:900;color:#00e5ff;flex-shrink:0}
.option.correct{background:linear-gradient(145deg,#0a3a2a,#062a1e);
  border-color:#5fdcb4;color:#5fdcb4;animation:correctPulse .5s}
.option.correct .badge{background:#5fdcb433;border-color:#5fdcb4;color:#5fdcb4}
@keyframes correctPulse{0%{transform:scale(1)}50%{transform:scale(1.03);box-shadow:0 0 30px #5fdcb488}100%{transform:scale(1)}}
.option.wrong{background:linear-gradient(145deg,#3a0a1a,#2a0610);
  border-color:#ff2a6d;color:#ff2a6d;animation:wrongShake .4s}
.option.wrong .badge{background:#ff2a6d33;border-color:#ff2a6d;color:#ff2a6d}
@keyframes wrongShake{0%,100%{transform:translateX(0)}
  25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
.option:disabled{cursor:not-allowed;opacity:.7}
.option.correct:disabled,.option.wrong:disabled{opacity:1}

/* ===== بازخورد ===== */
.feedback{position:fixed;inset:0;display:none;align-items:center;justify-content:center;
  z-index:50;padding:20px;background:#05060fdd;backdrop-filter:blur(8px)}
.feedback.show{display:flex;animation:fadeIn .3s}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
.feedback-card{background:linear-gradient(145deg,#1a2540,#0a1225);
  border:2px solid #00e5ff55;border-radius:20px;padding:24px;
  text-align:center;max-width:400px;width:100%;
  box-shadow:0 0 50px #00e5ff44;animation:cardPop .4s cubic-bezier(.2,1.4,.4,1)}
@keyframes cardPop{0%{transform:scale(.8);opacity:0}100%{transform:scale(1);opacity:1}}
.feedback-card.good{border-color:#5fdcb4;box-shadow:0 0 50px #5fdcb466}
.feedback-card.bad{border-color:#ff2a6d;box-shadow:0 0 50px #ff2a6d66}
.feedback-icon{font-size:56px;margin-bottom:10px;animation:iconBounce .6s}
@keyframes iconBounce{0%{transform:scale(0) rotate(-20deg)}50%{transform:scale(1.3) rotate(5deg)}100%{transform:scale(1) rotate(0)}}
.feedback-title{font-size:20px;font-weight:900;margin-bottom:8px}
.feedback-title.good{color:#5fdcb4}
.feedback-title.bad{color:#ff2a6d}
.feedback-text{font-size:13px;color:#aab8d8;line-height:1.9;margin-bottom:16px}
.feedback-text b{color:#ffd45c}
.next-btn{border:0;border-radius:12px;padding:13px 30px;font:inherit;font-weight:900;
  font-size:15px;cursor:pointer;
  background:linear-gradient(135deg,#00e5ff,#0088a8);color:#05060f;
  box-shadow:0 5px 0 #005060,0 0 25px #00e5ff66;transition:.1s}
.next-btn:active{transform:translateY(3px);box-shadow:0 2px 0 #005060,0 0 30px #00e5ff88}

/* ===== صفحه شروع ===== */
.screen{position:fixed;inset:0;display:flex;flex-direction:column;
  align-items:center;justify-content:center;text-align:center;
  padding:20px;z-index:40;background:radial-gradient(ellipse at 50% 30%,#1a2a4a 0%,#0a1a30 40%,#05060f 100%)}
.screen.hidden{display:none}
.hero-icon{font-size:80px;margin-bottom:16px;
  filter:drop-shadow(0 0 30px #00e5ff88);
  animation:heroFloat 2s ease-in-out infinite}
@keyframes heroFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)}}
.hero-title{font-size:clamp(24px,7vw,36px);font-weight:900;margin-bottom:8px;
  background:linear-gradient(90deg,#00e5ff,#ffd45c,#ff2a6d,#00e5ff);
  background-size:300% 100%;
  -webkit-background-clip:text;background-clip:text;color:transparent;
  animation:titleShift 3s linear infinite;
  text-shadow:0 0 40px #00e5ff44}
@keyframes titleShift{from{background-position:0 0}to{background-position:300% 0}}
.hero-sub{font-size:12px;color:#6b7a9e;margin-bottom:20px;letter-spacing:3px}
.info-card{background:#1a254088;border:1px solid #00e5ff33;border-radius:14px;
  padding:16px 24px;margin-bottom:24px;max-width:400px;width:100%}
.info-card .row{display:flex;justify-content:space-between;
  padding:6px 0;font-size:12px;color:#aab8d8;border-bottom:1px solid #ffffff08}
.info-card .row:last-child{border-bottom:0}
.info-card .row b{color:#00e5ff}
.big-btn{border:0;border-radius:16px;padding:16px 44px;font:inherit;font-weight:900;
  font-size:18px;cursor:pointer;
  background:linear-gradient(135deg,#ffd45c,#ff9c65);color:#05060f;
  box-shadow:0 6px 0 #a85f20,0 0 30px #ffd45c66;transition:.1s;margin:4px}
.big-btn:active{transform:translateY(4px);box-shadow:0 2px 0 #a85f20,0 0 40px #ffd45c88}
.big-btn.alt{background:linear-gradient(135deg,#00e5ff,#0088a8);color:#05060f;
  box-shadow:0 6px 0 #005060,0 0 30px #00e5ff66}
.big-btn.alt:active{box-shadow:0 2px 0 #005060,0 0 40px #00e5ff88}
.big-btn.ghost{background:transparent;color:#8a9ac0;border:1px solid #00e5ff44;
  box-shadow:none;font-size:14px;padding:12px 28px}
.big-btn.ghost:active{background:#00e5ff15}

/* ===== صفحه پایان ===== */
.result-stats{display:flex;gap:12px;margin-bottom:20px;flex-wrap:wrap;justify-content:center}
.result-stat{background:#1a254088;border:1px solid #00e5ff33;border-radius:14px;
  padding:14px 20px;min-width:90px;text-align:center}
.result-stat .val{font-size:22px;font-weight:900;color:#ffd45c;text-shadow:0 0 12px #ffd45c88}
.result-stat .lbl{font-size:10px;color:#6b7a9e;margin-top:3px}

/* ===== تایمر ===== */
.timer-bar{position:relative;height:6px;background:#1a2540;border-radius:3px;
  overflow:hidden;margin-bottom:16px;z-index:10}
.timer-fill{height:100%;width:100%;
  background:linear-gradient(90deg,#5fdcb4,#ffd45c,#ff2a6d);
  border-radius:3px;transition:width 1s linear}
.timer-fill.warning{animation:warningPulse .5s infinite}
@keyframes warningPulse{0%,100%{opacity:1}50%{opacity:.4}}

/* ===== ذرات ===== */
.particle{position:fixed;border-radius:50%;pointer-events:none;z-index:60;
  will-change:transform,opacity}

/* ===== فلاش ===== */
.flash{position:fixed;inset:0;background:#5fdcb4;opacity:0;z-index:55;
  pointer-events:none;transition:opacity .2s}
.flash.on{opacity:.4}
.flash.bad{background:#ff2a6d}

/* ===== دسته‌بندی ===== */
.cat-btn{background:#1a254088;border:1px solid #00e5ff33;border-radius:12px;
  padding:12px 20px;font:inherit;font-weight:900;font-size:13px;color:#c8d4ff;
  cursor:pointer;margin:4px;transition:.15s}
.cat-btn.active{background:linear-gradient(135deg,#00e5ff,#0088a8);
  color:#05060f;border-color:transparent;box-shadow:0 0 20px #00e5ff66}

/* ===== animation ===== */
@keyframes spin{from{transform:rotate(0)}to{transform:rotate(360deg)}}
</style>
</head>
<body>

<div id="app">
  <div class="stars" id="stars"></div>

  <!-- صفحه شروع -->
  <div class="screen" id="startScreen">
    <div class="hero-icon">🎓</div>
    <div class="hero-title">ماجراجوی دانش</div>
    <div class="hero-sub">بازی درسی · آزمون دانش</div>
    <div class="info-card">
      <div class="row"><span>📚 تعداد سوالات</span><b id="infoTotal">۲۰</b></div>
      <div class="row"><span>❤️ جان‌های شما</span><b>۳</b></div>
      <div class="row"><span>⏱️ زمان هر سوال</span><b>۲۰ ثانیه</b></div>
      <div class="row"><span>🏆 بهترین امتیاز</span><b id="infoBest">۰</b></div>
    </div>
    <div>
      <div style="font-size:11px;color:#6b7a9e;margin-bottom:8px">انتخاب دسته:</div>
      <div id="catContainer"></div>
    </div>
    <button class="big-btn" id="startBtn">شروع بازی 🚀</button>
  </div>

  <!-- صفحه بازی -->
  <div class="screen hidden" id="gameScreen" style="justify-content:flex-start;align-items:stretch;padding:0;background:transparent">
    <div class="top-bar">
      <div class="hud-item score" id="scoreHud">⭐ ۰</div>
      <div class="hud-item timer" id="timerHud">⏱️ ۲۰</div>
      <div class="hud-item lives" id="livesHud">❤️❤️❤️</div>
    </div>
    <div class="progress-wrap">
      <div class="progress-bar" id="progressBar"></div>
    </div>

    <div class="question-screen" id="questionScreen">
      <div class="question-num" id="questionNum">سوال ۱ از ۲۰</div>
      <div class="timer-bar">
        <div class="timer-fill" id="timerFill"></div>
      </div>
      <div class="question-text" id="questionText">متن سوال اینجا نمایش داده می‌شود...</div>
      <div class="options" id="options"></div>
    </div>
  </div>

  <!-- بازخورد -->
  <div class="feedback" id="feedback">
    <div class="feedback-card" id="feedbackCard">
      <div class="feedback-icon" id="feedbackIcon">✅</div>
      <div class="feedback-title" id="feedbackTitle">آفرین!</div>
      <div class="feedback-text" id="feedbackText"></div>
      <button class="next-btn" id="nextBtn">سوال بعدی ←</button>
    </div>
  </div>

  <!-- صفحه پایان -->
  <div class="screen hidden" id="endScreen">
    <div class="hero-icon" id="endIcon">🏆</div>
    <div class="hero-title" id="endTitle">بازی تمام شد!</div>
    <div class="hero-sub" id="endSub">نتیجه شما</div>
    <div class="result-stats">
      <div class="result-stat">
        <div class="val" id="endScore">۰</div>
        <div class="lbl">امتیاز</div>
      </div>
      <div class="result-stat">
        <div class="val" id="endCorrect">۰</div>
        <div class="lbl">درست</div>
      </div>
      <div class="result-stat">
        <div class="val" id="endWrong">۰</div>
        <div class="lbl">غلط</div>
      </div>
      <div class="result-stat">
        <div class="val" id="endAccuracy">۰٪</div>
        <div class="lbl">دقت</div>
      </div>
    </div>
    <div class="info-card" id="endMessage" style="text-align:center;font-size:13px;color:#c8d4ff">
      پیام نتیجه
    </div>
    <button class="big-btn" id="replayBtn">بازی مجدد 🔄</button>
    <button class="big-btn alt" id="backBtn">منوی اصلی 🏠</button>
  </div>

  <div class="flash" id="flash"></div>
</div>

<script>
/* ================== سوالات ================== */
/* برای تغییر موضوع، فقط آرایه questions را عوض کن */
const questions = [
  // ===== ریاضی =====
  { cat: 'ریاضی', q: 'حاصل ۲ + ۳ × ۴ چند است؟', o: ['۱۴', '۲۰', '۱۲', '۱۶'], a: 0, e: 'اول ضرب: ۳×۴=۱۲، سپس ۲+۱۲=۱۴' },
  { cat: 'ریاضی', q: 'کدام عدد اول است؟', o: ['۱۷', '۲۱', '۲۷', '۳۳'], a: 0, e: '۱۷ فقط بر ۱ و خودش بخش‌پذیر است' },
  { cat: 'ریاضی', q: 'مساحت مربعی با ضلع ۵ چند است؟', o: ['۲۵', '۲۰', '۱۰', '۱۵'], a: 0, e: 'مساحت مربع = ضلع × ضلع = ۵×۵ = ۲۵' },
  { cat: 'ریاضی', q: 'حاصل ۱۵ ÷ ۳ چند است؟', o: ['۵', '۳', '۶', '۴'], a: 0, e: '۱۵ تقسیم بر ۳ برابر ۵ است' },
  { cat: 'ریاضی', q: 'اگر x + ۵ = ۱۲ باشد، x چند است؟', o: ['۷', '۵', '۱۲', '۱۷'], a: 0, e: 'x = ۱۲ - ۵ = ۷' },
  { cat: 'ریاضی', q: 'حاصل ۲² + ۳² چند است؟', o: ['۱۳', '۱۰', '۲۵', '۱۲'], a: 0, e: '۲²=۴ و ۳²=۹، پس ۴+۹=۱۳' },
  { cat: 'ریاضی', q: 'میانگین اعداد ۴، ۶، ۸ چند است؟', o: ['۶', '۷', '۸', '۵'], a: 0, e: '(۴+۶+۸)÷۳ = ۱۸÷۳ = ۶' },

  // ===== علوم =====
  { cat: 'علوم', q: 'کدام سیاره به «سیاره سرخ» معروف است؟', o: ['مریخ', 'زهره', 'مشتری', 'زحل'], a: 0, e: 'مریخ به دلیل رنگ قرمز خاکش، سیاره سرخ نامیده می‌شود' },
  { cat: 'علوم', q: 'فرمول شیمیایی آب چیست؟', o: ['H₂O', 'CO₂', 'O₂', 'NaCl'], a: 0, e: 'آب از دو اتم هیدروژن و یک اتم اکسیژن تشکیل شده' },
  { cat: 'علوم', q: 'نیرویی که اجسام را به سمت زمین می‌کشد چیست؟', o: ['گرانش', 'اصطکاک', 'مغناطیس', 'فشار'], a: 0, e: 'گرانش نیروی جاذبه بین اجسام است' },
  { cat: 'علوم', q: 'کدام اندام بدن خون را پمپاژ می‌کند؟', o: ['قلب', 'کبد', 'ریه', 'کلیه'], a: 0, e: 'قلب با انقباض و انبساط، خون را در بدن پمپاژ می‌کند' },
  { cat: 'علوم', q: 'گیاهان برای فتوسنتز به کدام گاز نیاز دارند؟', o: ['دی‌اکسید کربن', 'اکسیژن', 'نیتروژن', 'هلیوم'], a: 0, e: 'گیاهان CO₂ را جذب و O₂ تولید می‌کنند' },
  { cat: 'علوم', q: 'کدام‌یک از حالت‌های ماده است؟', o: ['جامد', 'انرژی', 'نیرو', 'حرکت'], a: 0, e: 'جامد، مایع و گاز سه حالت ماده هستند' },

  // ===== فارسی =====
  { cat: 'فارسی', q: 'در جمله «خورشید لبخند زد» چه آرایه‌ای است؟', o: ['تشخیص', 'تشبیه', 'تضاد', 'کنایه'], a: 0, e: 'لبخند زدن ویژگی انسان است و به خورشید نسبت داده شده' },
  { cat: 'فارسی', q: 'مترادف «شجاع» کدام است؟', o: ['دلیر', 'ترسو', 'ضعیف', 'آرام'], a: 0, e: 'شجاع و دلیر هر دو به معنی نترس هستند' },
  { cat: 'فارسی', q: 'مخالف «سخاوت» کدام است؟', o: ['بخل', 'بخشش', 'کرم', 'جود'], a: 0, e: 'سخاوت یعنی بخشندگی، مخالف آن بخل است' },
  { cat: 'فارسی', q: 'در عبارت «قدش مانند سرو است» چه آرایه‌ای به کار رفته؟', o: ['تشبیه', 'تشخیص', 'تضاد', 'اغراق'], a: 0, e: 'با واژه «مانند» چیزی به چیز دیگر تشبیه شده' },

  // ===== مطالعات =====
  { cat: 'مطالعات', q: 'پایتخت ایران کدام شهر است؟', o: ['تهران', 'اصفهان', 'شیراز', 'مشهد'], a: 0, e: 'تهران پایتخت ایران است' },
  { cat: 'مطالعات', q: 'بزرگ‌ترین دریاچه ایران کدام است؟', o: ['ارومیه', 'خزر', 'هامون', 'بختگان'], a: 0, e: 'دریاچه ارومیه بزرگ‌ترین دریاچه داخلی ایران است' },
  { cat: 'مطالعات', q: 'کدام کشور همسایه ایران نیست؟', o: ['عربستان', 'ترکیه', 'عراق', 'افغانستان'], a: 0, e: 'عربستان همسایه ایران نیست' },
  { cat: 'مطالعات', q: 'بلندترین قله ایران کدام است؟', o: ['دماوند', 'زردکوه', 'تفتان', 'سبلان'], a: 0, e: 'دماوند با ارتفاع ۵۶۱۰ متر بلندترین قله ایران است' },
  { cat: 'مطالعات', q: 'ایران در کدام قاره است؟', o: ['آسیا', 'اروپا', 'آفریقا', 'آمریکا'], a: 0, e: 'ایران در قاره آسیا قرار دارد' },

  // ===== انگلیسی =====
  { cat: 'انگلیسی', q: 'ترجمه «کتاب» به انگلیسی چیست؟', o: ['Book', 'Pen', 'Desk', 'Chair'], a: 0, e: 'Book = کتاب' },
  { cat: 'انگلیسی', q: 'کدام‌یک رنگ نیست؟', o: ['Table', 'Red', 'Blue', 'Green'], a: 0, e: 'Table یعنی میز، نه رنگ' },
  { cat: 'انگلیسی', q: '«Good morning» یعنی چه؟', o: ['صبح بخیر', 'شب بخیر', 'سلام', 'خداحافظ'], a: 0, e: 'Good morning = صبح بخیر' },
  { cat: 'انگلیسی', q: 'جمع «Child» کدام است؟', o: ['Children', 'Childs', 'Childes', 'Child'], a: 0, e: 'جمع غیرقاعده: Child → Children' },
  { cat: 'انگلیسی', q: 'I ... a student. کدام گزینه درست است؟', o: ['am', 'is', 'are', 'be'], a: 0, e: 'با I فعل am به کار می‌رود' }
];

/* ================== تنظیمات ================== */
const $ = id => document.getElementById(id);
const Q_TIME = 20;
const MAX_LIVES = 3;
const QUESTIONS_PER_GAME = 20;

let selectedCat = 'همه';
let gameQuestions = [];
let currentIdx = 0;
let score = 0;
let lives = MAX_LIVES;
let correctCount = 0;
let wrongCount = 0;
let timerInterval = null;
let timeLeft = Q_TIME;
let answered = false;
let best = parseInt(localStorage.getItem('quiz_best') || '0', 10);

/* ================== ستاره‌ها ================== */
(function makeStars(){
  const s = $('stars');
  for (let i = 0; i < 50; i++){
    const st = document.createElement('div');
    st.className = 'star';
    const sz = 1 + Math.random() * 2;
    st.style.width = sz + 'px';
    st.style.height = sz + 'px';
    st.style.left = Math.random() * 100 + '%';
    st.style.top = Math.random() * 100 + '%';
    st.style.animationDelay = Math.random() * 3 + 's';
    s.appendChild(st);
  }
})();

/* ================== دسته‌بندی ================== */
(function buildCategories(){
  const cats = ['همه', ...new Set(questions.map(q => q.cat))];
  const container = $('catContainer');
  cats.forEach(c => {
    const btn = document.createElement('button');
    btn.className = 'cat-btn' + (c === 'همه' ? ' active' : '');
    btn.textContent = c === 'همه' ? '🎯 همه' : c;
    btn.onclick = () => {
      selectedCat = c;
      document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      updateInfo();
    };
    container.appendChild(btn);
  });
})();

function updateInfo(){
  const pool = selectedCat === 'همه' ? questions : questions.filter(q => q.cat === selectedCat);
  $('infoTotal').textContent = toFa(Math.min(QUESTIONS_PER_GAME, pool.length));
  $('infoBest').textContent = toFa(best);
}

/* ================== شروع بازی ================== */
$('startBtn').addEventListener('click', startGame);
$('replayBtn').addEventListener('click', () => {
  $('endScreen').classList.add('hidden');
  startGame();
});
$('backBtn').addEventListener('click', () => {
  $('endScreen').classList.add('hidden');
  $('startScreen').classList.remove('hidden');
  updateInfo();
});

function startGame(){
  // فیلتر و شافل
  let pool = selectedCat === 'همه' ? questions : questions.filter(q => q.cat === selectedCat);
  pool = shuffle(pool.slice());
  gameQuestions = pool.slice(0, Math.min(QUESTIONS_PER_GAME, pool.length));

  currentIdx = 0;
  score = 0;
  lives = MAX_LIVES;
  correctCount = 0;
  wrongCount = 0;
  answered = false;

  $('startScreen').classList.add('hidden');
  $('endScreen').classList.add('hidden');
  $('gameScreen').classList.remove('hidden');
  loadQuestion();
}

function shuffle(arr){
  for (let i = arr.length - 1; i > 0; i--){
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

/* ================== بارگذاری سوال ================== */
function loadQuestion(){
  if (currentIdx >= gameQuestions.length || lives <= 0){
    endGame();
    return;
  }
  answered = false;
  const q = gameQuestions[currentIdx];

  $('questionNum').textContent = `سوال ${toFa(currentIdx + 1)} از ${toFa(gameQuestions.length)} · ${q.cat}`;
  $('questionText').textContent = q.q;
  $('progressBar').style.width = ((currentIdx) / gameQuestions.length * 100) + '%';
  updateHUD();

  // گزینه‌ها
  const opts = $('options');
  opts.innerHTML = '';
  const order = shuffle(q.o.map((text, i) => ({ text, isCorrect: i === q.a })));
  order.forEach((opt, i) => {
    const btn = document.createElement('button');
    btn.className = 'option';
    btn.innerHTML = `<div class="badge">${['الف','ب','ج','د'][i]}</div><div>${opt.text}</div>`;
    btn.onclick = () => answer(btn, opt.isCorrect, q);
    opts.appendChild(btn);
  });

  // تایمر
  startTimer();
}

function startTimer(){
  clearInterval(timerInterval);
  timeLeft = Q_TIME;
  $('timerFill').style.width = '100%';
  $('timerFill').classList.remove('warning');
  $('timerHud').textContent = '⏱️ ' + toFa(timeLeft);

  timerInterval = setInterval(() => {
    timeLeft--;
    $('timerHud').textContent = '⏱️ ' + toFa(timeLeft);
    $('timerFill').style.width = (timeLeft / Q_TIME * 100) + '%';
    if (timeLeft <= 5) $('timerFill').classList.add('warning');
    if (timeLeft <= 0){
      clearInterval(timerInterval);
      timeOut();
    }
  }, 1000);
}

function timeOut(){
  if (answered) return;
  answered = true;
  clearInterval(timerInterval);
  lives--;
  wrongCount++;
  flashScreen('bad');
  updateHUD();

  // نمایش پاسخ درست
  const q = gameQuestions[currentIdx];
  const buttons = document.querySelectorAll('.option');
  buttons.forEach(b => {
    b.disabled = true;
    const txt = b.querySelector('div:last-child').textContent;
    if (txt === q.o[q.a]) b.classList.add('correct');
  });

  showFeedback(false, '⏰ زمان تمام شد!', q, 0);
}

/* ================== پاسخ ================== */
function answer(btn, isCorrect, q){
  if (answered) return;
  answered = true;
  clearInterval(timerInterval);

  const buttons = document.querySelectorAll('.option');
  buttons.forEach(b => {
    b.disabled = true;
    const txt = b.querySelector('div:last-child').textContent;
    if (txt === q.o[q.a]) b.classList.add('correct');
  });

  let points = 0;
  if (isCorrect){
    // امتیاز بر اساس زمان باقی‌مانده
    points = 10 + Math.floor(timeLeft / 2);
    score += points;
    correctCount++;
    btn.classList.add('correct');
    flashScreen('good');
    spawnParticles(btn, '#5fdcb4', 20);
    showFeedback(true, '✅ آفرین!', q, points);
  } else {
    btn.classList.add('wrong');
    lives--;
    wrongCount++;
    flashScreen('bad');
    showFeedback(false, '❌ اشتباه بود!', q, 0);
  }
  updateHUD();
}

/* ================== بازخورد ================== */
function showFeedback(isCorrect, title, q, points){
  const fb = $('feedback');
  const card = $('feedbackCard');
  const icon = $('feedbackIcon');
  const titleEl = $('feedbackTitle');
  const textEl = $('feedbackText');

  card.className = 'feedback-card ' + (isCorrect ? 'good' : 'bad');
  icon.textContent = isCorrect ? '✅' : '❌';
  titleEl.className = 'feedback-title ' + (isCorrect ? 'good' : 'bad');
  titleEl.textContent = title;

  let html = '';
  if (isCorrect){
    html += `<div style="font-size:15px;color:#ffd45c;font-weight:900;margin-bottom:8px">+${toFa(points)} امتیاز</div>`;
  } else {
    html += `<div style="margin-bottom:8px">پاسخ درست: <b>${q.o[q.a]}</b></div>`;
  }
  html += `<div style="font-size:12px;color:#8a9ac0">${q.e}</div>`;
  textEl.innerHTML = html;

  fb.classList.add('show');
  $('nextBtn').onclick = () => {
    fb.classList.remove('show');
    currentIdx++;
    if (lives <= 0 || currentIdx >= gameQuestions.length){
      endGame();
    } else {
      loadQuestion();
    }
  };
}

/* ================== HUD ================== */
function updateHUD(){
  $('scoreHud').textContent = '⭐ ' + toFa(score);
  const hearts = '❤️'.repeat(Math.max(0, lives)) + '🖤'.repeat(Math.max(0, MAX_LIVES - lives));
  $('livesHud').textContent = hearts;
}

/* ================== افکت ================== */
function flashScreen(type){
  const flash = $('flash');
  flash.className = 'flash';
  if (type === 'bad') flash.classList.add('bad');
  flash.classList.add('on');
  setTimeout(() => flash.classList.remove('on'), 200);
}

function spawnParticles(el, color, count){
  const rect = el.getBoundingClientRect();
  const cx = rect.left + rect.width / 2;
  const cy = rect.top + rect.height / 2;
  for (let i = 0; i < count; i++){
    const p = document.createElement('div');
    p.className = 'particle';
    const sz = 4 + Math.random() * 6;
    p.style.width = sz + 'px';
    p.style.height = sz + 'px';
    p.style.background = color;
    p.style.boxShadow = `0 0 10px ${color}`;
    p.style.left = cx + 'px';
    p.style.top = cy + 'px';
    document.body.appendChild(p);
    const angle = Math.random() * Math.PI * 2;
    const speed = 100 + Math.random() * 200;
    const vx = Math.cos(angle) * speed;
    const vy = Math.sin(angle) * speed;
    const start = performance.now();
    const anim = (now) => {
      const t = (now - start) / 1000;
      if (t > 0.8){ p.remove(); return; }
      p.style.left = (cx + vx * t) + 'px';
      p.style.top = (cy + vy * t + 200 * t * t) + 'px';
      p.style.opacity = 1 - t / 0.8;
      requestAnimationFrame(anim);
    };
    requestAnimationFrame(anim);
  }
}

/* ================== پایان بازی ================== */
function endGame(){
  clearInterval(timerInterval);
  if (score > best){
    best = score;
    localStorage.setItem('quiz_best', best);
  }

  const total = correctCount + wrongCount;
  const accuracy = total > 0 ? Math.round(correctCount / total * 100) : 0;

  $('endScore').textContent = toFa(score);
  $('endCorrect').textContent = toFa(correctCount);
  $('endWrong').textContent = toFa(wrongCount);
  $('endAccuracy').textContent = toFa(accuracy) + '٪';

  let icon = '🏆', title = 'عالی بود!', msg = '';
  if (lives <= 0){
    icon = '💔'; title = 'جان‌هایت تمام شد!';
    msg = 'نگران نباش، دوباره تلاش کن! 💪';
  } else if (accuracy >= 90){
    icon = '🏆'; title = 'فوق‌العاده!';
    msg = 'تو یک نابغه واقعی هستی! 🌟';
  } else if (accuracy >= 70){
    icon = '🥈'; title = 'خیلی خوب!';
    msg = 'با کمی تمرین بهتر هم می‌شوی! 💪';
  } else if (accuracy >= 50){
    icon = '🥉'; title = 'خوب بود!';
    msg = 'باز هم تمرین کن تا بهتر شوی! 📚';
  } else {
    icon = '📚'; title = 'باز هم تلاش کن!';
    msg = 'با تمرین بیشتر حتماً بهتر می‌شوی! 🎯';
  }

  $('endIcon').textContent = icon;
  $('endTitle').textContent = title;
  $('endSub').textContent = 'نتیجه شما';
  $('endMessage').innerHTML = msg + `<br><br><span style="font-size:11px;color:#6b7a9e">🏆 بهترین امتیاز: ${toFa(best)}</span>`;

  $('gameScreen').classList.add('hidden');
  $('endScreen').classList.remove('hidden');
}

/* ================== تبدیل ================== */
function toFa(n){
  return String(n).replace(/\d/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
}

/* ================== شروع اولیه ================== */
updateInfo();
</script>
</body></html>
