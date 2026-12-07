# Portfólio em HTML, CSS e JAVASCRIPT

Comecei criando o arquivo **index.html**, que define a estrutura da página. Na primeira linha, `<!DOCTYPE html>` indica que o documento usa HTML5, e a tag `<html lang="pt-BR">` define o idioma. No `<head>`, declarei a codificação de caracteres (UTF-8), a configuração de responsividade (viewport), o título da página e os vínculos com os arquivos externos `myStyle.css` (pela tag `<link>`) e `scripts.js` (pela tag `<script>`). Dentro do `<body>`, organizei a página em 6 seções:

**Seção 1 (header):** cabeçalho com o título `<h1>` com o nome do desenvolvedor e uma barra de navegação `<nav>` com quatro links (Início, Sobre, Projetos e Contato). Os links usam âncoras (`#sobre`, `#projetos`, `#contato`) que levam o usuário até a seção correspondente.

**Seção 2 (hero):** apresentação inicial, com a saudação "Olá, eu sou o dev Guilherme", a descrição "Desenvolvedor | Designer | Freelancer" e o botão "Ver Projetos", que leva à seção de projetos.

**Seção 3 (sobre):** seção "Sobre mim", com um parágrafo reservado para o resumo profissional, as habilidades e as experiências.

**Seção 4 (projetos):** uma `<div>` de classe `projects` com três `<div>` de classe `card`, cada uma com um título `<h3>` e uma descrição `<p>` do projeto.

**Seção 5 (contato):** formulário `<form>` com campos de nome, e-mail e mensagem, todos com o atributo `required`, que torna o preenchimento obrigatório. O evento `onsubmit` chama a função `enviarMensagem(event)`, e o botão "Enviar" finaliza o envio.

**Seção 6 (footer):** rodapé com o direito autoral (©) e o nome do autor.

Em seguida, criei o arquivo **myStyle.css**, responsável pela aparência da página, organizado em 8 partes:

**Parte 1 (reset e corpo):** o seletor universal `*` zera as margens e os espaçamentos, aplica `box-sizing: border-box` (que inclui borda e espaçamento interno no tamanho dos elementos) e define a fonte Segoe UI. O `body` recebe o fundo azul-claro (`#c9edfc`) e a cor do texto (`#070707`).

**Parte 2 (header e nav):** o cabeçalho fica fixo no topo (`position: fixed`), ocupa toda a largura, tem fundo azul semitransparente com efeito de desfoque (`backdrop-filter: blur`) e usa `display: flex` para alinhar o título e o menu. Os links do menu não têm sublinhado e possuem transição suave de 0.3s.

**Parte 3 (section):** todas as seções recebem espaçamento interno e altura mínima de `100vh`, ou seja, ocupam pelo menos a altura da tela.

**Parte 4 (hero):** usa `flexbox` para alinhar o conteúdo, com largura máxima de 500px para o texto, título de 40px e espaçamentos nos parágrafos.

**Parte 5 (botão .btn):** botão com fundo azul, cantos arredondados (`border-radius: 8px`), texto em negrito e mudança de cor para `#0ea5e9` ao passar o mouse (`:hover`).

**Parte 6 (projetos e cards):** os projetos usam `display: grid` com `repeat(auto-fit, minmax(250px, 1fr))`, que ajusta a quantidade de colunas conforme a largura da tela (layout responsivo). Cada card tem fundo azul, bordas arredondadas e sobe 5px ao passar o mouse (`transform: translateY(-5px)`).

**Parte 7 (formulário):** o formulário é exibido em coluna, com largura máxima de 400px, e os campos têm espaçamento, bordas arredondadas e sem borda padrão.

**Parte 8 (footer):** rodapé com texto centralizado, espaçamento interno e o mesmo fundo azul do cabeçalho.

Por fim, criei o arquivo **scripts.js**, que adiciona o comportamento da página. Ele contém a função `enviarMensagem(e)`, que recebe o evento de envio do formulário como parâmetro. Dentro dela:

**Passo 1:** `e.preventDefault()` impede o comportamento padrão do formulário, que seria recarregar a página ao enviar.

**Passo 2:** `alert("Mensagem enviada com sucesso!")` exibe uma janela de confirmação ao usuário.

Vale destacar que essa função apenas simula o envio: os dados digitados não são enviados a nenhum servidor.
