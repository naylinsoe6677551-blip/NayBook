# NayBook
NayBook Social Network
<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NayBook</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f0f2f5;
  margin: 0;
}
header {
  background: #1877f2;
  color: white;
  padding: 18px;
  font-size: 28px;
  font-weight: bold;
}
.box {
  background: white;
  margin: 15px;
  padding: 20px;
  border-radius: 10px;
}
input {
  width: 95%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 20px;
}
button {
  background: #1877f2;
  color: white;
  border: none;
  padding: 10px 25px;
  border-radius: 8px;
}
</style>
</head>
<body>

<header>🌐 NayBook</header>

<div class="box">
<h2>မင်္ဂလာပါ 👋</h2>
<p>NayBook မှ ကြိုဆိုပါတယ်။</p>
<input id="post" placeholder="ဘာတွေမျှဝေချင်လဲ။">
<br><br>
<button onclick="share()">Post</button>
</div>

<div id="posts"></div>

<script>
function share() {
  let text = document.getElementById("post").value;
  if(text.trim() === "") return;

  let box = document.createElement("div");
  box.className = "box";
  box.innerText = text;

  document.getElementById("posts").prepend(box);
  document.getElementById("post").value = "";
}
</script>

</body>
</html>
