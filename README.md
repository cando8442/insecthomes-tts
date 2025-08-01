# insecthomes-tts
영어 듣기용 TTS 문장
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Insect Homes</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: "Arial", sans-serif;
      background: #f0f8ff;
      padding: 20px;
      line-height: 1.8;
    }

    h1 {
      text-align: center;
      color: #2a5d84;
    }

    .sentence {
      padding: 10px;
      margin: 10px 0;
      border-radius: 10px;
      background: #ffffff;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      cursor: pointer;
      font-size: 1.3em;
      transition: background 0.3s;
    }

    .sentence:hover {
      background: #e6f7ff;
    }
  </style>
</head>
<body>
  <h1>Insect Homes 🐞</h1>

  <div class="sentence" onclick="speak(this.innerText)">Kids live in homes.</div>
  <div class="sentence" onclick="speak(this.innerText)">Insects live in homes, too.</div>
  <div class="sentence" onclick="speak(this.innerText)">Some insects find homes.</div>
  <div class="sentence" onclick="speak(this.innerText)">This ladybug lives in a garden.</div>
  <div class="sentence" onclick="speak(this.innerText)">This moth lives in a tree.</div>
  <div class="sentence" onclick="speak(this.innerText)">It can hide.</div>
  <div class="sentence" onclick="speak(this.innerText)">This grasshopper lives in the tall grass.</div>
  <div class="sentence" onclick="speak(this.innerText)">This beetle lives in the water.</div>
  <div class="sentence" onclick="speak(this.innerText)">It can swim!</div>
  <div class="sentence" onclick="speak(this.innerText)">Where does this snowfly live?</div>
  <div class="sentence" onclick="speak(this.innerText)">In the cold snow! Brrrr.</div>
  <div class="sentence" onclick="speak(this.innerText)">Some insects make homes.</div>
  <div class="sentence" onclick="speak(this.innerText)">Bees made this hive.</div>
  <div class="sentence" onclick="speak(this.innerText)">Wasps made this nest.</div>
  <div class="sentence" onclick="speak(this.innerText)">Red ants made this anthill.</div>
  <div class="sentence" onclick="speak(this.innerText)">These are leafcutter ants.</div>
  <div class="sentence" onclick="speak(this.innerText)">They cut lots of leaves.</div>
  <div class="sentence" onclick="speak(this.innerText)">They use the leaves to make big nests in trees.</div>
  <div class="sentence" onclick="speak(this.innerText)">Termites made this mound on the ground.</div>
  <div class="sentence" onclick="speak(this.innerText)">This termite mound is taller than a person.</div>
  <div class="sentence" onclick="speak(this.innerText)">Insect homes are amazing.</div>

  <script>
    function speak(text) {
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'en-US';
      utterance.rate = 0.8;  // 느리게 설정 (초등 2학년 수준)
      utterance.pitch = 1.0;
      utterance.volume = 1;

      // 가능한 경우 영어 원어민 목소리 선택
      const voices = window.speechSynthesis.getVoices();
      const selectedVoice = voices.find(voice => voice.lang === 'en-US' && voice.name.includes('Google'));
      if (selectedVoice) {
        utterance.voice = selectedVoice;
      }

      window.speechSynthesis.cancel();  // 이전 발음 중단
      window.speechSynthesis.speak(utterance);
    }

    // 음성 목록 로드 후 재시도
    if (speechSynthesis.onvoiceschanged !== undefined) {
      speechSynthesis.onvoiceschanged = () => {
        // for mobile voice loading fix
      };
    }
  </script>
</body>
</html>
