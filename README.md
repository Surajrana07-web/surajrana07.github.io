<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sustainable IT Department - Coding a Greener Future</title>

<style>
:root{
  --green:#2E7D32;
  --light:#E8F5E9;
  --dark:#1B5E20;
  --accent:#81C784;
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Segoe UI',sans-serif;
}

body{
  background:linear-gradient(135deg,#1B5E20,#43A047);
  color:white;
  min-height:100vh;
  overflow-x:hidden;
}

.container{
  max-width:1000px;
  margin:auto;
  padding:20px;
}

.hero{
  text-align:center;
  padding:30px 10px;
}

.hero h1{
  font-size:3rem;
}

.hero p{
  margin-top:10px;
  font-size:1.2rem;
}

.earth{
  font-size:70px;
  animation:spin 20s linear infinite;
  display:inline-block;
}

@keyframes spin{
  from{transform:rotate(0deg);}
  to{transform:rotate(360deg);}
}

.card{
  background:rgba(255,255,255,0.15);
  backdrop-filter:blur(10px);
  border-radius:20px;
  padding:25px;
  margin:20px 0;
}

h2{
  margin-bottom:15px;
}

input,select{
  width:100%;
  padding:12px;
  border:none;
  border-radius:10px;
  margin:8px 0;
}

button{
  background:#A5D6A7;
  color:#000;
  border:none;
  padding:12px 20px;
  border-radius:10px;
  cursor:pointer;
  font-weight:bold;
  margin-top:10px;
}

button:hover{
  transform:scale(1.05);
}

.result{
  margin-top:15px;
  font-size:18px;
}

.progress{
  height:20px;
  background:white;
  border-radius:20px;
  overflow:hidden;
  margin-top:15px;
}

.bar{
  height:100%;
  width:0;
  background:limegreen;
  transition:1s;
}

.wheel{
  text-align:center;
}

.wheel-result{
  font-size:24px;
  margin-top:15px;
  color:#FFF59D;
}

.idea{
  background:white;
  color:black;
  padding:15px;
  border-radius:10px;
  margin-top:15px;
}

.tree{
  display:flex;
  flex-wrap:wrap;
  gap:10px;
  margin-top:15px;
}

.leaf{
  background:#A5D6A7;
  color:black;
  padding:10px 15px;
  border-radius:20px;
}

.footer{
  text-align:center;
  padding:30px;
}
</style>

</head>

<body>

<div class="container">

<div class="hero">
<div class="earth">🌍</div>
<h1>Sustainable IT Department</h1>
<p>Coding a Greener Future with Technology & AI</p>
</div>

<div class="card">
<h2>👤 Discover Your Green Future</h2>

<input type="text" id="name" placeholder="Your Name">
<input type="date" id="dob">

<button onclick="generateProfile()">
Reveal My Eco Identity
</button>

<div id="profile" class="result"></div>
</div>

<div class="card">
<h2>♻️ Sustainability Check</h2>

<select id="q1">
<option>Do you switch off your PC daily?</option>
<option>Yes</option>
<option>No</option>
</select>

<select id="q2">
<option>Do you use reusable bottles?</option>
<option>Yes</option>
<option>No</option>
</select>

<select id="q3">
<option>Do you use AI tools at work?</option>
<option>Yes</option>
<option>No</option>
</select>

<button onclick="ecoScore()">
Calculate Eco Score
</button>

<div class="progress">
<div class="bar" id="bar"></div>
</div>

<div id="score" class="result"></div>
</div>

<div class="card wheel">
<h2>🎡 Spin Your Green Mission</h2>

<button onclick="spinWheel()">
SPIN NOW
</button>

<div id="mission" class="wheel-result"></div>
</div>

<div class="card">
<h2>🤖 AI Green Idea Generator</h2>

<button onclick="greenIdea()">
Generate Idea
</button>

<div id="idea" class="idea">
Click the button for a sustainable idea.
</div>
</div>

<div class="card">
<h2>🌳 Green Pledge Tree</h2>

<input type="text"
id="pledgeInput"
placeholder="I pledge to...">

<button onclick="addPledge()">
Add My Leaf
</button>

<div class="tree" id="tree"></div>
</div>

<div class="footer">
🌱 Together We Build A Sustainable Future 🌱
</div>

</div>

<script>

function zodiac(month,day){
if((month==3&&day>=21)||(month==4&&day<=19)) return "♈ Aries";
if((month==4&&day>=20)||(month==5&&day<=20)) return "♉ Taurus";
if((month==5&&day>=21)||(month==6&&day<=20)) return "♊ Gemini";
if((month==6&&day>=21)||(month==7&&day<=22)) return "♋ Cancer";
if((month==7&&day>=23)||(month==8&&day<=22)) return "♌ Leo";
if((month==8&&day>=23)||(month==9&&day<=22)) return "♍ Virgo";
if((month==9&&day>=23)||(month==10&&day<=22)) return "♎ Libra";
if((month==10&&day>=23)||(month==11&&day<=21)) return "♏ Scorpio";
if((month==11&&day>=22)||(month==12&&day<=21)) return "♐ Sagittarius";
if((month==12&&day>=22)||(month==1&&day<=19)) return "♑ Capricorn";
if((month==1&&day>=20)||(month==2&&day<=18)) return "♒ Aquarius";
return "♓ Pisces";
}

function generateProfile(){

let name=document.getElementById("name").value;
let dob=new Date(document.getElementById("dob").value);

if(!name || isNaN(dob)) return;

let ecoTypes=[
"🌳 Earth Guardian",
"🌿 Green Innovator",
"♻ Sustainability Champion",
"🤖 AI Eco Explorer"
];

let eco=ecoTypes[Math.floor(Math.random()*ecoTypes.length)];

document.getElementById("profile").innerHTML=
"<b>"+name+"</b><br>"+
zodiac(dob.getMonth()+1,dob.getDate())+
"<br>"+eco;
}

function ecoScore(){

let score=0;

if(q1.value==="Yes") score+=35;
if(q2.value==="Yes") score+=35;
if(q3.value==="Yes") score+=30;

document.getElementById("bar").style.width=score+"%";

let badge="🌱 Eco Learner";

if(score>=70) badge="🌿 Sustainability Champion";
if(score>=90) badge="🏆 Earth Guardian";

document.getElementById("score").innerHTML=
score+"%<br>"+badge;
}

const missions=[
"🌳 Plant a Tree",
"⚡ Save Electricity",
"♻ Recycle E-Waste",
"📄 Go Paperless Today",
"🤖 Use AI to Reduce Waste",
"🚲 Choose Eco Transport"
];

function spinWheel(){
document.getElementById("mission").innerHTML=
missions[Math.floor(Math.random()*missions.length)];
}

const ideas=[
"Use AI meeting summaries instead of printed notes.",
"Implement digital approval workflows.",
"Enable automatic PC power-saving mode.",
"Recycle unused IT equipment responsibly.",
"Use AI analytics to monitor energy usage.",
"Reduce paper forms using smart digital apps."
];

function greenIdea(){
document.getElementById("idea").innerHTML=
ideas[Math.floor(Math.random()*ideas.length)];
}

function addPledge(){

let text=document.getElementById("pledgeInput").value;

if(text==="") return;

let leaf=document.createElement("div");
leaf.className="leaf";
leaf.innerHTML="🍃 "+text;

document.getElementById("tree").appendChild(leaf);

document.getElementById("pledgeInput").value="";
}

</script>

</body>
</html>
