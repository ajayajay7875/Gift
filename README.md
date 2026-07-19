# Gift
Gift box
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎁 A Special Gift</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,Helvetica,sans-serif;
}

body{
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    text-align:center;
}

h1{
    color:white;
    margin-bottom:20px;
    font-size:40px;
}

#giftBtn{
    padding:18px 45px;
    font-size:24px;
    border:none;
    border-radius:50px;
    background:#ff3366;
    color:white;
    cursor:pointer;
    transition:.3s;
    box-shadow:0 10px 25px rgba(0,0,0,.2);
}

#giftBtn:hover{
    transform:scale(1.08);
}

#proposal{
    display:none;
    animation:fadeIn 1s;
}

.gift{
    font-size:100px;
    animation:shake .8s infinite;
}

.message{
    background:white;
    padding:30px;
    border-radius:20px;
    max-width:650px;
    box-shadow:0 15px 35px rgba(0,0,0,.2);
}

.message h2{
    color:#ff0066;
    font-size:40px;
}

.message p{
    margin-top:15px;
    font-size:22px;
    color:#444;
    line-height:1.6;
}

.love{
    font-size:60px;
    animation:beat .8s infinite;
    margin:20px 0;
}

@keyframes beat{
    50%{transform:scale(1.2);}
}

@keyframes shake{
    25%{transform:rotate(-5deg);}
    50%{transform:rotate(5deg);}
    75%{transform:rotate(-5deg);}
}

@keyframes fadeIn{
    from{opacity:0;transform:scale(.7);}
    to{opacity:1;transform:scale(1);}
}

.heart{
    position:absolute;
    color:red;
    font-size:25px;
    animation:float 6s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-120vh);
        opacity:0;
    }
}
</style>

</head>
<body>

<div class="container">

<div id="start">
<h1>🎁 I Have a Special Gift for You 🎁</h1>
<button id="giftBtn">Open Gift</button>
</div>

<div id="proposal">
<div class="gift">🎁</div>

<div class="message">
<h2>💖 Surprise! 💖</h2>

<div class="love">❤️</div>

<p>
From the very first moment, you made my world brighter. 🌸
</p>

<p>
Every smile of yours feels like sunshine, every moment with you feels special.
</p>

<p style="font-size:28px;color:#ff0066;font-weight:bold;margin-top:25px;">
Will You Be Mine Forever? 💍❤️
</p>

<p style="margin-top:20px;font-size:30px;">
🥰 I Love You bakkoda 🥰
will you marry me 🫂
</p>

</div>

</div>

</div>

<script>

document.getElementById("giftBtn").onclick=function(){

document.getElementById("start").style.display="none";
document.getElementById("proposal").style.display="block";

setInterval(createHeart,250);

}

function createHeart(){

const heart=document.createElement("div");

heart.className="heart";
heart.innerHTML=["❤️","💕","💖","💗","💘"][Math.floor(Math.random()*5)];

heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(20+Math.random()*35)+"px";
heart.style.animationDuration=(3+Math.random()*4)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},7000);

}

</script>

</body>
</html>
