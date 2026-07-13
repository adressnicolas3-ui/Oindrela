<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Oindrela, Will You Be Mine?</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ff6fa5,#ff9ac8,#ffd1e8);
}

.container{
text-align:center;
z-index:2;
padding:20px;
}

h1{
font-size:3rem;
color:#fff;
margin-bottom:35px;
text-shadow:2px 2px 10px rgba(0,0,0,.25);
}

button{
padding:15px 35px;
font-size:22px;
border:none;
border-radius:50px;
cursor:pointer;
transition:.3s;
}

#yes{
background:#28a745;
color:white;
margin-right:20px;
}

#yes:hover{
transform:scale(1.08);
}

#no{
background:#e63946;
color:white;
position:absolute;
}

#message{
display:none;
font-size:2.2rem;
color:white;
margin-top:35px;
font-weight:bold;
animation:pop .5s ease;
}

@keyframes pop{
from{
opacity:0;
transform:scale(.5);
}
to{
opacity:1;
transform:scale(1);
}
}

.heart{
position:absolute;
font-size:20px;
animation:float 8s linear infinite;
opacity:.8;
pointer-events:none;
}

@keyframes float{
0%{
transform:translateY(100vh) scale(.5);
opacity:0;
}
20%{
opacity:1;
}
100%{
transform:translateY(-120vh) scale(1.5);
opacity:0;
}
}
</style>
</head>

<body>

<div class="container">

<h1>❤️ Oindrela, Will You Be Mine? ❤️</h1>

<button id="yes">Yes 💖</button>

<button id="no">No 💔</button>

<div id="message">
💖 Yay, Oindrela! You made me the happiest person! 💖
</div>

</div>

<script>

const yes=document.getElementById("yes");
const no=document.getElementById("no");
const message=document.getElementById("message");yes.addEventListener("click",()=>{

document.querySelector("h1").style.display="none";
yes.style.display="none";
no.style.display="none";

message.style.display="block";

for(let i=0;i<80;i++){
createHeart();
}

});

function moveNo(){

const x=Math.random()*(window.innerWidth-120);
const y=Math.random()*(window.innerHeight-80);

no.style.left=x+"px";
no.style.top=y+"px";

}

no.addEventListener("mouseover",moveNo);
no.addEventListener("click",moveNo);

function createHeart(){

const heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(20+Math.random()*30)+"px";

heart.style.animationDuration=(4+Math.random()*5)+"s";

document.body.appendChild(heart);

setTimeout(()=>{

heart.remove();

},9000);

}

setInterval(createHeart,250);function createConfetti() {
  for (let i = 0; i < 100; i++) {
    const c = document.createElement("div");
    c.innerHTML = ["💖","💕","❤️","🌸","✨"][Math.floor(Math.random()*5)];
    c.style.position = "fixed";
    c.style.left = Math.random() * 100 + "vw";
    c.style.top = "-30px";
    c.style.fontSize = (18 + Math.random() * 18) + "px";
    c.style.pointerEvents = "none";
    c.style.transition = "transform 3s linear, opacity 3s";
    document.body.appendChild(c);

    requestAnimationFrame(() => {
      c.style.transform =
        `translateY(${window.innerHeight + 60}px) rotate(${Math.random()*720}deg)`;
      c.style.opacity = "0";
    });

    setTimeout(() => c.remove(), 3000);
  }
}

yes.addEventListener("click", createConfetti);

</script>

</body>
</html>
