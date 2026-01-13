<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To-Do Rain App</title>
<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #1a1a1a;
    color: white;
    overflow: hidden;
}
#rain-container {
    position: absolute;
    width: 100%;
    height: 100%;
    overflow: hidden;
    z-index: 0;
}
.todo-container {
    position: relative;
    z-index: 10;
    background: rgba(50,50,50,0.85);
    padding: 20px;
    border-radius: 15px;
    width: 350px;
    margin: 50px auto;
}
.todo-container h2 { text-align:center; }
input, input[type="time"], input[type="date"] {
    width: calc(100% - 20px);
    padding: 10px;
    margin-bottom: 10px;
    font-size:16px;
    border-radius:5px;
    border:none;
}
button { 
    width:100%; padding:10px; font-size:16px; border:none; border-radius:5px; margin-bottom:10px; cursor:pointer;
    background:#6c63ff; color:white; transition:0.3s;
}
button:hover{ background:#5750d4; }

#settings-btn {
    position: fixed; top:10px; right:10px;
    width:40px; height:40px; background:#6c63ff;
    border-radius:50%; cursor:pointer; text-align:center; line-height:40px; font-weight:bold; font-size:20px; color:white;
    z-index:20;
}
#settings-panel{
    position:fixed; top:60px; right:10px; background:rgba(50,50,50,0.95); padding:15px; border-radius:10px; display:none; z-index:20;
}
#settings-panel label{ display:block; margin:10px 0; }

/* Notes folder */
#notes-folder{
    position:fixed; bottom:20px; right:20px;
    background:rgba(50,50,50,0.95);
    padding:10px;
    border-radius:10px;
    width:280px;
    max-height:400px;
    overflow-y:auto;
    z-index:20;
    cursor:pointer;
}
#notes-folder h3{ margin:0 0 10px 0; font-size:16px; }
.note-item{ padding:5px; border-bottom:1px solid rgba(255,255,255,0.2); font-size:14px; color:#fff; display:none; }

/* Chap taraf vaqt */
#clock {
    position: fixed; top:10px; left:10px;
    background:rgba(0,0,0,0.5);
    padding:10px; border-radius:10px;
    font-size:16px;
    z-index:20;
}

/* Rain stickers */
.sticker-light{ position:absolute; font-size:30px; animation: stickerAnim 2s ease-out forwards;}
.sticker-dark{ position:absolute; font-size:30px; animation: stickerAnim 2s ease-out forwards;}
@keyframes stickerAnim{
    0%{ transform: translateY(0) scale(1); opacity:1; }
    100%{ transform: translateY(-100px) scale(1.5); opacity:0; }
}

.notification {
    position: fixed; bottom:20px; left:20px; background:#333; padding:15px; border-radius:10px; display:none; z-index:20;
}
</style>
</head>
<body>

<div id="rain-container"></div>

<div class="todo-container">
    <h2 id="title">Rejalar / Tasks</h2>
    <input type="text" id="taskInput" placeholder="Vazifa kiriting...">
    <input type="date" id="taskDate">
    <input type="time" id="taskTime">
    <button onclick="addTask()" id="addBtn">Qo'shish / Add</button>
</div>

<div id="settings-btn">⚙️</div>
<div id="settings-panel">
    <label>Language / Til:
        <select id="langSelect">
            <option value="uz">Uzbek</option>
            <option value="ru">Russian</option>
            <option value="en">English</option>
        </select>
    </label>
    <label>Brightness / Yorqinlik:
        <input type="range" id="brightness" min="0.1" max="1" step="0.1" value="1">
    </label>
    <label>Theme / Tema:
        <select id="themeSelect">
            <option value="light">Light / Yorug'</option>
            <option value="dark">Dark / Qorong'u</option>
        </select>
    </label>
    <label>Notification Sound / Ovoz:
        <select id="soundSelect">
            <option value="beep">Beep</option>
            <option value="chime">Chime</option>
            <option value="alert">Alert</option>
        </select>
    </label>
</div>

<div id="notes-folder">
    <h3>Eslatmalar / Notes</h3>
    <div id="notesList"></div>
</div>

<div id="clock"></div>

<div class="notification" id="notification"></div>

<audio id="soundBeep" src="https://www.soundjay.com/buttons/sounds/beep-07.mp3" preload="auto"></audio>
<audio id="soundChime" src="https://www.soundjay.com/buttons/sounds/button-10.mp3" preload="auto"></audio>
<audio id="soundAlert" src="https://www.soundjay.com/buttons/sounds/button-3.mp3" preload="auto"></audio>

<script>
// Dictionary
const langText = {
    uz: { title:"Rejalar", add:"Qo'shish", notify:"Vazifa vaqti keldi!", placeholder:"Vazifa kiriting..." },
    ru: { title:"Планы", add:"Добавить", notify:"Время задачи пришло!", placeholder:"Введите задачу..." },
    en: { title:"Tasks", add:"Add", notify:"Task time!", placeholder:"Enter task..." },
    america: { title:"Tasks", add:"Add", notify:"Task time!", placeholder:"Enter task..." }
};

const taskInput = document.getElementById("taskInput");
const taskDate = document.getElementById("taskDate");
const taskTime = document.getElementById("taskTime");
const notesFolder = document.getElementById("notes-folder");
const notesList = document.getElementById("notesList");
const langSelect = document.getElementById("langSelect");
const brightness = document.getElementById("brightness");
const themeSelect = document.getElementById("themeSelect");
const soundSelect = document.getElementById("soundSelect");
const title = document.getElementById("title");
const addBtn = document.getElementById("addBtn");
const notificationDiv = document.getElementById("notification");
const clockDiv = document.getElementById("clock");

