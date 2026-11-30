<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Sofia AI</title>

<style>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #061324;
  color: #eefaff;
  font: 18px Arial;
  line-height: 1.6;
}

main {
  max-width: 850px;
  margin: auto;
  padding: 24px;
}

header {
  text-align: center;
}

h1,h2 {
  color: #8af5ff;
}

section {
  background: #102b40;
  border: 1px solid #397a95;
  border-radius: 20px;
  padding: 22px;
  margin: 20px 0;
}

button,select,textarea {
  font: inherit;
  border-radius: 10px;
  padding: 12px;
  margin: 5px 0;
}

button {
  background: #8af5df;
  color: #061324;
  border: 0;
  cursor: pointer;
}

textarea,select {
  width: 100%;
  background: #071b2d;
  color: white;
  border: 1px solid #54889d;
}

textarea {
  min-height: 100px;
}

.good {
  color: #91f3d0;
}

.bad {
  color: #ffb5b5;
}

svg {
  width: 190px;
  filter: drop-shadow(0 0 15px #35dfff);
}

.orbit {
  transform-origin: 100px 100px;
  animation: spin 12s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media(prefers-reduced-motion:reduce) {
  * {
    animation: none!important;
  }
}

</style>
</head>

<body>

<main>

<header>

<svg viewBox="0 0 200 200"
aria-label="Sofia, avatar virtuale">

<circle class="orbit"
cx="100" cy="100" r="94"
fill="none"
stroke="#8af5ff"
stroke-width="2"
stroke-dasharray="30 12"/>

<path d="M42 145Q25 25 100 25Q175 25 158 145"
fill="#245b72"
stroke="#8af5ff"/>

<path d="M35 185Q40 140 100 140Q160 140 165 185Z"
fill="#245b72"
stroke="#8af5ff"/>

<ellipse cx="100" cy="91"
rx="43" ry="55"
fill="#77c6d9"/>

<ellipse cx="83" cy="83"
rx="8" ry="4"
fill="#061324"/>

<ellipse cx="117" cy="83"
rx="8" ry="4"
fill="#061324"/>

<path d="M100 88L95 105L105 105M85 118Q100 130 115 118"
fill="none"
stroke="#17465e"
stroke-width="3"/>

</svg>

<h1>SOFIA AI</h1>

<p>
Ascolta · Parla · Comprendi · Migliora
</p>

</header>

<section>

<label>

Livello

<select id="level">

<option>A1</option>
<option>A2</option>
<option>B1</option>
<option>B2</option>
<option>C1</option>
<option>C2</option>

</select>

</label>

<h2 id="question"></h2>

<button id="listenQ">
🔊 Ascolta la domanda
</button>

<button id="next">
Prossima domanda
</button>

</section>

<section>

<h2>Adesso parla tu!</h2>

<p>
Controlla la trascrizione prima di correggere.
Il servizio vocale del browser può elaborare
l'audio esternamente.
</p>

<button id="mic">
🎙️ Inizia a parlare
</button>

<button id="stop">
Termina ascolto
</button>

<p id="status" role="status"></p>

<textarea id="answer"
lang="it"
placeholder="Parla oppure scrivi qui...">
</textarea>

<button id="check">
Correggi la frase
</button>

<div id="result" aria-live="polite"></div>

<button id="hear" hidden>
🔊 Ascolta la frase suggerita
</button>

<button id="explain" hidden>
🔊 Ascolta la spiegazione
</button>

</section>

<section id="repeatSection" hidden>

<h2>Ripeti dopo Sofia</h2>

<textarea id="repeat"
placeholder="Ripeti oppure scrivi">
</textarea>

<button id="repeatMic">
🎙️ Ripeti
</button>

<button id="verify">
Verifica
</button>

<p id="feedback" role="status"></p>

</section>

<section>

<button id="finish">
Ho concluso la lezione
</button>

<h2 id="final" hidden>

🏆 Hai vinto un altro giorno!
Ce l'hai fatta! A domani!

</h2>

</section>

<p>
Versione didattica basata su regole
predefinite, non IA generativa.
Il confronto delle trascrizioni
non valuta la fonetica.
</p>

</main>

<script>

const $ = id => document.getElementById(id);

let rec = null;
let corrected = "";
let explanations = [];
let q = 0;

/* DOMANDE PER LIVELLO */

const questions = {

A1: [
"Come ti chiami?",
"Dove abiti?",
"Che cosa ti piace mangiare?"
],

A2: [
"Che cosa hai fatto ieri?",
"Descrivi la tua famiglia.",
"Che cosa farai domani?"
],

B1: [
"Perché studi italiano?",
"Raccontami un viaggio.",
"Quali sono i tuoi progetti?"
],

B2: [
"Quali sono i vantaggi della tecnologia?",
"Che cosa faresti se avessi più tempo?"
],

C1: [
"Argomenta l'importanza dell'inclusione.",
"Analizza il ruolo della cultura."
],

C2: [
"Discuti il rapporto tra libertà e responsabilità.",
"Analizza le implicazioni etiche dell'intelligenza artificiale."
]

};

/* REGOLE GRAMMATICALI */

const rules = [

[
/\bsono fame\b/gi,
"ho fame",
"Si usa avere per esprimere la fame.",
"Usamos avere para expressar fome."
],

[
/\bsono sete\b/gi,
"ho sete",
"Si dice avere sete.",
"Usamos avere para expressar sede."
],

[
/\bsono (\d+) anni\b/gi,
"ho $1 anni",
"Per indicare la propria età si usa avere.",
"Para indicar a idade usamos avere."
],

[
/\b(vado|abito|vivo|sono andat[oa]) in (Roma|Milano|Bergamo|Firenze|Napoli|Torino|Venezia)\b/gi,
"$1 a $2",
"Con le città si usa normalmente a.",
"Com cidades normalmente usamos a."
],

[
/\b(vado|abito|vivo) a (Italia|Francia|Spagna|Germania|Brasile)\b/gi,
"$1 in $2",
"Con questi paesi si usa in.",
"Com esses países usamos in."
],

[
/\bmi piace (i libri|le mele)\b/gi,
"mi piacciono $1",
"Piacere concorda con il soggetto plurale.",
"Piacere concorda com o sujeito plural."
],

[
/\bho andat([oa])\b/gi,
"sono andat$1",
"Andare richiede essere.",
"Andare exige o auxiliar essere."
],

[
/\btu sono\b/gi,
"tu sei",
"Con tu si usa sei.",
"Com tu usamos sei."
],

[
/\bnoi sono\b/gi,
"noi siamo",
"Con noi si usa siamo.",
"Com noi usamos siamo."
],

[
/\bil studente\b/gi,
"lo studente",
"Prima di s più consonante si usa lo.",
"Antes de s seguida de consoante usamos lo."
],

[
/\bil zaino\b/gi,
"lo zaino",
"Prima di z si usa lo.",
"Antes de z usamos lo."
],

[
/\bi studenti\b/gi,
"gli studenti",
"Il plurale di lo studente è gli studenti.",
"O plural de lo studente é gli studenti."
],

[
/\bdevo di studiare\b/gi,
"devo studiare",
"Dovere non richiede di prima dell'infinito.",
"Dovere não exige di antes do infinitivo."
],

[
/\bho deciso a studiare\b/gi,
"ho deciso di studiare",
"Decidere richiede di prima dell'infinito.",
"Decidere exige di antes do infinitivo."
],

[
/\bpenso che è/gi,
"penso che sia",
"Nel registro standard si preferisce il congiuntivo.",
"No registro padrão prefere-se o congiuntivo."
],

[
/\bpiù migliore\b/gi,
"migliore",
"Migliore è già un comparativo.",
"Migliore já é comparativo."
]

];

/* VOCE DELLA PROFESSORESSA */

function speak(t,lang="it-IT") {

  if(!window.speechSynthesis) {

    $("status").textContent =
    "Voce non disponibile";

    return;

  }

  speechSynthesis.cancel();

  let u = new SpeechSynthesisUtterance(t);

  u.lang = lang;
  u.rate = 0.8;

  speechSynthesis.speak(u);

}

/* DOMANDE */

function question() {

  let a = questions[$("level").value];

  $("question").textContent =
  a[q % a.length];

  q++;

  $("answer").value = "";

  $("result").replaceChildren();

  $("hear").hidden = true;

  $("explain").hidden = true;

  $("repeatSection").hidden = true;

  corrected = "";

}

/* MICROFONO */

function listen(target) {

  let R =
  window.SpeechRecognition ||
  window.webkitSpeechRecognition;

  if(!R) {

    $("status").textContent =
    "Microfono non supportato. Scrivi la risposta.";

    return;

  }

  if(rec) return;

  if(window.speechSynthesis) {

    speechSynthesis.cancel();

  }

  let r = new R();

  rec = r;

  r.lang = "it-IT";

  r.onstart = () => {

    $("status").textContent =
    "🎙️ Ti ascolto...";

  };

  r.onresult = e => {

    $(target).value =
    e.results[0][0].transcript;

    $("status").textContent =
    "Controlla la trascrizione.";

  };

  r.onerror = e => {

    $("status").textContent =
    "Riconoscimento non disponibile: "
    + e.error;

  };

  r.onend = () => {

    rec = null;

  };

  try {

    r.start();

  } catch(e) {

    rec = null;

    $("status").textContent =
    "Impossibile avviare il microfono.";

  }

}

/* RISULTATI */

function add(t,c="") {

  let p = document.createElement("p");

  p.textContent = t;

  p.className = c;

  $("result").append(p);

}

/* CORREZIONE GRAMMATICALE */

$("check").onclick = () => {

  let t = $("answer").value.trim();

  if(!t) {

    $("status").textContent =
    "Prima parla oppure scrivi una frase.";

    return;

  }

  corrected = t;

  explanations = [];

  $("result").replaceChildren();

  add("Frase originale: " + t);

  for(let [p,r,it,pt] of rules) {

    let m = corrected.match(p);

    if(m) {

      corrected = corrected.replace(p,r);

      explanations.push(it);

      add(
        "Da controllare: " + m.join(", "),
        "bad"
      );

      add("🇮🇹 " + it);

      add("🇧🇷 " + pt);

    }

  }

  corrected =
  corrected.charAt(0).toUpperCase() +
  corrected.slice(1);

  add(
    "Frase suggerita: " + corrected,
    "good"
  );

  if(!explanations.length) {

    add(
      "Nessun errore programmato rilevato. " +
      "Non è una verifica completa."
    );

  }

  $("hear").hidden = false;

  $("explain").hidden =
  !explanations.length;

  $("repeatSection").hidden = false;

  $("repeat").value = "";

  $("feedback").textContent = "";

  speak(corrected);

};

/* PULSANTI */

$("next").onclick = question;

$("level").onchange = () => {

  q = 0;

  question();

};

$("listenQ").onclick = () => {

  speak($("question").textContent);

};

$("mic").onclick = () => {

  listen("answer");

};

$("repeatMic").onclick = () => {

  listen("repeat");

};

$("stop").onclick = () => {

  if(rec) rec.stop();

};

$("hear").onclick = () => {

  speak(corrected);

};

$("explain").onclick = () => {

  speak(explanations.join(" "));

};

/* RIPETIZIONE */

const norm = t => t.toLowerCase()

.replace(/[.,!?;:]/g,"")

.replace(/\s+/g," ")

.trim();

$("verify").onclick = () => {

  if(!$("repeat").value.trim()) {

    $("feedback").textContent =
    "Prima ripeti oppure scrivi la frase.";

    return;

  }

  if(

    norm($("repeat").value) ===
    norm(corrected)

  ) {

    $("feedback").textContent =
    "Complimenti! Le trascrizioni coincidono.";

    speak(
      "Complimenti! Continua così!"
    );

  } else {

    $("feedback").textContent =
    "Ascolta e riprova. Controlla la trascrizione.";

    speak(
      "Non preoccuparti. Ascolta e riprova. "
      + corrected
    );

  }

};

/* MESSAGGIO FINALE */

$("finish").onclick = () => {

  $("final").hidden = false;

  speak(

    "Complimenti! " +

    "Oggi hai investito nel tuo futuro. " +

    "Ogni piccolo progresso ha valore. " +

    "Continua a credere nelle tue capacità. " +

    "Hai vinto un altro giorno! " +

    "Ce l'hai fatta! A domani!"

  );

};

/* AVVIO */

question();

</script>

</body>
</html>
