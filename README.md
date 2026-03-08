[quý lắm á.html](https://github.com/user-attachments/files/25821360/quy.l.m.a.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>For You ❤️</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ffb6c1,#ffd6e7);
overflow:hidden;
}

/* menu */

.menu{
display:grid;
grid-template-columns:1fr 1fr;
gap:20px;
width:320px;
z-index:2;
}

.menu-item{
background:white;
border:none;
border-radius:20px;
padding:25px;
cursor:pointer;
display:flex;
flex-direction:column;
align-items:center;
font-size:18px;
box-shadow:0 8px 20px rgba(0,0,0,0.15);
transition:0.3s;
}

.menu-item:hover{
transform:translateY(-6px);
}

.icon{
font-size:35px;
margin-bottom:10px;
}

/* popup */

.popup{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.6);
display:none;
justify-content:center;
align-items:center;
z-index:3;
}

.popup-content{
background:white;
padding:30px;
border-radius:20px;
text-align:center;
max-width:350px;
animation:pop .4s;
}

@keyframes pop{
from{transform:scale(0)}
to{transform:scale(1)}
}

.close{
margin-top:15px;
padding:8px 16px;
border:none;
background:#ff5c93;
color:white;
border-radius:10px;
cursor:pointer;
}

/* envelope */

.envelope{
position:relative;
width:200px;
height:120px;
background:#ff8fb1;
margin:auto;
cursor:pointer;
}

.envelope:before{
content:"";
position:absolute;
top:0;
left:0;
border-left:100px solid transparent;
border-right:100px solid transparent;
border-bottom:60px solid #ff6f9c;
transition:0.5s;
}

.letter{
position:absolute;
top:20px;
left:10px;
right:10px;
height:80px;
background:white;
display:flex;
justify-content:center;
align-items:center;
font-size:14px;
padding:10px;
opacity:0;
transition:0.5s;
}

.envelope.open:before{
transform:rotateX(180deg);
}

.envelope.open .letter{
opacity:1;
top:-60px;
}

/* glowing hearts */

.heart{
position:fixed;
bottom:-10px;
font-size:20px;
color:#ff4d88;

animation:float 6s linear infinite, glow 1.5s ease-in-out infinite alternate;

text-shadow:
0 0 5px #ff4d88,
0 0 10px #ff4d88,
0 0 20px #ff1a75,
0 0 40px #ff1a75;
}

@keyframes float{
0%{
transform:translateY(0) scale(1);
opacity:1;
}
100%{
transform:translateY(-100vh) scale(1.5);
opacity:0;
}
}

@keyframes glow{
from{
text-shadow:
0 0 5px #ff4d88,
0 0 10px #ff4d88,
0 0 20px #ff1a75;
}

to{
text-shadow:
0 0 10px #ff4d88,
0 0 20px #ff1a75,
0 0 40px #ff1a75,
0 0 60px #ff66a3;
}
}

</style>
</head>

<body>

<div class="menu">

<button class="menu-item" onclick="openLetter()">
<div class="icon">💌</div>
Letter
</button>

<button class="menu-item" onclick="openGift()">
<div class="icon">🎁</div>
Gift
</button>

</div>


<div class="popup" id="popup">
<div class="popup-content" id="content"></div>
</div>


<script>

let popup=document.getElementById("popup")
let content=document.getElementById("content")

function closePopup(){
popup.style.display="none"
}

/* letter */

function openLetter(){

popup.style.display="flex"

content.innerHTML=`

<h2>💌 A Letter</h2>

<div class="envelope" onclick="this.classList.toggle('open')">

<div class="letter">
chúc UT ngày 8/3 vui vẻ,chúc b ngày càng xinh đẹp và hạnh phúc, luôn yêu đời và cười thật nhiều nhé ❤️
</div>

</div>

<br>

<button class="close" onclick="closePopup()">Close</button>

`
}

/* gift */

function openGift(){

popup.style.display="flex"

content.innerHTML=`

<h2>🎁 Surprise</h2>

<p style="font-size:20px">💗 I LOVE YOU 💗</p>

<button class="close" onclick="closePopup()">Close</button>

`
}

/* hearts */

function createHeart(){

for(let i=0;i<4;i++){

let heart=document.createElement("div")

heart.className="heart"
heart.innerHTML="❤"

heart.style.left=Math.random()*100+"vw"
heart.style.fontSize=Math.random()*25+15+"px"

document.body.appendChild(heart)

setTimeout(()=>{
heart.remove()
},6000)

}

}

setInterval(createHeart,150)

</script>

</body>
</html>