const rainContainer = document.getElementById("rain-container");

let tasks = [];
let notesOpen=false;

// Rain stickers
const stickersLight = ["⭐","💎"];
const stickersDark = ["💡","🏆"];

// Settings toggle
document.getElementById("settings-btn").onclick = ()=>{
    const sp = document.getElementById("settings-panel");
    sp.style.display = sp.style.display==="none"?"block":"none";
}

// Add task
function addTask(){
    let text = taskInput.value.trim();
    let date = taskDate.value;
    let time = taskTime.value;
    if(!text){ alert("Vazifa kiriting!"); return; }
    if(!date || !time){ alert("Sana va vaqtni belgilang!"); return; }

    let selectedDate = new Date(date+"T"+time);
    let today = new Date();
    today.setHours(0,0,0,0);
    if(selectedDate < today){ alert("Bugungi kundan oldingi sana tanlab bo'lmaydi!"); return; }

    tasks.push({text,date,time,datetime:selectedDate,notified:false});
    updateNotes();
    taskInput.value=""; taskDate.value=""; taskTime.value="";
}

// Update notes
function updateNotes(){
    notesList.innerHTML="";
    tasks.forEach((t,i)=>{
        let div = document.createElement("div");
        div.className="note-item";
        div.innerText = `${i+1}. ${t.text} (${t.date} ${t.time})`;
        div.style.display = notesOpen ? "block":"none";
        notesList.appendChild(div);
    });
}

// Toggle notes open/close
notesFolder.onclick = ()=>{
    notesOpen = !notesOpen;
    Array.from(notesList.children).forEach(div=>{
        div.style.display = notesOpen?"block":"none";
    });
}

// Clock and timezone
// Clock va timezone
function updateClock(){
    let now = new Date();
    let tz = langSelect.value;

    if(tz === "en") {
        // English → Amerika (New York) vaqti
        now = new Date(new Date().toLocaleString("en-US", {timeZone:"America/New_York"}));
    } else if(tz === "ru") {
        // Rossiya vaqti
        now = new Date(new Date().toLocaleString("ru-RU", {timeZone:"Europe/Moscow"}));
    } else {
        // O‘zbekiston vaqti (default)
        now = new Date();
    }

    let d = ("0" + now.getDate()).slice(-2);
    let m = ("0" + (now.getMonth() + 1)).slice(-2);
    let y = now.getFullYear();
    let h = ("0" + now.getHours()).slice(-2);
    let min = ("0" + now.getMinutes()).slice(-2);

    clockDiv.innerText = `${d}.${m}.${y} ${h}:${min}`;
}

// har sekund yangilash
setInterval(updateClock, 1000);


setInterval(updateClock,1000);

// Notifications & reward
function showNotification(msg){
    notificationDiv.innerText = msg;
    notificationDiv.style.display="block";
    setTimeout(()=> notificationDiv.style.display="none",3000);

    let soundChoice = soundSelect.value;
    if(soundChoice==="beep") document.getElementById("soundBeep").play();
    else if(soundChoice==="chime") document.getElementById("soundChime").play();
    else if(soundChoice==="alert") document.getElementById("soundAlert").play();
}

function showReward(){
    const sticker = document.createElement("div");
    sticker.className = themeSelect.value==="light"?"sticker-light":"sticker-dark";
    const icons = themeSelect.value==="light"?stickersLight:stickersDark;
    sticker.innerText = icons[Math.floor(Math.random()*icons.length)];
    sticker.style.left = (50+Math.random()*500)+"px";
    sticker.style.top = "400px";
    document.body.appendChild(sticker);
    setTimeout(()=> document.body.removeChild(sticker),2000);
}

// Language / brightness / theme
themeSelect.addEventListener("change", () => {
    const theme = themeSelect.value;

    if(theme === "light") {
        document.body.style.background = "#ffffff";
        document.body.style.color = "#000000";
        // Rain container uchun light stickers
        stickersLight = ["⭐","💎"];
    } else if(theme === "dark") {
        document.body.style.background = "#1a1a1a";
        document.body.style.color = "#ffffff";
        stickersLight = ["💡","💎"];
    }
});


brightness.addEventListener("input",()=>document.body.style.opacity=brightness.value);
themeSelect.addEventListener("change",()=>{});

// Rain effect
function createRainItem(){
    const item=document.createElement("div");
    const icons = themeSelect.value==="light"?stickersLight:stickersDark;
    item.innerText=icons[Math.floor(Math.random()*icons.length)];
    item.style.position="absolute";
    item.style.fontSize=(20+Math.random()*30)+"px";
    item.style.left=Math.random()*window.innerWidth+"px";
    item.style.top="-50px";
    rainContainer.appendChild(item);
    let speed=2+Math.random()*3;
    function fall(){
        let top=parseFloat(item.style.top);
        if(top>window.innerHeight) rainContainer.removeChild(item);
        else { item.style.top=(top+speed)+"px"; requestAnimationFrame(fall); }
    }
    fall();
}
setInterval(createRainItem,100);

// Check task datetime every second
setInterval(()=>{
    let now = new Date();
    tasks.forEach(t=>{
        if(!t.notified && now >= t.datetime){
            t.notified = true;
            showNotification(langText[langSelect.value].notify + " " + t.text);
            showReward();
        }
    });
},1000);
</script>

</body>
</html>
