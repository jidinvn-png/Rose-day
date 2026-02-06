<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Rose Day 🌹</title>
<style>
* { margin:0; padding:0; box-sizing:border-box; }
body {
  height:100vh;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg,#b31217,#e52d27);
  color:white;
  overflow:hidden;
  display:flex;
  justify-content:center;
  align-items:center;
}

#lock, #card { text-align:center; }

input {
  padding:10px;
  border:none;
  border-radius:20px;
  outline:none;
  margin-top:15px;
  text-align:center;
}

button {
  padding:10px 25px;
  border:none;
  border-radius:25px;
  background:#fff;
  color:#b31217;
  margin-top:10px;
  font-weight:bold;
  cursor:pointer;
}

.rose {
  font-size:90px;
  animation: float 3s infinite ease-in-out;
}

@keyframes float {
  0%{transform:translateY(0)}
  50%{transform:translateY(-20px)}
  100%{transform:translateY(0)}
}

.petal {
  position:absolute;
  font-size:18px;
  animation: fall linear infinite;
}

@keyframes fall {
  from { top:-10%; opacity:1; }
  to { top:110%; opacity:0; }
}

#typing {
  font-size:18px;
  margin-top:15px;
  padding:0 20px;
}

audio { display:none; }
</style>
</head>

<body>

<div id="lock">
  <h2>🔐 Enter Password</h2>
  <input type="password" id="pass" placeholder="Hint: rose">
  <br>
  <button onclick="unlock()">Open 🌹</button>
</div>

<div id="card" style="display:none;">
  <div class="rose">🌹</div>
  <h1>Happy Rose Day</h1>
  <h3 id="name"></h3>
  <p id="typing"></p>
</div>

<audio id="music" autoplay loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">
</audio>

<script>
const correctPass = "rose";
const personName = "❤️ My Special One ❤️";
const message = "This rose is not just a flower… it carries all the feelings I have for you. You make my world softer, brighter, and happier 🌹";

function unlock() {
  if(document.getElementById("pass").value === correctPass){
    document.getElementById("lock").style.display="none";
    document.getElementById("card").style.display="block";
    document.getElementById("music").play();
    document.getElementById("name").innerText = personName;
    typeText();
    petals();
  } else {
    alert("Wrong password 😌");
  }
}

let i=0;
function typeText(){
  if(i < message.length){
    document.getElementById("typing").innerHTML += message.charAt(i);
    i++;
    setTimeout(typeText, 50);
  }
}

function petals(){
  setInterval(()=>{
    const p = document.createElement("div");
    p.className="petal";
    p.innerText="🌸";
    p.style.left=Math.random()*100+"vw";
    p.style.animationDuration=3+Math.random()*5+"s";
    document.body.appendChild(p);
    setTimeout(()=>p.remove(),8000);
  },300);
}
</script>

</body>
</html>
