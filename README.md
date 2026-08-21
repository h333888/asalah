<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار المعلومات الشامل</title>
    <style>
        :root {
            --primary-color: #1f2937;
            --accent-color: #ef4444;
            --success-color: #10b981;
            --error-color: #ef4444;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-color: #1f2937;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: var(--card-bg);
            padding: 40px 30px;
            border-radius: 24px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
            width: 100%;
            max-width: 480px;
            text-align: center;
        }

        /* شاشة تسجيل الدخول */
        .login-screen h2 {
            font-size: 1.8rem;
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        .login-screen p {
            color: #6b7280;
            margin-bottom: 25px;
            font-size: 1rem;
        }

        .login-input {
            width: 100%;
            padding: 14px 20px;
            border: 1px solid #d1d5db;
            border-radius: 12px;
            font-size: 1.1rem;
            text-align: center;
            margin-bottom: 20px;
            box-sizing: border-box;
            outline: none;
            transition: border-color 0.2s;
        }

        .login-input:focus {
            border-color: var(--primary-color);
        }

        .error-msg {
            color: var(--error-color);
            font-size: 0.9rem;
            margin-bottom: 15px;
            display: none;
        }

        /* تنسيق المؤقت الدائري */
        .timer-container {
            position: relative;
            width: 90px;
            height: 90px;
            margin: 0 auto 25px auto;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .timer-container svg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            transform: rotate(-90deg);
        }

        .timer-container circle {
            fill: none;
            stroke-width: 6;
        }

        .timer-bg {
            stroke: #e5e7eb;
        }

        .timer-progress {
            stroke: var(--accent-color);
            stroke-dasharray: 251; /* 2 * pi * r (r=40) */
            stroke-dashoffset: 0;
            stroke-linecap: round;
            transition: stroke-dashoffset 1s linear;
        }

        .timer-text {
            font-size: 1.6rem;
            font-weight: bold;
            color: var(--text-color);
            z-index: 2;
        }

        .question-title {
            font-size: 1.35rem;
            font-weight: bold;
            margin-bottom: 30px;
            color: #111827;
            line-height: 1.5;
        }

        .options-list {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .option-btn {
            background-color: #ffffff;
            border: 1px solid #f0f0f0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
            padding: 16px 20px;
            border-radius: 16px;
            text-align: right;
            font-size: 1.1rem;
            font-weight: 500;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: flex-start;
            transition: all 0.2s ease;
            color: #1f2937;
        }

        .option-btn span {
            font-weight: bold;
            margin-left: 20px;
            color: #374151;
            font-size: 1.1rem;
            min-width: 20px;
        }

        .option-btn:hover:not(:disabled) {
            border-color: #d1d5db;
            background-color: #f9fafb;
        }

        .option-btn.correct {
            background-color: #d1fae5 !important;
            border-color: var(--success-color) !important;
            color: #065f46;
        }

        .option-btn.correct span {
            color: #065f46;
        }

        .option-btn.incorrect {
            background-color: #fee2e2 !important;
            border-color: var(--error-color) !important;
            color: #991b1b;
        }

        .option-btn.incorrect span {
            color: #991b1b;
        }

        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
        }

        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 10px 22px;
            border-radius: 12px;
            font-size: 1rem;
            cursor: pointer;
            transition: opacity 0.2s;
            width: 100%;
        }

        .btn:hover {
            opacity: 0.85;
        }

        .btn:disabled {
            background-color: #d1d5db;
            cursor: not-allowed;
        }

        .score-screen h2 {
            font-size: 2rem;
            color: var(--primary-color);
            margin-bottom: 15px;
        }
    </style>
