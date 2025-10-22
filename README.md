# insteckproject.github.io
jogos
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Insteck Project</title>
<style>
    body { font-family: Arial, sans-serif; background-color: #f0f8ff; margin: 0; padding: 0; text-align: center; }
    #loginContainer { margin-top: 50px; }
    input, textarea, select { padding: 10px; margin: 5px; font-size: 16px; }
    button { padding: 10px 20px; font-size: 16px; cursor: pointer; margin: 5px; }
    #adminPanel, #gamesPanel { display: none; margin-top: 20px; text-align: left; }
    .redTheme { background-color: #ff4d4d; color: white; }
    #easterMessage { margin-top: 20px; font-weight: bold; }
    .section { border: 1px solid #aaa; padding: 10px; margin: 10px 0; background-color: #fff; }
    iframe { border: none; margin-top: 10px; }
</style>
</head>
<body>
<h1>Bem-vindo ao Insteck Project</h1>

<div id="loginContainer">
    <input type="text" id="user" placeholder="Usuário"><br>
    <input type="password" id="pass" placeholder="Senha"><br>
    <button onclick="login()">Entrar</button>
</div>

<div id="easterMessage"></div>

<div id="adminPanel">
    <h2>Painel de Administrador</h2>
    <div class="section">
        <h3>Usuários do site</h3>
        <button onclick="showUsers()">Ver todos os usuários</button>
        <ul id="userList"></ul>
    </div>
    <div class="section">
        <h3>Reportes / Perguntas</h3>
        <textarea id="reportText" rows="4" cols="50" placeholder="Escreva um reporte ou pergunta"></textarea><br>
        <button onclick="submitReport()">Enviar</button>
        <ul id="reportList"></ul>
    </div>
</div>

<div id="gamesPanel">
    <h2>Jogos Grátis</h2>
    
    <div class="section">
        <h3>Jogos grátis da Steam</h3>
        <ul>
            <li><a href="https://store.steampowered.com/app/620980/Battle_Royale_Game/" target="_blank">Battle Royale Game (Steam)</a></li>
            <li><a href="https://store.steampowered.com/app/552990/VRChat/" target="_blank">VRChat</a></li>
            <li><a href="https://store.steampowered.com/app/736150/Dauntless/" target="_blank">Dauntless</a></li>
        </ul>
    </div>
    
    <div class="section">
        <h3>Friday Night Funk Web</h3>
        <iframe src="https://scratch.mit.edu/projects/629248282/embed" width="800" height="600"></iframe>
        <p>Use setas do teclado para jogar.</p>
    </div>

    <div class="section">
        <h3>Minigames HTML5</h3>
        <iframe src="https://www.crazygames.com/embed/2048" width="600" height="600"></iframe>
        <p>2048 - Minigame gratuito para jogar no navegador.</p>
    </div>
</div>

<script>
const users = ["user1", "user2", "user3"]; // Lista de usuários simulada
const reports = [];

function login() {
    const user = document.getElementById('user').value.trim();
    const pass = document.getElementById('pass').value.trim();
    const easterMessage = document.getElementById('easterMessage');

    document.body.classList.remove('redTheme');
    easterMessage.textContent = "";
    document.getElementById('adminPanel').style.display = "none";
    document.getElementById('gamesPanel').style.display = "none";

    // Admin principal
    if(user === "ce5477871@gmail.com" && pass === "CaRlOsR1006") {
        alert("Bem-vindo, Admin!");
        document.getElementById('adminPanel').style.display = "block";
        document.getElementById('gamesPanel').style.display = "block";
        return;
    }

    // Easter Eggs
    if(user.toLowerCase() === "charlies") {
        const hour = new Date().getHours();
        if(hour >= 12 && hour <= 14) {
            easterMessage.textContent = "Você é admin temporário! Aproveite.";
            document.getElementById('adminPanel').style.display = "block";
        } else {
            easterMessage.textContent = "CharliEs detectado, mas ainda não é hora do admin.";
        }
        document.getElementById('gamesPanel').style.display = "block";
        return;
    }

    if(user.toLowerCase() === "coolkid") {
        document.body.classList.add('redTheme');
        easterMessage.textContent = "Tema CoolKid ativado! Tudo vermelho!";
        document.getElementById('gamesPanel').style.display = "block";
        return;
    }

    alert("Usuário ou senha incorretos!");
    document.getElementById('gamesPanel').style.display = "block";
}

function showUsers() {
    const userList = document.getElementById('userList');
    userList.innerHTML = "";
    users.forEach(u => {
        const li = document.createElement('li');
        li.textContent = u;
        userList.appendChild(li);
    });
}

function submitReport() {
    const text = document.getElementById('reportText').value.trim();
    if(text) {
        reports.push(text);
        const reportList = document.getElementById('reportList');
        const li = document.createElement('li');
        li.textContent = text;
        reportList.appendChild(li);
        document.getElementById('reportText').value = "";
        alert("Reporte enviado!");
    } else {
        alert("Digite algo para enviar.");
    }
}
</script>
</body>
</html>
