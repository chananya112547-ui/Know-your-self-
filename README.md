# Know-your-self-
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#167d9a">
<title>MIND CHECK</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 20px;
  background: #f2f8f4;
  font-family: sans-serif;
  color: #234735;
}

.container {
  max-width: 500px;
  margin: auto;
}

.header {
  text-align: center;
  padding: 35px 10px;
}

.logo {
  font-size: 40px;
  color: #39865e;
}

h1 {
  font-size: 29px;
  margin: 5px;
  color: #246342;
}

.subtitle {
  color: #668473;
}

.card {
  background: white;
  padding: 22px;
  border-radius: 20px;
  margin-bottom: 18px;
  box-shadow: 0 4px 15px #dce9df;
}

.question {
  padding: 15px 0;
  border-bottom: 1px solid #e7eee9;
}

.question p {
  font-weight: bold;
}

label {
  display: block;
  padding: 11px;
  margin: 7px 0;
  background: #f2f8f4;
  border-radius: 10px;
  cursor: pointer;
}

input {
  accent-color: #39865e;
}

button {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 12px;
  background: #39865e;
  color: white;
  font-size: 16px;
  font-weight: bold;
  margin-top: 15px;
  cursor: pointer;
}

button:disabled {
  opacity: .5;
}

.result {
  display: none;
  text-align: center;
}

.score {
  font-size: 55px;
  color: #39865e;
  font-weight: bold;
}

.footer {
  text-align: center;
  font-size: 12px;
  color: #82978a;
  padding: 20px;
}
</style>
</head>

<body>
<div class="container">

<header class="header">
  <div class="logo">♡</div>
  <h1>MIND CHECK</h1>
  <p class="subtitle">
    เช็กใจ ให้รู้เท่าทันความรู้สึก
  </p>
</header>

<section class="card" id="intro">
  <h2>ยินดีต้อนรับ 💚</h2>
  <p>
    เพราะสุขภาพจิตเป็นสิ่งสำคัญ
    เริ่มต้นดูแลตนเองด้วยการสำรวจ
    ความรู้สึกของคุณ
  </p>
  <p>
    แบบประเมินความเครียด (ST-5)
    ใช้เวลาประมาณ 1–2 นาที
  </p>
  <button onclick="startTest()">
    เริ่มประเมิน →
  </button>
</section>

<section class="card" id="quiz" style="display:none">
  <h2>แบบประเมินความเครียด ST-5</h2>
  <p>ประเมินความรู้สึกของคุณในช่วง 2–4 สัปดาห์ที่ผ่านมา</p>

  <form id="form">
    <div id="questions"></div>
    <button type="submit">
      ส่งคำตอบและดูผลการประเมิน
    </button>
  </form>
</section>

<section class="card result" id="result">
  <h2>ผลการประเมินของคุณ</h2>
  <div class="score" id="score"></div>
  <h3 id="level"></h3>
  <p id="advice"></p>

  <p style="font-size:12px;color:#82978a">
    ผลการประเมินเป็นเพียงการคัดกรองเบื้องต้น
    ไม่สามารถใช้แทนการวินิจฉัยโดยบุคลากรทางการแพทย์ได้
  </p>

  <button onclick="location.reload()">
    ประเมินอีกครั้ง
  </button>
</section>

<footer class="footer">
  MIND CHECK · Take care of your mind
</footer>

</div>

<script>
const questions = [
  "มีปัญหาการนอน นอนไม่หลับหรือนอนมาก",
  "มีสมาธิน้อยลง",
  "หงุดหงิด / กระวนกระวาย / ว้าวุ่นใจ",
  "รู้สึกเบื่อ เซ็ง",
  "ไม่อยากพบปะผู้คน"
];

const choices = [
  "ไม่เลย",
  "เป็นบางครั้ง",
  "บ่อยครั้ง",
  "เป็นประจำ"
];

function startTest() {
  document.getElementById("intro").style.display = "none";
  document.getElementById("quiz").style.display = "block";

  let html = "";

  questions.forEach((q, i) => {
    html += `
      <div class="question">
        <p>${i + 1}. ${q}</p>
        ${choices.map((c, v) => `
          <label>
            <input
              type="radio"
              name="q${i}"
              value="${v}"
              required>
            ${v} - ${c}
          </label>
        `).join("")}
      </div>
    `;
  });

  document.getElementById("questions").innerHTML = html;
}

document.getElementById("form")
.addEventListener("submit", function(e) {
  e.preventDefault();

  let total = 0;

  for (let i = 0; i < 5; i++) {
    const answer = document.querySelector(
      `input[name="q${i}"]:checked`
    );

    if (!answer) return;

    total += Number(answer.value);
  }

  let level, advice;

  if (total <= 4) {
    level = "ความเครียดระดับน้อย";
    advice = "ควรรักษาสมดุลในการดำเนินชีวิต พักผ่อนให้เพียงพอ และดูแลสุขภาพกายและใจอย่างสม่ำเสมอ";
  }
  else if (total <= 7) {
    level = "ความเครียดระดับปานกลาง";
    advice = "ควรหากิจกรรมเพื่อผ่อนคลายความเครียด พูดคุยกับบุคคลที่ไว้วางใจ และฝึกจัดการกับความเครียดอย่างเหมาะสม";
  }
  else if (total <= 9) {
    level = "ความเครียดระดับมาก";
    advice = "ควรใส่ใจดูแลสุขภาพจิตของตนเอง และพิจารณาขอคำปรึกษาจากบุคลากรสาธารณสุข";
  }
  else {
    level = "ความเครียดระดับรุนแรง";
    advice = "ควรปรึกษาบุคลากรสาธารณสุขหรือผู้เชี่ยวชาญด้านสุขภาพจิต เพื่อรับการประเมินและดูแลอย่างเหมาะสม";
  }

  document.getElementById("quiz").style.display = "none";
  document.getElementById("result").style.display = "block";
  document.getElementById("score").innerText = total + "/15";
  document.getElementById("level").innerText = level;
  document.getElementById("advice").innerText = advice;

  window.scrollTo(0, 0);
});
</script>

</body>
</html>

