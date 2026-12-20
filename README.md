# مختبر ضبط PID لمسيّرات FPV | Drone FPV PID Tuning Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة طائرات مسيّرة | Drone Engineering

▶️ **المعاينة الحية | Live preview:** https://murtaza-omr.github.io/drone-fpv-pid-tuning-lab/

## العربية

مشروع حقيقي يحلّل سجل **Betaflight Blackbox** المُصدَّر CSV داخل متصفحك بالكامل (لا يُرفع أي سجل لأي خادم):

- **لوحة تحكم بارزة:** درجة ضبط بخصومات معلنة، خطأ تتبّع RMSE، زمن استجابة 50٪ من وسيط الخطوات، تجاوز الخطوة، عدد الخطوات، ضوضاء الجايرو RMS، قمة طيف FFT، وتشبّع المحركات — كلها محسوبة من سجلك الفعلي.
- **استجابة خطوة حقيقية:** اكتشاف قفزات setpoint وتطبيع استجابة الجايرو (وسيط كل الخطوات): تجاوز، زمن ذروة، صعود 10–90٪، تأخير 50٪، استقرار ±10٪.
- **طيف ضوضاء الجايرو:** FFT بطريقة Welch لباقي الجايرو بعد إزالة الحركة البطيئة (30–500 Hz) مع طاقة النطاقات وقمة الطيف.
- **الضوضاء حسب الخانق** وتشبّع المحركات، ومقارنة لقطة قبل/بعد محفوظة محلياً.
- **توصيات PID بقواعد شفافة** مع سبب كل تغيير وCLI جاهز للنسخ (`set p_roll = ...`) — طبّق تغييراً صغيراً واحداً كل مرة وراقب حرارة المحركات.
- **مساعد صابونة AI** 🔴 داخل المشروع يشرح المشروع وبياناتك، ثنائي اللغة عربي RTL / إنجليزي LTR.

حدود صادقة: ملفات `.bbl/.bfl` الثنائية تُصدَّر CSV أولاً من Blackbox Explorer؛ التوصيات استدلالية من سجل واحد وليست ضبطاً تلقائياً مضموناً. العيّنة المدمجة بيانات اصطناعية مُعلَّمة صراحة للتجربة فقط وتُحلَّل تلقائياً عند الفتح (وموسومة في CLI والتصدير). أسئلة صابونة العامة تُرسل لخادم صابونة؛ بيانات السجل والتحليل تبقى محلية.

### طريقة الاستخدام
1. فعّل Blackbox في Betaflight بمعدل 1–2kHz، وطِر 60–90 ثانية بحركات حادة منفصلة لكل محور.
2. افتح السجل في Blackbox Explorer وصدّره CSV.
3. ارفع الـCSV هنا، اختر المحور (Roll/Pitch/Yaw)، واقرأ لوحة التحكم.
4. أدخل PID الحالي، راجع التوصية وسببها، انسخ CLI بعد حفظ `diff all`.
5. احفظ لقطة قبل التغيير، غيّر شيئاً واحداً صغيراً، أعد الطيران، وقارن باللقطة على نفس المحور.

## English

A real project that analyzes a **Betaflight Blackbox** CSV export entirely in your browser (no log is uploaded anywhere):

- **Prominent dashboard:** tune score with declared deductions, tracking RMSE, 50% step-response time, step overshoot, step count, gyro-noise RMS, FFT spectrum peak, and motor saturation — all computed from your actual log.
- **Real step response:** setpoint-jump detection with normalized gyro response (median of all steps): overshoot, peak time, 10–90% rise, 50% delay, ±10% settling.
- **Gyro noise spectrum:** Welch FFT of gyro residual after removing slow motion (30–500 Hz) with band energies and spectrum peak.
- **Noise by throttle**, motor saturation (% of motor samples at ≥98% of their detected scale range), a snapshot saved before a tune change and compared with the next log on the same axis, and source-labelled JSON/CSV exports.
- **Transparent-rule PID recommendations** with a reason for every change and copy-ready CLI (`set p_roll = ...`) — apply one small change at a time and watch motor temperature.
- **Sabouna AI assistant** 🔴 inside the project explaining the project and your data, fully bilingual Arabic RTL / English LTR.

Honest limits: binary `.bbl/.bfl` files are exported to CSV from Blackbox Explorer first; recommendations are heuristics from one log, not guaranteed autotune. The built-in sample is explicitly labelled synthetic data, auto-analyzed on open (and labelled in CLI/exports). General Sabouna questions go to the Sabouna server; log data and analysis stay local.

### How to use
1. Enable Blackbox in Betaflight at 1–2 kHz, fly 60–90 s with sharp separate moves per axis.
2. Open the log in Blackbox Explorer and export CSV.
3. Upload the CSV here, pick the axis (Roll/Pitch/Yaw), read the dashboard.
4. Enter current PID, review each recommendation and its reason, copy the CLI after saving `diff all`.
5. Save a snapshot before the change, change one small thing, re-fly, and compare on the same axis.

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
