# Challenge Amigo secreto (Alura + Oracle - One Next Education )  

Esta é uma aplicação web simples desenvolvida para facilitar a realização de sorteios de amigo secreto. Usuários podem adicionar nomes de participantes a uma lista e, com um clique, sortear aleatoriamente um nome, revelando o **"amigo secreto"**.  

O principal objetivo deste projeto é praticar e fortalecer habilidades em lógica de programação utilizando JavaScript, manipulação do DOM e eventos.

![alt text](./assets/image.png)

## ✨ Funcionalidades  

**Adicionar Nomes**: Permite que os usuários insiram o nome de um amigo em um campo de texto e o adicionem a uma lista.

**Validação de Entrada**: O sistema impede a adição de nomes vazios, exibindo um alerta para o usuário.

**Visualização da Lista**: Os nomes adicionados são exibidos em tempo real em uma lista na página.

**Sorteio Aleatório**: Um botão "Sortear" seleciona de forma aleatória um nome da lista de participantes.

**Exibição do Resultado**: O nome sorteado é destacado na tela para que todos possam ver.

## 🚀 Tecnologias Utilizadas  
O projeto foi construído utilizando tecnologias web fundamentais:

**HTML5**: Para a estrutura e semântica da página.

**CSS3**: Para a estilização e o design visual (através do arquivo style.css).

**JavaScript**: Para toda a lógica funcional, incluindo manipulação de eventos, validação e o sorteio.

## ⚙️ Como Usar  
Para executar este projeto localmente, siga os passos abaixo:

Clone o repositório ou baixe os arquivos  
Se estiver usando Git, você pode clonar o repositório. Caso contrário, apenas baixe os arquivos (index.html, app.js, style.css e a pasta assets).

Estrutura dos Arquivos  
Certifique-se de que os arquivos estejam na seguinte estrutura de pastas:

📂 **projeto-amigo-secreto**  
├── 📄 index.html  
├── 🎨 style.css  
├── ⚙️ app.js  
└── 📂 assets  
&emsp; ├── 🖼️ amigo-secreto.png  
&emsp; ├── 🖼️ image.png  
&emsp; └── 🖼️ play_circle_outline.png  


Abra no Navegador  
Abra o arquivo index.html diretamente no seu navegador de preferência (Google Chrome, Firefox, etc.).

Pronto! A aplicação estará funcionando e pronta para uso.

## 📄 Estrutura do Código  

**index.html**: Contém toda a estrutura HTML da página, incluindo o formulário de entrada, os botões e as listas onde os nomes e o resultado são exibidos.

**app.js**: O coração da aplicação. Este arquivo contém:

- A declaração do array amigos.

- A função adicionarAmigo() para adicionar novos participantes.

- A função atualizarLista() para renderizar a lista de nomes na tela.

- A função sortearAmigo() para realizar o sorteio e mostrar o resultado.

**style.css**: Arquivo responsável por todo o aspecto visual, fontes, cores e layout da aplicação.