</head>
<body>

    <div class="container" id="quiz-container">
        <!-- شاشة إدخال رمز الدخول -->
        <div id="login-screen" class="login-screen">
            <h2>تسجيل الدخول</h2>
            <p>الرجاء إدخال رمز الدخول لبدء الاختبار</p>
            <input type="password" id="passcode-input" class="login-input" placeholder="أدخل الرمز هنا" />
            <div id="error-msg" class="error-msg">رمز الدخول غير صحيح، حاول مرة أخرى.</div>
            <button class="btn" onclick="verifyPasscode()">دخول</button>
        </div>

        <!-- محتوى الاختبار (مخفي حتى يتم تسجيل الدخول) -->
        <div id="quiz-main-content" style="display: none;">
            <!-- المؤقت الدائري -->
            <div class="timer-container" id="timer-box">
                <svg>
                    <circle class="timer-bg" cx="45" cy="45" r="40"></circle>
                    <circle class="timer-progress" id="timer-progress" cx="45" cy="45" r="40"></circle>
                </svg>
                <div class="timer-text" id="timer-display">20</div>
            </div>

            <div id="quiz-content">
                <!-- سيتم تعبئة الأسئلة برمجياً هنا -->
            </div>

            <div class="nav-buttons" id="nav-buttons-container" style="display: flex;">
                <button class="btn" id="prev-btn" onclick="prevQuestion()" disabled style="width: 48%;">السابق</button>
                <button class="btn" id="next-btn" onclick="nextQuestion()" disabled style="width: 48%;">التالي</button>
            </div>
        </div>
    </div>

    <script>
        const questions = [
            { q: "أي مدينة تُعرف باسم «مدينة الضباب»؟", options: ["لندن", "باريس", "أمستردام"], answer: 0 },
            { q: "ما أكبر قارة من حيث المساحة؟", options: ["آسيا", "أفريقيا", "أوروبا"], answer: 0 },
            { q: "ما عاصمة أستراليا؟", options: ["كانبيرا", "سيدني", "ملبورن"], answer: 0 },
            { q: "كم عدد ألوان قوس قزح؟", options: ["7", "6", "8"], answer: 0 },
            { q: "كم دقيقة في ساعتين؟", options: ["120", "100", "90"], answer: 0 },
            { q: "كم مرة يمكنك طرح 10 من 100؟", options: ["10 مرات", "مرة واحدة", "لا يمكن"], answer: 1 },
            { q: "كم شهرًا يحتوي على 28 يومًا؟", options: ["شهر واحد", "جميع الشهور", "4 شهور"], answer: 1 },
            { q: "كم يبلغ طول الأوعية الدموية في جسم الإنسان؟", options: ["أكثر من 100 ألف كم", "10 آلاف كم", "100 كم"], answer: 0 },
            { q: "أي مخلوق يمتلك أكبر عين؟", options: ["الحوت الأزرق", "الحبار العملاق", "القرش الأبيض"], answer: 1 },
            { q: "5 قطط تصيد 5 فئران في 5 دقائق، كم تحتاج قطة واحدة؟", options: ["دقيقة", "5 دقائق", "25 دقيقة"], answer: 1 },
            { q: "مجموع عمري وأخي 20، وأنا أكبر منه بـ4 سنوات. كم عمري؟", options: ["10", "12", "14"], answer: 1 },
            { q: "عدد إذا ضربته في نفسه ثم أضفت إليه نفسه أصبح 30؟", options: ["5", "6", "10"], answer: 0 },
            { q: "وش معنى «مِدحام»؟", options: ["يمدح نفسه", "يزاحم الناس", "صوته مزعج"], answer: 1 },
            { q: "وش معنى «يَهَوِّل» في الجنوب؟", options: ["يكذب", "يبالغ بالمدح", "يصدق"], answer: 1 },
            { q: "وش معنى «عَجِي»؟", options: ["وصف الشكل", "شخص معصب", "طفل صغير"], answer: 2 },
            { q: "وش معنى «المجبّب» في نجّد؟", options: ["غرفة النوم", "صالة مكشوفة", "المطبخ"], answer: 1 },
            { q: "وش معنى «تِلِيموا»؟", options: ["تجمعوا", "تكلموا", "مكان مزدحم"], answer: 0 },
            { q: "ما عاصمة أذربيجان؟", options: ["باكو", "يريفان", "تبليسي"], answer: 0 },
            { q: "ما عاصمة تركيا؟", options: ["إسطنبول", "أنقرة", "إزمير"], answer: 1 },
            { q: "أين بدأ نزول الوحي؟", options: ["غار حراء", "غار ثور", "جبل أحد"], answer: 0 },
            { q: "من الخليفة الذي وحّد المصاحف؟", options: ["عمر", "عثمان", "علي"], answer: 1 },
            { q: "كم صلاة فُرضت أولًا ليلة المعراج؟", options: ["5", "10", "50"], answer: 2 },
            { q: "في أي دولة يُمنع مضغ العلكة في بعض الأماكن؟", options: ["اليابان", "سنغافورة", "كوريا الجنوبية"], answer: 1 },
            { q: "أين ظهرت لعبة الشطرنج قديمًا؟", options: ["الهند", "الصين", "إيران"], answer: 0 },
            { q: "أي مسلسل تدور أحداثه حول عائلة «والتون»؟", options: ["Wednesday", "Stranger Things", "لا شيء مما سبق"], answer: 2 },
            { q: "أي دولة تملك أكبر عدد من الجزر؟", options: ["إندونيسيا", "السويد", "اليابان"], answer: 1 },
            { q: "ما الذي يجعل الفشار ينفجر؟", options: ["الهواء", "ماء", "الزيت"], answer: 1 },
            { q: "أي اختراع جاء أولًا؟", options: ["الهاتف", "التلفزيون", "الإنترنت"], answer: 0 },
            { q: "ممّ تُصنع معظم أقلام الرصاص؟", options: ["الرصاص", "الجرافيت", "الفحم"], answer: 1 },
            { q: "أيهما ظهر أولًا؟", options: ["ساعة اليد", "ساعة الجيب", "الساعة الذكية"], answer: 1 },
            { q: "لماذا تفضّل شركات الطيران اللون الأبيض؟", options: ["أسهل في الصيانة", "أسرع", "أوفر للوقود"], answer: 0 },
            { q: "لماذا توجد قطعة معدنية في نهاية شريط القياس؟", options: ["لتثبيت الشريط", "لزيادة الدقة", "لتحديد البداية"], answer: 0 },
            { q: "لماذا توجد مرآة في بعض المصاعد؟", options: ["لتوسيع المكان بصريًا", "لزيادة الإضاءة", "لتقليل الضوضاء"], answer: 0 },
            { q: "ما أطول نهر في العالم؟", options: ["الأمازون", "النيل", "السيانغتسي"], answer: 1 },
            { q: "أي دولة تمتلك أكبر عدد من الأهرامات؟", options: ["مصر", "السودان", "المكسيك"], answer: 1 },
            { q: "ما اللون الحقيقي للصندوق الأسود؟", options: ["أسود", "برتقالي", "أخضر"], answer: 1 }
        ];

        let currentQuestion = 0;
        let userAnswers = new Array(questions.length).fill(null);
        let timeLeft = 20;
        let timerInterval = null;
        const totalTime = 20;
        const circumference = 251; // محيط الدائرة (2 * pi * 40)

        function verifyPasscode() {
            const inputVal = document.getElementById('passcode-input').value;
            const errorMsg = document.getElementById('error-msg');

            if (inputVal === "171718") {
                document.getElementById('login-screen').style.display = 'none';
                document.getElementById('quiz-main-content').style.display = 'block';
                loadQuestion();
            } else {
                errorMsg.style.display = 'block';
                document.getElementById('passcode-input').value = '';
            }
        }

        // السماح بالدخول عبر الضغط على Enter في حقل الإدخال
        document.getElementById('passcode-input').addEventListener('keypress', function (e) {
            if (e.key === 'Enter') {
                verifyPasscode();
            }
        });

        function updateTimerVisual() {
            const timerDisplay = document.getElementById('timer-display');
            const progressCircle = document.getElementById('timer-progress');
            
            timerDisplay.innerText = timeLeft < 10 ? `0${timeLeft}` : timeLeft;
            
            const offset = circumference - (timeLeft / totalTime) * circumference;
            progressCircle.style.strokeDashoffset = offset;
        }

        function startTimer() {
            clearInterval(timerInterval);
            timeLeft = totalTime;
            updateTimerVisual();

            timerInterval = setInterval(() => {
                timeLeft--;
                updateTimerVisual();

                if (timeLeft <= 0) {
                    clearInterval(timerInterval);
                    if (userAnswers[currentQuestion] === null) {
                        userAnswers[currentQuestion] = -1; 
                    }
                    
                    if (currentQuestion < questions.length - 1) {
                        currentQuestion++;
                        loadQuestion();
                    } else {
                        showScore();
                    }
                }
            }, 1000);
        }

        function loadQuestion() {
            const q = questions[currentQuestion];
            const content = document.getElementById('quiz-content');
            const arabicLetters = ["أ", "ب", "ج", "د"];
            
            let optionsHTML = '';
            q.options.forEach((opt, index) => {
                let btnClass = 'option-btn';
                let disabledAttr = '';
                
                if (userAnswers[currentQuestion] !== null) {
                    disabledAttr = 'disabled';
                    if (index === q.answer) {
                        btnClass += ' correct';
                    } else if (index === userAnswers[currentQuestion]) {
                        btnClass += ' incorrect';
                    }
                }

                optionsHTML += `
                    <button class="${btnClass}" ${disabledAttr} onclick="selectOption(${index})">
                        <span>${arabicLetters[index]}</span>
                        ${opt}
                    </button>
                `;
            });

            content.innerHTML = `
                <div class="question-title">${q.q}</div>
                <div class="options-list">
                    ${optionsHTML}
                </div>
            `;

            document.getElementById('nav-buttons-container').style.display = 'flex';
            document.getElementById('prev-btn').disabled = currentQuestion === 0;
            
            const nextBtn = document.getElementById('next-btn');
            nextBtn.disabled = userAnswers[currentQuestion] === null || userAnswers[currentQuestion] === -1;
            nextBtn.innerText = (currentQuestion === questions.length - 1) ? "عرض النتيجة" : "التالي";

            if (userAnswers[currentQuestion] === null) {
                startTimer();
                document.getElementById('timer-box').style.display = 'flex';
            } else {
                clearInterval(timerInterval);
                document.getElementById('timer-box').style.display = 'none';
            }
        }

        function selectOption(index) {
            clearInterval(timerInterval);
            userAnswers[currentQuestion] = index;
            loadQuestion();
        }

        function nextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                loadQuestion();
            } else {
                showScore();
            }
        }

        function prevQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                loadQuestion();
            }
        }

        function showScore() {
            clearInterval(timerInterval);
            let finalScore = 0;
            userAnswers.forEach((ans, index) => {
                if (ans === questions[index].answer) {
                    finalScore++;
                }
            });

            const content = document.getElementById('quiz-content');
            content.innerHTML = `
                <div class="score-screen">
                    <h2>انتهى الاختبار! 🎉</h2>
                    <p style="font-size: 1.15rem; color: #4b5563; margin-bottom: 20px;">لقد أجبت بشكل صحيح على <strong>${finalScore}</strong> من أصل <strong>${questions.length}</strong> سؤالاً.</p>
                </div>
            `;
            
            document.getElementById('nav-buttons-container').style.display = 'none';
            document.getElementById('timer-box').style.display = 'none';
        }
    </script>
</body>
</html>
