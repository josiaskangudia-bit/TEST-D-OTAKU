# TEST-D-OTAKU
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Test d’otaku</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
      color: #ffffff;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .container {
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.15);
      border-radius: 16px;
      padding: 30px;
      width: 100%;
      max-width: 650px;
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    h1 {
      margin-top: 0;
      font-size: 2rem;
      color: #ff4c60;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .subtitle {
      color: #d1d5db;
      margin-bottom: 25px;
    }

    input[type="text"] {
      width: 100%;
      max-width: 350px;
      padding: 14px 16px;
      font-size: 1rem;
      border-radius: 10px;
      border: 2px solid #ff4c60;
      background: #1a1a2e;
      color: #fff;
      outline: none;
      margin-bottom: 20px;
      text-align: center;
    }

    input[type="text"]::placeholder {
      color: #9ca3af;
    }

    .btn {
      background: #ff4c60;
      color: #fff;
      border: none;
      padding: 14px 28px;
      font-size: 1.05rem;
      font-weight: bold;
      border-radius: 10px;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .btn:hover {
      background: #e03e50;
      transform: translateY(-2px);
    }

    .hidden {
      display: none;
    }

    .header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      padding-bottom: 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.15);
      font-weight: bold;
    }

    .timer {
      background: #ff4c60;
      padding: 6px 14px;
      border-radius: 20px;
      font-size: 1rem;
    }

    .timer.warning {
      background: #f59e0b;
      color: #000;
    }

    .question-text {
      font-size: 1.25rem;
      margin-bottom: 22px;
      line-height: 1.4;
    }

    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .option-btn {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: #fff;
      padding: 14px 18px;
      border-radius: 10px;
      font-size: 1rem;
      text-align: left;
      cursor: pointer;
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .option-btn:hover:not(:disabled) {
      background: rgba(255, 76, 96, 0.3);
      border-color: #ff4c60;
    }

    .option-btn.correct {
      background: #10b981;
      border-color: #10b981;
      color: #fff;
    }

    .option-btn.wrong {
      background: #ef4444;
      border-color: #ef4444;
      color: #fff;
    }

    .score-display {
      font-size: 2.5rem;
      font-weight: bold;
      color: #ff4c60;
      margin: 15px 0;
    }

    .verdict {
      font-size: 1.35rem;
      font-weight: bold;
      padding: 18px;
      border-radius: 12px;
      margin: 20px 0;
      background: rgba(255, 255, 255, 0.1);
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- ÉCRAN D'ACCUEIL -->
    <div id="start-screen">
      <h1>Test d’otaku</h1>
      <p class="subtitle">30 questions • 30 secondes par question • 1 point par bonne réponse</p>
      <div>
        <input type="text" id="pseudo-input" placeholder="Entre ton pseudo (ex : Josias)" />
      </div>
      <button class="btn" id="start-btn">Commencer la partie</button>
    </div>

    <!-- ÉCRAN DU QUIZ -->
    <div id="quiz-screen" class="hidden">
      <div class="header-bar">
        <span id="question-counter">Question 1 / 30</span>
        <span id="player-display">Joueur : Josias</span>
        <span class="timer" id="timer-display">30s</span>
      </div>
      <div class="question-text" id="question-text"></div>
      <div class="options" id="options-container"></div>
    </div>

    <!-- ÉCRAN DE RÉSULTAT -->
    <div id="result-screen" class="hidden">
      <h1>Résultat final</h1>
      <p id="result-player"></p>
      <div class="score-display" id="score-display">0 / 30</div>
      <div class="verdict" id="verdict-text"></div>
      <button class="btn" onclick="location.reload()">Rejouer</button>
    </div>
  </div>

  <script>
    const questions = [
      { q: "Dans Naruto, comment s'appelle le meilleur ami et rival de Naruto Uzumaki ?", options: ["Sasuke Uchiwa", "Kakashi Hatake", "Gaara", "Rock Lee"], answer: 0 },
      { q: "Dans Dragon Ball, quelle est la couleur des cheveux de Goku lorsqu'il se transforme en Super Saiyen classique ?", options: ["Bleu", "Rouge", "Jaune / doré", "Blanc"], answer: 2 },
      { q: "Dans One Piece, quel couvre-chef Monkey D. Luffy porte-t-il presque tout le temps ?", options: ["Un chapeau de paille", "Une casquette rouge", "Un bandeau bleu", "Un bonnet noir"], answer: 0 },
      { q: "Dans Pokémon, quelle est l'évolution de Pikachu ?", options: ["Raichu", "Évoli", "Ronflex", "Lucario"], answer: 0 },
      { q: "Dans Demon Slayer, quel est le prénom de la petite sœur de Tanjirō ?", options: ["Shinobu", "Nezuko", "Mitsuri", "Kanao"], answer: 1 },
      { q: "Dans Death Note, quel objet permet de faire mourir une personne si on écrit son nom dedans ?", options: ["Une épée magique", "Un cahier (le Death Note)", "Un téléphone portable", "Un livre de sorts"], answer: 1 },
      { q: "Dans L'Attaque des Titans, quelles créatures géantes menacent l'humanité ?", options: ["Les Dragons", "Les Titans", "Les Goules", "Les Ombres"], answer: 1 },
      { q: "Dans My Hero Academia, quel est le surnom d'Izuku Midoriya ?", options: ["Deku", "Bakugo", "All Might", "Shoto"], answer: 0 },
      { q: "Dans Jujutsu Kaisen, quel est le prénom du professeur aux cheveux blancs et au bandeau sur les yeux ?", options: ["Megumi", "Gojo (Satoru Gojo)", "Yuji", "Nanami"], answer: 1 },
      { q: "Dans Hunter x Hunter, quel est le meilleur ami de Gon Freecss ?", options: ["Kirua (Killua) Zoldik", "Hisoka", "Kurapika", "Léolio"], answer: 0 },
      { q: "Quel est le pays d'origine des animés comme Naruto ou One Piece ?", options: ["La Corée du Sud", "Le Japon", "La Chine", "La Thaïlande"], answer: 1 },
      { q: "Dans Fairy Tail, quel animal bleu et volant accompagne Natsu ?", options: ["Happy", "Panther Lily", "Carla", "Plue"], answer: 0 },
      { q: "Dans Spy x Family, comment s'appelle la petite fille télépathe adoptée par Loid ?", options: ["Yor", "Anya", "Becky", "Fiona"], answer: 1 },
      { q: "Dans Chainsaw Man, quelle partie du corps de Denji se transforme en tronçonneuse ?", options: ["Ses pieds et ses jambes", "Sa tête et ses bras", "Son dos", "Ses mains uniquement"], answer: 1 },
      { q: "Dans Tokyo Ghoul, quel est le prénom du personnage principal qui devient une demi-goule ?", options: ["Ken Kaneki", "Touka", "Hide", "Juuzou"], answer: 0 },
      { q: "Dans One Punch Man, combien de coups faut-il généralement à Saitama pour battre ses ennemis ?", options: ["Trois coups", "Un seul coup", "Dix coups", "Cinq coups"], answer: 1 },
      { q: "Dans Black Clover, quel est le grand rêve d'Asta ?", options: ["Devenir Roi des Pirates", "Devenir l'Empereur-Mage", "Devenir Hokage", "Devenir le héros n°1"], answer: 1 },
      { q: "Dans Bleach, quelle est la couleur de cheveux du héros Ichigo Kurosaki ?", options: ["Noir", "Bleu", "Orange", "Vert"], answer: 2 },
      { q: "Dans Sword Art Online, dans quel type d'univers les joueurs se retrouvent-ils piégés au début ?", options: ["Un jeu vidéo en réalité virtuelle", "Une école de magie", "Un tournoi d'arts martiaux", "Une course automobile"], answer: 0 },
      { q: "Dans Dr. Stone, quel est le point fort principal de Senku Ishigami ?", options: ["La magie noire", "La science", "La boxe", "La télépathie"], answer: 1 },
      { q: "Dans Haikyuu!!, quel sport est au centre de l'histoire ?", options: ["Le basket-ball", "Le volley-ball", "Le football", "Le tennis"], answer: 1 },
      { q: "Dans Dragon Ball, combien existe-t-il de Dragon Balls classiques à réunir pour invoquer Shenron ?", options: ["5", "7", "9", "12"], answer: 1 },
      { q: "Dans Naruto, quel démon renard à neuf queues est scellé en Naruto ?", options: ["Shukaku", "Kurama", "Matatabi", "Gyuki"], answer: 1 },
      { q: "Dans One Piece, quel est le métier de Nami dans l'équipage du Chapeau de Paille ?", options: ["Cuisinier", "Navigatrice", "Médecin", "Charpentier"], answer: 1 },
      { q: "Dans Le Voyage de Chihiro, comment s'appelle la petite héroïne ?", options: ["Chihiro", "Mei", "Kiki", "San"], answer: 0 },
      { q: "Dans Fullmetal Alchemist, quel est le prénom du grand frère d'Alphonse ?", options: ["Edward", "Roy", "Maes", "Scar"], answer: 0 },
      { q: "Dans Pokémon, quelle phrase Sacha crie-t-il souvent en lançant une Poké Ball ?", options: ["« À l'attaque ! »", "« Poké Ball, go ! » / « Je te choisis ! »", "« En garde ! »", "« C'est parti ! »"], answer: 1 },
      { q: "Dans Demon Slayer, quel est l'élément principal lié au souffle de Tanjirō au début de la série ?", options: ["Le feu", "L'eau", "La foudre", "Le vent"], answer: 1 },
      { q: "Dans L'Attaque des Titans, quel est le prénom de l'héroïne principale ?", options: ["Mikasa Ackerman", "Hange Zoë", "Sasha Braus", "Historia Reiss"], answer: 0 },
      { q: "Dans un animé, comment appelle-t-on le générique de début ?", options: ["L'Opening", "L'Ending", "Le Filler", "L'OVA"], answer: 0 }
    ];

    let currentIndex = 0;
    let score = 0;
    let timeLeft = 30;
    let timerInterval = null;
    let playerPseudo = "Josias";

    const startScreen = document.getElementById("start-screen");
    const quizScreen = document.getElementById("quiz-screen");
    const resultScreen = document.getElementById("result-screen");

    const pseudoInput = document.getElementById("pseudo-input");
    const startBtn = document.getElementById("start-btn");

    const questionCounter = document.getElementById("question-counter");
    const playerDisplay = document.getElementById("player-display");
    const timerDisplay = document.getElementById("timer-display");
    const questionText = document.getElementById("question-text");
    const optionsContainer = document.getElementById("options-container");

    startBtn.addEventListener("click", () => {
      const entered = pseudoInput.value.trim();
      playerPseudo = entered !== "" ? entered : "Josias";

      startScreen.classList.add("hidden");
      quizScreen.classList.remove("hidden");
      playerDisplay.textContent = `Joueur : ${playerPseudo}`;
      loadQuestion();
    });

    function loadQuestion() {
      clearInterval(timerInterval);
      timeLeft = 30;
      updateTimerUI();

      const currentQ = questions[currentIndex];
      questionCounter.textContent = `Question ${currentIndex + 1} / ${questions.length}`;
      questionText.textContent = currentQ.q;
      optionsContainer.innerHTML = "";

      currentQ.options.forEach((opt, idx) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.textContent = opt;
        btn.addEventListener("click", () => selectAnswer(idx, btn));
        optionsContainer.appendChild(btn);
      });

      timerInterval = setInterval(() => {
        timeLeft--;
        updateTimerUI();
        if (timeLeft <= 0) {
          clearInterval(timerInterval);
          nextQuestion();
        }
      }, 1000);
    }

    function updateTimerUI() {
      timerDisplay.textContent = `${timeLeft}s`;
      if (timeLeft <= 10) {
        timerDisplay.classList.add("warning");
      } else {
        timerDisplay.classList.remove("warning");
      }
    }

    function selectAnswer(selectedIndex, clickedBtn) {
      clearInterval(timerInterval);
      const currentQ = questions[currentIndex];
      const allButtons = optionsContainer.querySelectorAll(".option-btn");

      allButtons.forEach((b) => (b.disabled = true));

      if (selectedIndex === currentQ.answer) {
        score++;
        clickedBtn.classList.add("correct");
      } else {
        clickedBtn.classList.add("wrong");
        allButtons[currentQ.answer].classList.add("correct");
      }

      setTimeout(nextQuestion, 900);
    }

    function nextQuestion() {
      currentIndex++;
      if (currentIndex < questions.length) {
        loadQuestion();
      } else {
        showResults();
      }
    }

    function showResults() {
      quizScreen.classList.add("hidden");
      resultScreen.classList.remove("hidden");

      document.getElementById("result-player").textContent = `Participant : ${playerPseudo}`;
      document.getElementById("score-display").textContent = `${score} / ${questions.length}`;

      const verdictText = document.getElementById("verdict-text");
      if (score >= 20) {
        verdictText.textContent = "Josias vous a félicité, vous êtes un otaku";
        verdictText.style.color = "#10b981";
      } else {
        verdictText.textContent = "Josias ne vous félicite pas, vous n’êtes pas un otaku";
        verdictText.style.color = "#ef4444";
      }
    }
  </script>
</body>
</html>
