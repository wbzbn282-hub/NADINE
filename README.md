<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Ellie</title>

<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    font-family: Arial, sans-serif;
    overflow: hidden;
  }

  /* PAGE 1 */
  #page1 {
    position: absolute;
    width: 100%;
    height: 100vh;
    background: url("https://i.pinimg.com/736x/e4/16/ba/e416ba14cbe065b548e7c034a9f4da73.jpg") center/cover no-repeat;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  /* dark overlay */
  #page1::before {
    content: "";
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.45);
  }

  #enterBtn {
    position: relative;
    padding: 16px 26px;
    border: none;
    border-radius: 14px;
    background: rgba(255,255,255,0.15);
    color: white;
    font-size: 18px;
    cursor: pointer;
    backdrop-filter: blur(10px);
    transition: 0.3s;
  }

  #enterBtn:hover {
    transform: scale(1.07);
    background: rgba(255,255,255,0.25);
  }

  /* PAGE 2 */
  #page2 {
    display: none;
    position: relative;
    height: 100vh;
    width: 100%;
    background: url("https://i.pinimg.com/736x/e4/16/ba/e416ba14cbe065b548e7c034a9f4da73.jpg") center/cover no-repeat;
    justify-content: center;
    align-items: center;
    text-align: center;
  }

  /* dark overlay */
  #page2::before {
    content: "";
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.55);
  }

  /* message box */
  .box {
    position: relative;
    max-width: 750px;
    padding: 30px;
    border-radius: 20px;

    background: rgba(0,0,0,0.35);
    backdrop-filter: blur(12px);

    box-shadow: 0 0 30px rgba(0,0,0,0.5);

    color: white;
    animation: fadeIn 1.2s ease;
  }

  h1 {
    color: #fbbf24;
    margin-bottom: 20px;
  }

  p {
    font-size: 18px;
    line-height: 1.9;
    color: #e5e7eb;
  }

  @keyframes fadeIn {
    from {opacity: 0; transform: translateY(20px);}
    to {opacity: 1; transform: translateY(0);}
  }

</style>
</head>

<body>

<!-- PAGE 1 -->
<div id="page1">
  <button id="enterBtn" onclick="openPage()">If you’re my Ellie</button>
</div>

<!-- PAGE 2 -->
<div id="page2">
  <div class="box">
    <h1>If you’re my Ellie</h1>
    <p>
      If you’re my Ellie, then you already know I don’t say things perfectly, but I always mean the way I care about you, and even when things go wrong between us, it doesn’t change that you’re still the part that makes everything feel worth it.
    </p>
  </div>
</div>

<script>
function openPage() {
  document.getElementById("page1").style.display = "none";
  document.getElementById("page2").style.display = "flex";
}
</script>

</body>
</html>  }

  #enterBtn {
    position: relative;
    padding: 16px 26px;
    border: none;
    border-radius: 14px;
    background: rgba(255,255,255,0.15);
    color: white;
    font-size: 18px;
    cursor: pointer;
    backdrop-filter: blur(10px);
    transition: 0.3s;
  }

  #enterBtn:hover {
    transform: scale(1.07);
    background: rgba(255,255,255,0.25);
  }

  /* PAGE 2 */
  #page2 {
    display: none;
    position: relative;
    height: 100vh;
    width: 100%;
    background: url("https://i.pinimg.com/736x/e4/16/ba/e416ba14cbe065b548e7c034a9f4da73.jpg") center/cover no-repeat;
    justify-content: center;
    align-items: center;
    text-align: center;
  }

  /* dark overlay for readability */
  #page2::before {
    content: "";
    position: absolute;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.55);
  }

  /* glass message box */
  .box {
    position: relative;
    max-width: 750px;
    padding: 30px;
    border-radius: 20px;

    background: rgba(255,255,255,0.10);
    backdrop-filter: blur(12px);

    box-shadow: 0 0 30px rgba(0,0,0,0.4);
    animation: fadeIn 1.2s ease;

    color: white;
  }

  h1 {
    color: #fbbf24;
    margin-bottom: 20px;
  }

  p {
    font-size: 18px;
    line-height: 1.9;
    color: #e5e7eb;
  }

  @keyframes fadeIn {
    from {opacity: 0; transform: translateY(20px);}
    to {opacity: 1; transform: translateY(0);}
  }

</style>
</head>

<body>

<!-- PAGE 1 -->
<div id="page1">
  <button id="enterBtn" onclick="openPage()">If you’re my Ellie</button>
</div>

<!-- PAGE 2 -->
<div id="page2">
  <div class="box">
    <h1>If you’re my Ellie</h1>
    <p>
      If you’re my Ellie, then you already know I don’t say things perfectly, but I always mean the way I care about you, and even when things go wrong between us, it doesn’t change that you’re still the part that makes everything feel worth it I don't want to be bad and I love you.
    </p>
  </div>
</div>

<script>
function openPage() {
  document.getElementById("page1").style.display = "none";
  document.getElementById("page2").style.display = "flex";
}
</script>

</body>
</html>
