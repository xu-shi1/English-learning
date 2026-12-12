<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>My Vocabulary Builder</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background: #1a1a2e;
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            color: #fff;
            overflow: hidden;
        }
        .app-container {
            width: 90%;
            max-width: 420px;
            text-align: center;
        }
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding: 0 10px;
        }
        h1 {
            font-size: 1.2rem;
            font-weight: 500;
            color: #4facfe;
        }
        .progress-badge {
            background: rgba(79, 172, 254, 0.2);
            color: #4facfe;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
            border: 1px solid #4facfe;
        }
        
        /* 卡片样式 */
        .card-scene {
            width: 100%;
            height: 360px;
            perspective: 1200px;
            cursor: pointer;
            margin-bottom: 25px;
        }
        .card {
            width: 100%;
            height: 100%;
            position: relative;
            transition: transform 0.6s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }
        .card.is-flipped {
            transform: rotateY(180deg);
        }
        .card-face {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 24px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 25px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
        }
        .card-front {
            background: linear-gradient(145deg, #ffffff, #f0f0f0);
            color: #1a1a2e;
        }
        .card-back {
            background: linear-gradient(145deg, #00f2fe, #4facfe);
            color: #fff;
            transform: rotateY(180deg);
            padding: 30px 25px;
        }
        .word-en {
            font-size: 2.6rem;
            font-weight: bold;
            margin-bottom: 8px;
            word-break: break-word;
        }
        .phonetic {
            font-size: 1.1rem;
            color: #666;
            margin-bottom: 15px;
        }
        .definition {
            font-size: 1.1rem;
            line-height: 1.6;
            text-align: left;
            overflow-y: auto;
            max-height: 240px;
            width: 100%;
        }
        .hint {
            font-size: 0.8rem;
            color: #999;
            position: absolute;
            bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .card-back .hint {
            color: rgba(255,255,255,0.7);
        }
        
        /* 按钮区 */
        .actions {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
        }
        button {
            border: none;
            border-radius: 16px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 15px 0;
        }
        button:active {
            transform: scale(0.96);
        }
        .btn-skip {
            flex: 1;
            background: rgba(255,255,255,0.1);
            color: #fff;
        }
        .btn-learned {
            flex: 2;
            background: #10b981;
            color: #fff;
            box-shadow: 0 5px 15px rgba(16, 185, 129, 0.4);
        }
        
        /* 发音键 */
        .speak-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(0,0,0,0.05);
            border-radius: 50%;
            width: 44px;
            height: 44px;
            border: none;
            font-size: 1.4rem;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .speak-btn:active {
            transform: scale(1.15);
            background: rgba(0,0,0,0.1);
        }

        .reset-btn {
            background: none;
            border: none;
            color: #ff6b6b;
            font-size: 0.85rem;
            text-decoration: underline;
            margin-top: 10px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <div class="app-container">
        <div class="header">
            <h1>Vocabulary Builder</h1>
            <div class="progress-badge" id="progressBadge">0 / 0</div>
        </div>
        
        <div class="card-scene" id="cardScene">
            <div class="card" id="card">
                <div class="card-face card-front">
                    <button class="speak-btn" id="speakBtn" title="Listen">🔊</button>
                    <div class="word-en" id="enWord">Loading...</div>
                    <div class="phonetic" id="phoneticText"></div>
                    <div class="hint">Tap to reveal meaning</div>
                </div>
                <div class="card-face card-back">
                    <div class="definition" id="cnWord">Fetching definition...</div>
                    <div class="hint">Tap to go back</div>
                </div>
            </div>
        </div>

        <div class="actions">
            <!-- 跳过：不记录，直接换下一个 -->
            <button class="btn-skip" onclick="nextWord(false)">Skip</button>
            <!-- 认识：记录进度，存入记忆库 -->
            <button class="btn-learned" onclick="nextWord(true)">I know it</button>
        </div>
        
        <button class="reset-btn" onclick="resetProgress()">Reset my progress</button>
    </div>

    <script>
        // 👇 你可以随意在这里增加你的单词（每次增加或删除，进度会自动适配）👇
        const myWordBank = [
            "serendipity", "ephemeral", "resilience", "eloquent", "ineffable", 
            "meticulous", "ubiquitous", "paradigm", "empathy", "integrity",
            "benevolent", "ambiguous", "candid", "diligent", "frugal",
            "gregarious", "hypothesis", "impeccable", "lucid", "novice",
            "obsolete", "pragmatic", "quaint", "robust", "scrutinize",
            "tenacious", "unanimous", "versatile", "wary", "zeal"
        ];

        // 获取本地记忆数据（存在用户浏览器里的进度）
        let learnedWords = JSON.parse(localStorage.getItem('myLearnedWords')) || [];
        let currentWord = "";
        
        // UI 元素
        const card = document.getElementById('card');
        const enWordEl = document.getElementById('enWord');
        const phoneticEl = document.getElementById('phoneticText');
        const cnWordEl = document.getElementById('cnWord');
        const progressBadge = document.getElementById('progressBadge');
        const speakBtn = document.getElementById('speakBtn');

        // 初始化进度显示
        function updateProgress() {
            progressBadge.textContent = `${learnedWords.length} / ${myWordBank.length}`;
            if (learnedWords.length === myWordBank.length) {
                enWordEl.textContent = "🎉 All Done!";
                phoneticEl.textContent = "";
                cnWordEl.textContent = "You have learned all the words in this list. Click 'Reset my progress' to start over.";
                progressBadge.textContent = "Completed";
            }
        }

        // 获取下一个还没背过的单词
        async function loadWord() {
            // 找出还没背过的单词
            const unlearnedWords = myWordBank.filter(w => !learnedWords.includes(w));
            
            if (unlearnedWords.length === 0) {
                updateProgress();
                return; // 全都背完了
            }

            // 随机挑一个没背过的
            currentWord = unlearnedWords[Math.floor(Math.random() * unlearnedWords.length)];
            
            // 重置卡片状态
            card.classList.remove('is-flipped');
            enWordEl.textContent = currentWord;
            phoneticEl.textContent = "Loading...";
            cnWordEl.textContent = "Fetching definition...";
            
            updateProgress();

            // 联网查词典
            try {
                const res = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${currentWord}`);
                const data = await res.json();
                
                if (data && data.length > 0) {
                    const wordData = data[0];
                    
                    // 音标
                    let phonetic = "";
                    if (wordData.phonetics && wordData.phonetics.length > 0) {
                        phonetic = wordData.phonetics.find(p => p.text)?.text || "";
                    }
                    phoneticEl.textContent = phonetic;
                    
                    // 释义
                    let definitionsHtml = "";
                    if (wordData.meanings && wordData.meanings.length > 0) {
                        const meaning = wordData.meanings[0];
                        definitionsHtml += `<div style="margin-bottom:8px; font-size:0.9rem; opacity:0.9; font-weight:bold; text-transform:uppercase;">(${meaning.partOfSpeech})</div>`;
                        
                        meaning.definitions.slice(0, 2).forEach(def => {
                            definitionsHtml += `<div style="margin-bottom:12px; font-size:1.1rem;">• ${def.definition}</div>`;
                        });
                    }
                    cnWordEl.innerHTML = definitionsHtml || "No definition found.";
                } else {
                    phoneticEl.textContent = "";
                    cnWordEl.textContent = "Definition not found in online dictionary.";
                }
            } catch (error) {
                phoneticEl.textContent = "";
                cnWordEl.textContent = "Network error. Please check your connection.";
            }
        }

        // 卡片翻转
        card.addEventListener('click', (e) => {
            if(e.target.closest('.speak-btn')) return; 
            card.classList.toggle('is-flipped');
        });

        // 语音朗读
        speakBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            if (!currentWord) return;
            window.speechSynthesis.cancel();
            const utterance = new SpeechSynthesisUtterance(currentWord);
            utterance.lang = 'en-US'; 
            utterance.rate = 0.85; 
            window.speechSynthesis.speak(utterance);
        });

        // 下一个单词逻辑
        function nextWord(isLearned) {
            if (isLearned) {
                // 如果点击了 "I know it"，就把单词存入记忆库
                if (currentWord && !learnedWords.includes(currentWord)) {
                    learnedWords.push(currentWord);
                    // 保存到浏览器的本地存储中
                    localStorage.setItem('myLearnedWords', JSON.stringify(learnedWords));
                }
            }
            // 加载下一个
            loadWord();
        }

        // 重置进度
        function resetProgress() {
            if(confirm("Are you sure you want to clear your learning progress?")) {
                learnedWords = [];
                localStorage.removeItem('myLearnedWords');
                loadWord();
            }
        }

        // 启动
        window.onload = loadWord;
    </script>
</body>
</html>
