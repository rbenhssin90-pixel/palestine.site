# palestine.site 
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Palestine Interactive Enhanced</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
body{background:#000;color:#eee;overflow:hidden}

/* الخلفية */
.background{
  position:fixed;inset:0;
  background:linear-gradient(120deg,#000,#111,#000);
  animation:bgMove 10s infinite alternate;
  z-index:0;
}
@keyframes bgMove{from{filter:brightness(.7)}to{filter:brightness(1)}}

/* المشهد */
.scene{
  position:absolute;inset:0;
  display:flex;align-items:center;justify-content:center;
  gap:80px;
  z-index:2;
}

/* ===== العلم ===== */
.flag{
  position:relative;
  width:420px;height:210px;
  cursor:pointer;
  box-shadow:0 0 35px rgba(255,255,255,.35);
  transition:all 1.2s ease;
  z-index:3;
  animation:flagFloat 3s ease-in-out infinite;
}

@keyframes flagFloat{
  0%,100%{transform:translateY(0);}
  50%{transform:translateY(-5px);}
}

.black,.white,.green{width:100%;height:33.33%}
.black{background:#000}
.white{background:#fff}
.green{background:#0a8f08}

.red{
  position:absolute;left:0;top:0;
  width:0;height:0;
  border-top:105px solid transparent;
  border-bottom:105px solid transparent;
  border-left:160px solid red;
}

/* ===== النص ===== */
.story{
  max-width:520px;
  opacity:0;
  transform:translateX(60px);
  transition:all 1s ease;
  z-index:4;
}
.story h1{font-size:40px;margin-bottom:12px}
.story p{font-size:18px;line-height:1.8;color:#ddd}

/* ===== الحالة المفتوحة ===== */
.scene.open .flag{
  transform:translateX(260px) scale(.75);
  border-radius:50%;
  width:180px;height:180px;
  overflow:hidden;
  box-shadow:0 0 50px rgba(255,255,255,.6);
}

.scene.open .red{
  opacity:0;
  transition:opacity .6s ease;
}

.scene.open .story{
  opacity:1;
  transform:translateX(0);
}

/* تلميح */
.hint{
  position:fixed;bottom:18px;width:100%;
  text-align:center;font-size:14px;opacity:.7;
  z-index:5;
}

/* ===== الشرارات ===== */
.spark{
  position:absolute;
  bottom:0;
  width:3px;
  height:3px;
  background:#ff0;
  border-radius:50%;
  opacity:0.8;
  animation:sparkMove linear infinite;
  z-index:1;
}
@keyframes sparkMove{
  0%{transform:translateY(0) scale(1); opacity:0.8;}
  50%{opacity:1;}
  100%{transform:translateY(-150px) scale(0.5); opacity:0;}
}

</style>
</head>

<body>

<div class="background"></div>

<div class="scene" id="scene">
  <!-- العلم -->
  <div class="flag" id="flag">
    <div class="red"></div>
    <div class="black"></div>
    <div class="white"></div>
    <div class="green"></div>
  </div>

  <!-- النص -->
  <div class="story">
    <h1>ما وراء العلم</h1>
    <p>
      عندما يتحرّك العلم، تتحرّك الحكايات خلفه.
      معاناة إنسان، صبر أمّ، وطفل يحلم بحياة عاديّة.
    </p>
    <p>
      هنا، القراءة ليست واجبًا… بل مشاركة.
    </p>
  </div>
</div>

<div class="hint">اضغط على علم فلسطين 🇵🇸</div>

<!-- الشرارات -->
<div id="sparksContainer"></div>

<script>
const scene = document.getElementById("scene");
const flag  = document.getElementById("flag");
const sparksContainer = document.getElementById("sparksContainer");

// عند الضغط على العلم
flag.addEventListener("click",()=>{
  scene.classList.toggle("open");
});

// انشاء شرارات عشوائية
function createSparks(num){
  for(let i=0;i<num;i++){
    const spark = document.createElement('div');
    spark.classList.add('spark');
    spark.style.left = Math.random() * window.innerWidth + 'px';
    spark.style.animationDuration = (Math.random()*2 + 1) + 's';
    sparksContainer.appendChild(spark);
  }
}
createSparks(30);
</script>

</body>
</html>
