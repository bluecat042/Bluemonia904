<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>BLUEMONIA904</title>
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial}body{margin:0;background:#07111f;color:#fff;text-align:center}
.box{max-width:950px;margin:12px auto;background:#10233d;padding:16px;border-radius:20px}
input,select{width:90%;max-width:420px;padding:13px;margin:7px;border-radius:10px;border:0;font-size:16px}
button{padding:11px 14px;margin:4px;border:0;border-radius:12px;background:#facc15;font-weight:bold}
.blue{background:#22d3ee}.red{background:#ef4444;color:#fff}.green{background:#22c55e}.purple{background:#c084fc}
#guideBox,#gameBox{display:none}
#rotate{display:none;background:#facc15;color:#000;padding:12px;border-radius:12px;font-weight:bold;margin:10px}
@media(orientation:portrait){#rotate{display:block}}
#scene{height:46vh;min-height:240px;margin:10px;border-radius:18px;background:linear-gradient(#38bdf8 0 55%,#555 55% 78%,#222 78%);position:relative;overflow:hidden;font-size:58px}
#road{position:absolute;bottom:42px;width:100%;font-size:22px;letter-spacing:20px}
#player{position:absolute;bottom:58px;left:45%;transition:.3s}
#thing{position:absolute;bottom:58px;right:6%}
#msg{background:#0008;padding:11px;border-radius:12px;min-height:46px;margin:8px}
.bar{height:15px;background:#333;border-radius:20px;overflow:hidden;margin:5px 12px}
#hungerBar{height:100%;background:orange;width:100%}
#chatBox{height:90px;overflow:auto;background:#0006;border-radius:12px;padding:8px;text-align:left;font-size:14px}
#onlineBox{background:#052e16;padding:9px;border-radius:12px;margin:8px}
.bump{animation:b .25s infinite alternate}@keyframes b{from{transform:translateY(0)}to{transform:translateY(-9px)}}
.dance{animation:d .3s infinite alternate}@keyframes d{from{transform:rotate(-12deg)}to{transform:rotate(12deg) translateY(-12px)}}
</style></head><body>

<div class="box" id="authBox">
<h1>🎮 BLUEMONIA904</h1><p>Where life is good</p>
<input id="uname" placeholder="Username"><br>
<input id="upass" type="password" placeholder="Password"><br>
<button id="regBtn" onclick="register()">Register</button>
<button class="blue" onclick="login()">Login</button>
<p id="authMsg"></p></div>

<div class="box" id="guideBox">
<h2 id="welcomeText"></h2>
<p><b>Guidance: <span id="timerText">120</span> seconds</b></p>
<p>Turn phone side to play. Apply for job, work every day, put money in bank and withdraw it. Eat before hunger finishes. Enter bus, bike, house, club and hotel. Chat real people by text only. The game never ends.</p>
<button onclick="startGame()">I Understand, Start</button></div>

<div class="box" id="gameBox">
<div id="rotate">📱 Turn your phone side to play</div>
<h2>BLUEMONIA904</h2><p id="infoText"></p>
<div id="onlineBox">🟢 Connecting to real players...</div>
<p>🍗 Hunger</p><div class="bar"><div id="hungerBar"></div></div>
<div id="scene"><div id="thing">🏠 🚌 🏦</div><div id="player">🚶🏾‍♀️</div><div id="road">- - - - - - - -</div></div>
<div id="msg">Welcome to Lagos!</div>

<button onclick="movePlayer(-1)">⬅ Walk</button><button onclick="movePlayer(1)">Walk ➡</button>
<button class="blue" onclick="enterBus()">🚌 Bus</button>
<button class="blue" onclick="enterBike()">🏍️ Bike</button>
<button onclick="enterHouse()">🏠 House</button>
<button class="green" onclick="eatFood()">🥄 Eat Spoon</button>
<button class="blue" onclick="drinkWater()">💧 Water</button><br>

<h3>🏦 Bank and 💼 Job</h3>
<button class="green" onclick="enterBank()">🏦 Enter Bank</button>
<button onclick="depositMoney()">⬇ Put ₦1,000 in Bank</button>
<button onclick="withdrawMoney()">⬆ Withdraw ₦1,000</button><br>
<select id="jobSelect">
<option value="Teacher|8000">Teacher, ₦8,000/day</option>
<option value="Nurse|10000">Nurse, ₦10,000/day</option>
<option value="Banker|15000">Banker, ₦15,000/day</option>
<option value="Driver|7000">Driver, ₦7,000/day</option>
<option value="Footballer|20000">Footballer, ₦20,000/day</option>
<option value="Singer|18000">Singer, ₦18,000/day</option>
</select>
<button class="blue" onclick="applyJob()">📄 Send Job Application</button>
<button class="green" onclick="goToWork()">💼 Go to Work Today</button>

<h3>🎉 Life</h3>
<button class="purple" onclick="enterClub()">🪩 Enter Club</button>
<button class="purple" onclick="rentHotel()">🏨 Rent Hotel Room</button>
<button class="green" onclick="makeFriend()">🤝 Make Friend</button>
<button class="red" onclick="meetGang()">😎 Gang</button>
<button class="red" onclick="shootGang()">🔫 Shoot</button>
<button class="green" onclick="giveMoney()">💸 Give Gang Money</button>
<button onclick="playFootball()">⚽ Football</button><br>

<select id="stateSelect"><option>Lagos</option><option>Abuja FCT</option><option>Rivers</option><option>Kano</option><option>Enugu</option><option>Oyo</option><option>Kaduna</option><option>Delta</option><option>Anambra</option><option>Plateau</option><option>Borno</option><option>Cross River</option></select>
<button class="blue" onclick="travelState()">✈️ Fly There</button>

<h3>💬 Real Chat, text only</h3><div id="chatBox"></div>
<input id="chatText" placeholder="Write message"><button onclick="sendChat()">Send</button><br>
<button onclick="logoutUser()">Logout</button></div>

<script>
const $=id=>document.getElementById(id);
let user=localStorage.getItem('b904_user'),last=+localStorage.getItem('b904_last')||0;
if(user&&Date.now()-last>20*864e5){localStorage.removeItem('b904_user');user=null}
if(localStorage.getItem('b904_account'))$('regBtn').style.display='none';
let money=0,bank=+localStorage.getItem('b904_bank')||0,hunger=100,pos=45,spoons=0,gangHere=false,guideTime=120,guideTimer;
let client=null,online={};
function msg(t){$('msg').innerText=t}
function update(){let job=localStorage.getItem('b904_job')||'No job yet';
$('infoText').innerText='👤 '+user+' | 💵 Cash ₦'+money.toLocaleString()+' | 🏦 Bank ₦'+bank.toLocaleString()+' | 💼 '+job+' | 📍 '+localStorage.getItem('b904_place');
$('hungerBar').style.width=hunger+'%';$('player').style.left=pos+'%'}
function register(){let n=$('uname').value.trim(),p=$('upass').value;
if(!n||!p){$('authMsg').innerText='Write username and password first';return}
if(localStorage.getItem('b904_account')){$('authMsg').innerText='You already registered. Login only.';return}
localStorage.setItem('b904_account',JSON.stringify({n:n,p:p}));
let type=Math.random()<.5?'Napo Babe':'Lapo Babe';
money=type=='Napo Babe'?50000:5000;bank=0;
localStorage.setItem('b904_type',type);localStorage.setItem('b904_money',money);
localStorage.setItem('b904_bank',0);localStorage.setItem('b904_place','Lagos');loginUser(n)}
function login(){let a=JSON.parse(localStorage.getItem('b904_account')||'null');
if(!a){$('authMsg').innerText='No account yet. Register first.';return}
if($('uname').value.trim()!=a.n||$('upass').value!=a.p){$('authMsg').innerText='Wrong username or password';return}
loginUser(a.n)}
function loginUser(n){user=n;localStorage.setItem('b904_user',n);localStorage.setItem('b904_last',Date.now());
money=+localStorage.getItem('b904_money')||5000;bank=+localStorage.getItem('b904_bank')||0;showGuide()}
function showGuide(){$('authBox').style.display='none';
if(localStorage.getItem('b904_guided')){startGame();return}
$('guideBox').style.display='block';
$('welcomeText').innerText='Hi '+user+', welcome to BLUEMONIA904, where life is good!';
guideTimer=setInterval(()=>{guideTime--;$('timerText').innerText=guideTime;if(guideTime<=0)startGame()},1000)}
function startGame(){clearInterval(guideTimer);localStorage.setItem('b904_guided','yes');
$('guideBox').style.display='none';$('authBox').style.display='none';$('gameBox').style.display='block';
money=+localStorage.getItem('b904_money')||money;bank=+localStorage.getItem('b904_bank')||0;
if(!localStorage.getItem('b904_place'))localStorage.setItem('b904_place','Lagos');
update();connectServer();
setInterval(()=>{hunger-=2;if(hunger==30)msg('⚠️ You are starving! Eat now!');
if(hunger<=0){hunger=60;msg('😵 You fainted... You woke up. Eat!')}update()},4000)}
function connectServer(){client=mqtt.connect('wss://broker.hivemq.com:8884/mqtt');
client.on('connect',()=>{client.subscribe('bluemonia904dem/chat');client.subscribe('bluemonia904dem/online');
addChat('System: Connected! Real players can chat.');sendOnline();setInterval(sendOnline,5000);
setTimeout(()=>client.publish('bluemonia904dem/chat',JSON.stringify({u:'System',t:user+' entered BLUEMONIA904!'})),600)});
client.on('message',(topic,data)=>{let d;try{d=JSON.parse(data.toString())}catch(e){return}
if(topic.endsWith('/chat'))addChat(d.u+': '+d.t);
if(topic.endsWith('/online')){online[d.u]=Date.now();showOnline()}});
client.on('error',()=>{$('onlineBox').innerText='🔴 Server failed. Check data.'});
setInterval(showOnline,6000)}
function sendOnline(){if(client&&client.connected)client.publish('bluemonia904dem/online',JSON.stringify({u:user}))}
function showOnline(){let now=Date.now(),list=[];
for(let n in online)if(now-online[n]<15000)list.push(n);
if(!list.includes(user))list.push(user);
$('onlineBox').innerText='🟢 Real players online ('+list.length+'): '+list.join(', ')}
function saveGame(){localStorage.setItem('b904_money',money);localStorage.setItem('b904_bank',bank);
localStorage.setItem('b904_last',Date.now());update()}

function enterBank(){$('thing').innerText='🏦 💳 💰';msg('🏦 Welcome to BLUEMONIA Bank. Cash ₦'+money.toLocaleString()+', Bank ₦'+bank.toLocaleString())}
function depositMoney(){if(money<1000){msg('You do not have ₦1,000 cash.');return}
money-=1000;bank+=1000;msg('✅ You put ₦1,000 in your bank.');saveGame()}
function withdrawMoney(){if(bank<1000){msg('Your bank does not have ₦1,000.');return}
bank-=1000;money+=1000;msg('💵 ATM gave you ₦1,000 cash.');saveGame()}
function applyJob(){let parts=$('jobSelect').value.split('|');
msg('📄 Sending application for '+parts[0]+'...');
setTimeout(()=>{if(Math.random()<.8){localStorage.setItem('b904_job',parts[0]);
localStorage.setItem('b904_salary',parts[1]);
msg('🎉 Congratulations! You got the '+parts[0]+' job! Come to work every day.')}
else msg('😔 They said try again. Send application again.');update()},1200)}
function goToWork(){let job=localStorage.getItem('b904_job');
if(!job){msg('Apply for a job first.');return}
let today=new Date().toDateString();
if(localStorage.getItem('b904_workday')==today){msg('You already worked today. Come back tomorrow.');return}
localStorage.setItem('b904_workday',today);
let salary=+localStorage.getItem('b904_salary')||5000;bank+=salary;hunger=Math.max(10,hunger-20);
msg('💼 You worked as '+job+' today. Salary ₦'+salary.toLocaleString()+' entered your bank!');saveGame()}
function enterClub(){if(money<1000){msg('Club entry is ₦1,000.');return}
money-=1000;$('thing').innerText='🪩 🎶 💃🏾';$('player').className='dance';
msg('🪩 Welcome to the club! Dance, dance!');saveGame();
setTimeout(()=>$('player').className='',5000)}
function rentHotel(){if(money<3000){msg('Hotel room is ₦3,000.');return}
money-=3000;hunger=100;$('thing').innerText='🏨 🛏️ 📺';
msg('🏨 You rented a hotel room, ate, watched TV and slept well.');saveGame()}
function makeFriend(){msg('🤝 You sent friend request to real players online!');
if(client&&client.connected)client.publish('bluemonia904dem/chat',
JSON.stringify({u:'System',t:user+' wants to make friends. Who wants to be her friend?'}))}

function movePlayer(d){pos=Math.max(2,Math.min(88,pos+d*8));let b=Math.random()<.5;
$('player').className=b?'bump':'';msg(b?'This road is bumpy!':'This road is smooth.');
if(Math.random()<.2)meetGang();update()}
function enterBus(){msg('🚌 Bus door opening... You entered. Vroom!');money-=200;pos=70;saveGame()}
function enterBike(){msg('🏍️ You entered bike. Bike started!');money-=300;pos=75;saveGame()}
function enterHouse(){msg('🏠 You entered house and sat down. Food is ready.');spoons=0}
function eatFood(){if(money<100){msg('No money for food! Withdraw from bank.');return}
spoons++;hunger=Math.min(100,hunger+18);money-=100;
msg(spoons>=5?'😋 I am full!':'🥄 Spoon '+spoons+'... yummy!');saveGame()}
function drinkWater(){hunger=Math.min(100,hunger+5);msg('💧 You drank water. Ahh!');update()}
function meetGang(){gangHere=true;msg('😎 Gang: Afa! Bring money now!')}
function shootGang(){if(!gangHere){msg('No gang here.');return}gangHere=false;money+=1000;
msg('🔫 Pah! Gang ran away. You got ₦1,000.');saveGame()}
function giveMoney(){if(!gangHere){msg('No gang here.');return}if(money<500){msg('You do not have ₦500.');return}
money-=500;gangHere=false;msg('😎 Gang: Correct babe! Make we play ball!');saveGame();playFootball()}
function playFootball(){if(Math.random()<.6){money+=3000;msg('⚽ GOOOAL! You won ₦3,000.')}
else msg('⚽ Goalkeeper caught it.');saveGame()}
function travelState(){let s=$('stateSelect').value;if(money<5000){msg('Ticket is ₦5,000.');return}
money-=5000;localStorage.setItem('b904_place',s);msg('✈️ Welcome to '+s+'!');saveGame()}
function addChat(t){let d=document.createElement('div');d.innerText=t;$('chatBox').appendChild(d);$('chatBox').scrollTop=9999}
function sendChat(){let t=$('chatText').value.trim();if(!t)return;$('chatText').value='';
if(client&&client.connected)client.publish('bluemonia904dem/chat',JSON.stringify({u:user,t:t}));
else addChat('System: Not connected yet.')}
function logoutUser(){localStorage.removeItem('b904_user');location.reload()}
if(user)showGuide();
</script></body></html>
