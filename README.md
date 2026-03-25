
<!DOCTYPE html>
<html>
<head>
<title>IPL Auction 26 🔥</title>
<style>
body{font-family:Arial;background:#020617;color:#fff;text-align:center;}
.box{background:#0f172a;padding:15px;margin:10px auto;border-radius:15px;max-width:600px;}
h1{color:#22c55e;}input,button{padding:10px 15px;margin:5px;border-radius:10px;cursor:pointer;}
button{background:#22c55e;color:#000;border:none;font-weight:bold;transition:.2s;}
button:hover{background:#16a34a;color:#fff;}
ul{list-style:none;padding:0;}#player{font-size:1.5em;margin:10px 0;}#timer{color:#facc15;font-weight:bold;}
</style>
</head>
<body>
<h1>🏏 IPL Auction 26 😈</h1>
<div class="box">
<input id="name" placeholder="Your Name">
<input id="room" placeholder="Room ID">
<button onclick="host()">Host 👑</button>
<button onclick="join()">Join</button>
</div>
<div class="box">
<h2 id="player">Waiting...</h2>
<h3 id="price">Price: --</h3>
<h3 id="highest">Highest: --</h3>
<h3 id="timer">Timer: --</h3>
</div>
<div class="box">
<h3>💰 Budget: <span id="budget">100</span> Cr</h3>
<ul id="squad"></ul>
</div>
<div class="box">
<button onclick="bid(0.25)">25 L</button>
<button onclick="bid(0.5)">50 L</button>
<button onclick="bid(1)">1 Cr</button>
<button onclick="bid(5)">5 Cr</button>
<button onclick="skipBid()">Skip ⏭️</button>
</div>

<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database-compat.js"></script>

<script>
const firebaseConfig={apiKey:"AIzaSyAyzAA3pTa4FJ5ExzBsNltNsdlno3Doj2Q",authDomain:"ipl-auction-6933f.firebaseapp.com",databaseURL:"https://ipl-auction-6933f-default-rtdb.asia-southeast1.firebasedatabase.app/",projectId:"ipl-auction-6933f",storageBucket:"ipl-auction-6933f.appspot.com",messagingSenderId:"152093716204",appId:"1:152093716204:web:123a66f18540aaff977fc9"};
firebase.initializeApp(firebaseConfig);
const db=firebase.database();
let room="",user="",isHost=false;

const players=["Virat 🔥","Dhoni 🧠","Rohit 😎","Pant 😜","KL 🎩","Bumrah 🎯","Sachin 🐐","Ganguly 👑","Kapil 💪","Yuvraj 💥","Gambhir 🏏","Raina 🔥","Dhawan 😎","Hardik 🕺","Jadeja ⚔️","AB 🚀","Gayle 💪","Watson ⚡","Warner 🏏","Russell 💥"];
for(let i=1;i<=130;i++)players.push("Mystery "+i+" 🤡");

function host(){user=document.getElementById("name").value;room=document.getElementById("room").value;if(!user||!room){alert("Enter name & room!");return;}isHost=true;alert("You are HOST 👑");join();}
function join(){user=document.getElementById("name").value;room=document.getElementById("room").value;if(!user||!room){alert("Enter name & room!");return;}firebase.database().ref("rooms/"+room+"/users/"+user).set({budget:100,squad:[]});listen();}
function listen(){const roomRef=firebase.database().ref("rooms/"+room);roomRef.on("value",snap=>{let d=snap.val();if(!d)return;document.getElementById("player").innerText=d.player||"Waiting...";document.getElementById("price").innerText="Price: "+(d.price||"--")+" Cr";document.getElementById("highest").innerText="Highest: "+(d.highest||"--");document.getElementById("timer").innerText="Timer: "+(d.timer||"--")+"s";updateUser();});if(isHost)start();}
function start(){const r=firebase.database().ref("rooms/"+room);r.get().then(snap=>{if(snap.exists()&&snap.val().player)return;r.set({player:players[0],price:0.25,highest:"None",index:0,timer:20});setInterval(async()=>{let s=await r.get();let d=s.val();if(!d)return;if(d.timer<=0){if(d.highest!="None"){let uref=firebase.database().ref("rooms/"+room+"/users/"+d.highest);let u=await uref.get();let ud=u.val();if(ud.squad.length<22)uref.update({budget:ud.budget-d.price,squad:[...(ud.squad||[]),d.player]});}let next=d.index+1;if(next>=players.length){alert("Auction Finished!");return;}r.update({player:players[next],price:0.25,highest:"None",index:next,timer:20});}else{r.update({timer:d.timer-1});}},1000);});}
function bid(a){if(!room||!user){alert("Join a room first!");return;}const r=firebase.database().ref("rooms/"+room);const uref=firebase.database().ref("rooms/"+room+"/users/"+user);r.get().then(snap=>{let d=snap.val();if(!d)return;uref.get().then(usnap=>{let u=usnap.val();if(u.budget<d.price+a){alert("Not enough funds 💀");return;}if(u.squad.length>=22){alert("Squad full! ⚠️");return;}r.update({price:d.price+a,highest:user,timer:20});});});}
function skipBid(){alert(user+" skipped this player ⏭️");}
function updateUser(){if(!room||!user)return;const uref=firebase.database().ref("rooms/"+room+"/users/"+user);uref.get().then(snap=>{let u=snap.val();if(!u)return;document.getElementById("budget").innerText=u.budget.toFixed(2);let ul=document.getElementById("squad");ul.innerHTML="";(u.squad||[]).forEach(p=>{let li=document.createElement("li");li.innerText=p;ul.appendChild(li);});});}
</script>
</body>
</html>
