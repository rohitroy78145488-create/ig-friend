# ig-friend
Instagram friend yes/no page
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Quick Question</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #ffe6ee;
      font-family: Arial, sans-serif;
    }

    .box {
      background: white;
      padding: 25px 30px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }

    button {
      padding: 10px 20px;
      margin: 10px;
      border: none;
      border-radius: 25px;
      font-size: 16px;
      cursor: pointer;
    }

    #yes {
      background: #ff4d88;
      color: white;
    }

    #no {
      background: #eee;
      color: #555;
    }
  </style>
</head>
<body>

  <div class="box">
    <h3>Ria, can we be friends on Instagram? 😊</h3>
    <button id="yes">Yes 💕</button>
    <button id="no">No 😅</button>
  </div>

  <script>
    document.getElementById("yes").onclick = function () {
      window.location.href = "https://www.instagram.com/ryrokumar/";
    };

    document.getElementById("no").onclick = function () {
      alert("Okay 😊");
    };
  </script>

</body>
</html>
