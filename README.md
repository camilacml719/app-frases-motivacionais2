# app-frases-motivacionais2[index.html](https://github.com/user-attachments/files/22650870/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Frases Motivacionais</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🌟 Frases Motivacionais</h1>
    <nav>
      <button onclick="mostrarAba('frases')">Frases</button>
      <button onclick="mostrarAba('comentarios')">Comentários</button>
    </nav>
  </header>

  <main>
    <!-- ABA FRASES -->
    <section id="frases" class="aba ativa">
      <p id="frase">Clique no botão para ver uma frase motivacional!</p>[script.js](https://github.com/user-attachments/files/22650871/script.js)
const frases = [
  "Você é mais forte do que imagina.",
  "Acredite no seu potencial.",
  "Cada passo conta, não desista.",
  "A vida é feita de recomeços.",
  "O hoje é a oportunidade de criar um amanhã melhor.",
  "O sucesso é a soma de pequenos esforços repetidos todos os dias.",
  "Ser corajoso não é não ter medo, é avançar apesar dele.",
  "A felicidade não é um destino, é uma jornada.",
  "Você é capaz de coisas incríveis.",
  "Nunca subestime o poder de um sorriso.",
  "A chave é levantar uma vez mais.",
  "Não pare até sentir orgulho de si mesmo.",
  "Transforme seus sonhos em planos e seus planos em ações.",
  "A vida é 10% o que acontece com você e 90% como você reage a isso.",
  "O único limite para a realização do amanhã são as dúvidas de hoje.",
  "A persistência é o caminho do êxito.",
  "Grandes coisas nunca vêm de zonas de conforto.",
  "Acredite em si mesmo e todo o resto virá naturalmente.",
  "O melhor ainda está por vir.",
  "Você é o autor da sua própria história, faça dela uma grande aventura.",
  "Cada dia é uma nova chance para mudar sua vida.",
  "A vida começa quando você sai da zona de conforto.",
  "As quedas não te definem, mas sim as vezes que você se levanta.",
  "Acredite em si mesmo e em tudo o que você é. Saiba que existe algo dentro de você que é maior do que qualquer obstáculo.",
  "O sucesso é a soma de pequenos esforços repetidos dia após dia.",
  "Acredite que você pode, assim você já está no meio do caminho.",
  "A vida é 10% o que acontece com você e 90% como você reage a isso.",
  "Não importa o quão devagar você vá, desde que você não pare.",
  "A única maneira de fazer um excelente trabalho é amar o que você faz.",
  "O futuro pertence àqueles que acreditam na beleza dos seus sonhos.",
  "A jornada de mil milhas começa com um único passo.",
  "Você nunca é velho demais para definir outro objetivo ou sonhar um novo sonho.",
  "Acredite em si mesmo e todo o resto virá naturalmente.",
  "O melhor ainda está por vir.",
  "Você é o autor da sua própria história, faça dela uma grande aventura.",
  "Cada dia é uma nova chance para mudar sua vida.",
  "A vida começa quando você sai da zona de conforto.",
  "As quedas não te definem, mas sim as vezes que você se levanta.",
  "Acredite em si mesmo e em tudo o que você é. Saiba que existe algo dentro de você que é maior do que qualquer obstáculo.",
  "O sucesso é a soma de pequenos esforços repetidos dia após dia.",
  "Acredite que você pode, assim você já está no meio do caminho.",
  "A vida é 10% o que acontece com você e 90% como você reage a isso.",
  "Não importa o quão devagar você vá, desde que você não pare.",
  "A única maneira de fazer um excelente trabalho é amar o que você faz.",
  "O futuro pertence àqueles que acreditam na beleza dos seus sonhos.",
  "A jornada de mil milhas começa com um único passo.",
  "Você nunca é velho demais para definir outro objetivo ou sonhar um novo sonho."

];

function novaFrase() {
  const frase = frases[Math.floor(Math.random() * frases.length)];
  document.getElementById("frase").innerText = frase;
}

// Sistema de comentários local
document.getElementById("comentarioForm").addEventListener("submit", function(e) {
  e.preventDefault();
  const nome = document.getElementById("nome").value;
  const mensagem = document.getElementById("mensagem").value;

  if (nome && mensagem) {
    const comentario = { nome, mensagem, data: new Date().toLocaleString() };
    salvarComentario(comentario);
    mostrarComentarios();
    document.getElementById("comentarioForm").reset();
  }
});

function salvarComentario(comentario) {
  let comentarios = JSON.parse(localStorage.getItem("comentarios")) || [];
  comentarios.push(comentario);
  localStorage.setItem("comentarios", JSON.stringify(comentarios));
}

function mostrarComentarios() {
  let comentarios = JSON.parse(localStorage.getItem("comentarios")) || [];
  const lista = document.getElementById("listaComentarios");
  lista.innerHTML = "";
  comentarios.forEach(c => {
    const div = document.createElement("div");
    div.classList.add("comentario");
    div.innerHTML = "<strong>" + c.nome + "</strong> (" + c.data + ")<br>" + c.mensagem;
    lista.appendChild(div);
  });
}

// Mostrar ao carregar
mostrarComentarios();
      <button onclick="novaFrase()">✨ Nova Frase</button>
    </section>

    <!-- ABA COMENTÁRIOS -->
    <section id="comentarios" class="aba">
      <h2>💬 Deixe seu comentário</h2>
      <form id="comentarioForm">
        <input type="text" id="nome" placeholder="Seu nome" required>
        <textarea id="mensagem" placeholder="Escreva seu comentário..." required></textarea>
        <button type="submit">Enviar</button>
      </form>
      <div id="listaComentarios"></div>
    </section>
  </main>

  <script src="script.js"></script>
  <script>
    function mostrarAba(aba) {
      document.querySelectorAll(".aba").forEach(el => el.classList.remove("ativa"));[style.css](https://github.com/user-attachments/files/22650875/style.css)
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #fff8f0;
  color: #333;
  text-align: center;
}

header {
  background: #ffcc00;
  padding: 15px;
}

h1 {
  margin: 0;
}

.aba {
  display: none;
  padding: 20px;
}

.aba.ativa {
  display: block;
}

nav button {
  margin: 5px;
  padding: 10px 15px;
  border: none;
  border-radius: 8px;
  background: #ffcc00;
  cursor: pointer;
}

nav button:hover {
  background: #ff9900;
}

button {
  margin-top: 15px;
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background: #ff6600;
  color: #fff;
  cursor: pointer;
}

button:hover {
  background: #ff3300;
}

form {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 15px 0;
}

form input, form textarea {
  width: 80%;
  margin: 5px 0;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

#listaComentarios {
  margin-top: 20px;
  text-align: left;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.comentario {
  background: #fff3cd;
  border-left: 5px solid #ffcc00;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 5px;
}
      document.getElementById(aba).classList.add("ativa");
    }
  </script>
</body>
</html>
