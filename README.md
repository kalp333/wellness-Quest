# wellness-Quest[Index.html](https://github.com/user-attachments/files/21799531/Index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wellness Quest</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f0f5f9; }
    h1 { text-align: center; }
    p { text-align: center; font-style: italic; color: #555; }
    .quiz { background: #fff; padding: 15px; margin: 10px 0; border-radius: 10px; box-shadow: 0 2px 4px rgba(0,0,0,0.1);}
    label { display: block; margin: 8px 0; }
    button { background: #4CAF50; color: white; border: none; padding: 10px; border-radius: 5px; cursor: pointer; margin-top: 10px; width: 100%; font-size: 16px;}
    canvas { background: #fff; padding: 10px; border-radius: 10px; margin-top: 20px; }
    .result { margin-top: 20px; font-weight: bold; text-align: center; }
    .badge { text-align: center; margin-top: 15px; font-size: 18px; }

    /* Modal */
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.6); justify-content: center; align-items: center; }
    .modal-content { background: white; padding: 20px; border-radius: 10px; text-align: center; width: 320px; }
    .modal-content h2 { margin-bottom: 15px; }
    .modal-content button { width: 80%; margin-top: 10px; }
  </style>
</head>
<body>
  <h1>🛡️ Wellness Quest</h1>
  <p>Track your wellness journey and unlock daily strength!</p>

  <!-- Subscription Modal -->
  <div class="modal" id="subscriptionModal">
    <div class="modal-content">
      <h2>Subscribe to Wellness Quest</h2>
      <p>Choose your plan and unlock full features:</p>
      <button onclick="subscribe('monthly')">Monthly – ₹199</button>
      <button onclick="subscribe('yearly')">Yearly – ₹1999</button>
      <button onclick="subscribe('lifetime')">Lifetime – ₹3499</button>
      <hr>
      <button onclick="startFreeTrial()">Start 30-Day Free Trial</button>
    </div>
  </div>

  <!-- Quizzes -->
  <div id="quizSection" style="display:none;">
    <div class="quiz">
      <h3>Mood</h3>
      <label>How happy are you today? (1–5): 
        <input type="number" id="mood" min="1" max="5" />
      </label>
    </div>

    <div class="quiz">
      <h3>Stress</h3>
      <label>How stressed are you feeling? (1–5): 
        <input type="number" id="stress" min="1" max="5" />
      </label>
    </div>

    <div class="quiz">
      <h3>Physical Wellness</h3>
      <label>How energetic are you today? (1–5): 
        <input type="number" id="physical" min="1" max="5" />
      </label>
    </div>

    <div class="quiz">
      <h3>Sleep Quality</h3>
      <label>How well did you sleep last night? (1–5): 
        <input type="number" id="sleep" min="1" max="5" />
      </label>
    </div>

    <div class="quiz">
      <h3>Nutrition</h3>
      <label>How healthy were your meals today? (1–5): 
        <input type="number" id="nutrition" min="1" max="5" />
      </label>
    </div>

    <div class="quiz">
      <h3>Exercise Duration</h3>
      <label>How many minutes did you exercise today? 
        <input type="number" id="exerciseTime" min="0" max="120" />
      </label>
    </div>

    <div class="quiz">
      <h3>Stretching</h3>
      <label>Did you do stretching today? (Yes = 1, No = 0): 
        <input type="number" id="stretching" min="0" max="1" />
      </label>
    </div>

    <button onclick="submitQuiz()">Submit</button>

    <canvas id="wellnessChart" width="400" height="200"></canvas>
    <div class="result" id="recommendation"></div>
    <div class="badge" id="badge"></div>
  </div>

  <script>
    let data = JSON.parse(localStorage.getItem("wellnessData")) || [];
    let streak = parseInt(localStorage.getItem("streak")) || 0;

    const modal = document.getElementById("subscriptionModal");
    const quizSection = document.getElementById("quizSection");

    // ✅ Check subscription or trial on page load
    function checkSubscription() {
      const subscription = JSON.parse(localStorage.getItem("subscription"));
      const freeTrial = JSON.parse(localStorage.getItem("freeTrial"));
      const today = new Date();

      if (subscription && subscription.active) {
        if (subscription.type !== "lifetime" && today > new Date(subscription.expiry)) {
          localStorage.removeItem("subscription");
          modal.style.display = "flex";
        } else {
          showApp();
        }
      } else if (freeTrial && today < new Date(freeTrial.expiry)) {
        showApp();
      } else {
        modal.style.display = "flex";
      }
    }

    // ✅ Handle subscription purchase
    function subscribe(type) {
      let expiry = null;
      const now = new Date();

      if (type === 'monthly') {
        expiry = new Date(now.setMonth(now.getMonth() + 1));
      } else if (type === 'yearly') {
        expiry = new Date(now.setFullYear(now.getFullYear() + 1));
      } else if (type === 'lifetime') {
        expiry = 'lifetime';
      }

      localStorage.setItem("subscription", JSON.stringify({ active: true, type, expiry }));
      modal.style.display = "none";
      showApp();
    }

    // ✅ Start 30-Day Free Trial
    function startFreeTrial() {
      const expiryDate = new Date();
      expiryDate.setDate(expiryDate.getDate() + 30);
      localStorage.setItem("freeTrial", JSON.stringify({ expiry: expiryDate }));
      modal.style.display = "none";
      showApp();
    }

    // ✅ Show the quiz app
    function showApp() {
      quizSection.style.display = "block";
      if (data.length) {
        showChart();
        showBadge(streak);
      }
    }

    // ✅ Quiz submission
    function submitQuiz() {
      const mood = parseInt(document.getElementById("mood").value);
      const stress = parseInt(document.getElementById("stress").value);
      const physical = parseInt(document.getElementById("physical").value);
      const sleep = parseInt(document.getElementById("sleep").value);
      const nutrition = parseInt(document.getElementById("nutrition").value);
      const exerciseTime = parseInt(document.getElementById("exerciseTime").value);
      const stretching = parseInt(document.getElementById("stretching").value);

      if (!mood || !stress || !physical || !sleep || !nutrition || isNaN(exerciseTime) || isNaN(stretching)) {
        alert("⚠️ Please fill all quizzes!");
        return;
      }

      const today = new Date().toLocaleDateString();
      data.push({ date: today, mood, stress, physical, sleep, nutrition, exerciseTime, stretching });
      localStorage.setItem("wellnessData", JSON.stringify(data));

      streak++;
      localStorage.setItem("streak", streak);

      showChart();
      showRecommendation(mood, stress, physical, sleep, nutrition, exerciseTime, stretching);
      showBadge(streak);
    }

    // ✅ Show chart
    function showChart() {
      const labels = data.map(d => d.date);
      const moodData = data.map(d => d.mood);
      const stressData = data.map(d => d.stress);
      const physicalData = data.map(d => d.physical);
      const sleepData = data.map(d => d.sleep);
      const nutritionData = data.map(d => d.nutrition);

      const ctx = document.getElementById("wellnessChart").getContext("2d");
      new Chart(ctx, {
        type: "line",
        data: {
          labels,
          datasets: [
            { label: "Mood", data: moodData, borderColor: "blue", fill: false },
            { label: "Stress", data: stressData, borderColor: "red", fill: false },
            { label: "Physical", data: physicalData, borderColor: "green", fill: false },
            { label: "Sleep", data: sleepData, borderColor: "purple", fill: false },
            { label: "Nutrition", data: nutritionData, borderColor: "orange", fill: false }
          ]
        },
        options: { responsive: true }
      });
    }

    // ✅ Show recommendation
    function showRecommendation(mood, stress, physical, sleep, nutrition, exerciseTime, stretching) {
      let rec = "✅ You're balanced! Keep it up!";
      if (stress >= 4) rec = "🧘 Try deep breathing or meditation.";
      else if (mood <= 2) rec = "😊 Do something fun or talk to a friend.";
      else if (physical <= 2) rec = "🏃‍♂️ Try light exercise or stretching.";
      else if (sleep <= 2) rec = "😴 Aim for better sleep tonight.";
      else if (nutrition <= 2) rec = "🥗 Try adding more veggies and fruits.";
      else if (exerciseTime < 20) rec = "💪 Increase exercise time for better health.";
      else if (stretching === 0) rec = "🤸 Do some stretching to stay flexible.";
      document.getElementById("recommendation").innerText = rec;
    }

    // ✅ Show streak badge
    function showBadge(streak) {
      let badgeText = "";
      if (streak >= 7) badgeText = "🏅 Wellness Champion – 7-Day Streak!";
      else if (streak >= 3) badgeText = "🥉 Consistency Starter – 3-Day Streak!";
      else badgeText = "⭐ Keep going! Streak: " + streak + " day(s)";
      document.getElementById("badge").innerText = badgeText;
    }

    // ✅ Run on load
    checkSubscription();
  </script>
</body>
</html>
