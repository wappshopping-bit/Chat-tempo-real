<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chat Verde</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f1f1f1;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      height: 100vh;
    }

    h2 {
      text-align: center;
      background: #4CAF50;
      color: white;
      margin: 0;
      padding: 15px;
    }

    #chat-box {
      flex: 1;
      padding: 10px;
      overflow-y: auto;
      background: #fff;
    }

    .message {
      padding: 8px;
      margin: 5px 0;
      border-radius: 10px;
      max-width: 70%;
    }

    .sent {
      background: #DCF8C6;
      align-self: flex-end;
    }

    .received {
      background: #E5E5EA;
      align-self: flex-start;
    }

    #message-form {
      display: flex;
      background: #f1f1f1;
      padding: 10px;
    }

    #message-input {
      flex: 1;
      padding: 10px;
      font-size: 16px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    button {
      padding: 10px 15px;
      margin-left: 10px;
      background: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #45a049;
    }
  </style>
</head>
<body>
  <h2>Chat Verde</h2>
  <div id="chat-box"></div>
  <form id="message-form">
    <input type="text" id="message-input" placeholder="Digite sua mensagem..." required>
    <button type="submit">Enviar</button>
  </form>

  <!-- Firebase -->
  <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>

  <script>
    // 🔥 CONFIGURAÇÃO DO FIREBASE
    const firebaseConfig = {
      apiKey: "SUA_API_KEY_AQUI",
      authDomain: "SEU_PROJETO.firebaseapp.com",
      databaseURL: "https://SEU_PROJETO.firebaseio.com",
      projectId: "SEU_PROJETO",
      storageBucket: "SEU_PROJETO.appspot.com",
      messagingSenderId: "ID_MENSAGENS",
      appId: "SUA_APP_ID"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();

    const chatBox = document.getElementById("chat-box");
    const messageForm = document.getElementById("message-form");
    const messageInput = document.getElementById("message-input");

    const username = prompt("Digite seu nome:");

    // Enviar mensagem
    messageForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const message = messageInput.value.trim();
      if (message !== "") {
        db.ref("messages").push({
          user: username,
          text: message,
          timestamp: Date.now()
        });
        messageInput.value = "";
      }
    });

    // Receber mensagens em tempo real
    db.ref("messages").on("child_added", (snapshot) => {
      const data = snapshot.val();
      const div = document.createElement("div");
      div.classList.add("message");
      div.classList.add(data.user === username ? "sent" : "received");
      div.textContent = `${data.user}: ${data.text}`;
      chatBox.appendChild(div);
      chatBox.scrollTop = chatBox.scrollHeight;
    });
  </script>
</body>
</html>
