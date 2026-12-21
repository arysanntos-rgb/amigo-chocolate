<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Amigo Secreto de Chocolate</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #fff8ef;
  color: #49352b;
  text-align: center;
  padding: 20px;
}
h1 { color: #75452e; }
.card {
  padding: 25px;
  margin: 18px auto;
  border-radius: 18px;
  max-width: 360px;
  box-shadow: 0 3px 10px #0002;
}
.blue { background: #d9efff; border: 2px solid #82c7f4; }
.pink { background: #ffe0eb; border: 2px solid #efa4bd; }
.card h2 { margin-top: 0; }
.card p { font-size: 21px; font-weight: bold; }
button {
  background: #75452e;
  color: white;
  border: 0;
  border-radius: 10px;
  padding: 14px 18px;
  margin: 8px;
  font-size: 16px;
}
.link {
  background: white;
  padding: 12px;
  margin: 10px auto;
  border-radius: 10px;
  overflow-wrap: anywhere;
  max-width: 400px;
}
small { color: #775f50; }
</style>
</head>
<body>

<h1>🍫 Amigo Secreto de Chocolate 🍫</h1>
<p>Uma brincadeira de carinho, alegria e amizade!</p>

<div id="admin">
<h2>Preparar a brincadeira</h2>
<p>Gere os 10 links individuais para os participantes.</p>
<button onclick="gerar()">Sortear e gerar links</button>
<div id="links"></div>
</div>

<div id="participante" hidden>
<h2>Seu cartão chegou! ❤️</h2>
<p>Leia seu cartão azul e descubra quem tem a resposta.</p>

<div class="card blue">
<h2>🔵 SUA PERGUNTA</h2>
<p id="pergunta"></p>
</div>

<div class="card pink">
<h2>🩷 SUA RESPOSTA</h2>
<p id="resposta"></p>
</div>

<p>Guarde seu segredo até a hora da brincadeira!</p>
</div>

<script>
const pares = [
["O que guardamos no guarda-roupa?", "Roupa"],
["O que adoça o café?", "Açúcar"],
["O que fecha uma panela?", "Tampa"],
["O que usamos para apontar o lápis?", "Apontador"],
["O que floresce no jardim?", "Flor"],
["O que encontramos nas páginas de um livro?", "História"],
["O que colocamos sobre o bolo?", "Cobertura"],
["O que passa pelo sapato?", "Cadarço"],
["O que nasce de uma árvore?", "Fruto"],
["O que brilha no céu durante a noite?", "Estrela"]
];

function embaralhar(lista) {
  let a = [...lista];
  for (let i = a.length - 1; i > 0; i--) {
    let j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function gerar() {
  const sorteio = embaralhar(pares);
  const base = location.origin + location.pathname;
  const area = document.getElementById("links");
  area.innerHTML = "<h3>Links individuais</h3>";

  sorteio.forEach((par, i) => {
    const anterior = (i + 9) % 10;
    const dados = {
      numero: i + 1,
      pergunta: par[0],
      resposta: sorteio[anterior][1]
    };

    const codigo = btoa(unescape(encodeURIComponent(JSON.stringify(dados))));
    const url = base + "?p=" + encodeURIComponent(codigo);

    const bloco = document.createElement("div");
    bloco.className = "link";

    const titulo = document.createElement("strong");
    titulo.textContent = "Participante " + (i + 1);

    const endereco = document.createElement("p");
    endereco.textContent = url;

    const botao = document.createElement("button");
    botao.textContent = "Copiar link";
    botao.onclick = () => {
      navigator.clipboard.writeText(url)
        .then(() => alert("Link copiado! Envie ao participante."));
    };

    bloco.append(titulo, endereco, botao);
    area.appendChild(bloco);
  });

  const aviso = document.createElement("p");
  aviso.textContent = "Sorteio concluído! Guarde os links e não gere outro sorteio.";
  area.appendChild(aviso);
}

const parametro = new URLSearchParams(location.search).get("p");

if (parametro) {
  try {
    const dados = JSON.parse(decodeURIComponent(escape(atob(parametro))));
    document.getElementById("admin").hidden = true;
    document.getElementById("participante").hidden = false;
    document.getElementById("pergunta").textContent = dados.pergunta;
    document.getElementById("resposta").textContent = dados.resposta;
  } catch(e) {
    document.body.innerHTML = "<h2>Link inválido. Peça um novo link à organização.</h2>";
  }
}
</script>
</body>
</html>
