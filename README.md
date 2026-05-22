# 📚 Alexandria

> Plataforma de troca e compartilhamento de livros entre usuários.

Alexandria é uma aplicação web desenvolvida como Trabalho de Conclusão de Curso (TCC) que permite aos usuários cadastrar livros que não utilizam mais, ganhar pontos por cada exemplar disponibilizado e utilizar esses pontos para adquirir livros de outros usuários — tudo sem necessidade de dinheiro.

---

## ✨ Funcionalidades

- **Cadastro e login** com verificação de e-mail (Firebase Authentication)
- **Catálogo de livros** com busca por título, autor ou ISBN
- **Cadastro de livros** pelo usuário, com upload de imagens via Cloudinary
- **Sistema de moedas/pontos** — ganhe 1 ponto por cada livro cadastrado e use pontos para solicitar livros
- **Minha estante** — organize seus livros em: *Meus Livros*, *Livros Lidos* e *Lista de Desejos*
- **Chat em tempo real** entre usuários para combinar trocas
- **Perfil do usuário** com edição de informações pessoais
- **Compra de moedas** com opções de pagamento (crédito, débito e Pix)
- **Sistema de avaliações** com estrelas para livros e usuários
- **Filtro por gênero literário** (Ficção, Romance, Aventura, Terror, Infantil, etc.)
- **Página de ajuda** e FAQ

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
|--------|------------|
| Frontend | HTML5, CSS3, JavaScript (ES Modules) |
| Estilização | Bootstrap 5, CSS customizado |
| Backend / Banco de dados | Firebase Firestore |
| Autenticação | Firebase Authentication |
| Armazenamento de imagens | Cloudinary |
| Fontes | Bebas Neue, New Amsterdam |

---

## 📁 Estrutura do Projeto

```
Alexandria-TCC-main/
├── public/
│   ├── index.html              # Página inicial (Home)
│   ├── css/                    # Estilos por página
│   │   ├── home.css
│   │   ├── login.css
│   │   ├── chat.css
│   │   └── ...
│   ├── js/                     # Scripts por funcionalidade
│   │   ├── home.js
│   │   ├── login.js
│   │   ├── chat.js
│   │   ├── perfil.js
│   │   ├── cadastro_livro.js
│   │   └── firebase/
│   │       ├── configuracao.js # Inicialização do Firebase
│   │       └── configLivro.js  # Funções de busca de livros
│   ├── pages/                  # Páginas HTML
│   │   ├── login.html
│   │   ├── TodosLivros.html
│   │   ├── livro.html
│   │   ├── chat.html
│   │   ├── perfil.html
│   │   ├── minha_estante.html
│   │   ├── comprar_moedas.html
│   │   ├── como_funciona.html
│   │   ├── quem_somos.html
│   │   └── ...
│   ├── img/                    # Imagens e ícones
│   └── fonts/                  # Fontes customizadas
```

---

## 🚀 Como Executar Localmente

### Pré-requisitos

- Navegador moderno (Chrome, Firefox, Edge)
- Servidor local (ex: [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) no VS Code)

> ⚠️ O projeto utiliza ES Modules (`import/export`), portanto **não funciona abrindo o arquivo HTML diretamente** no navegador — é necessário um servidor local.

### Passos

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/Alexandria-TCC.git
   ```

2. Abra a pasta no VS Code e inicie o Live Server clicando em **"Go Live"** na barra inferior.

3. Acesse `http://127.0.0.1:5500/public/index.html` no navegador.

---

## 🔧 Configuração do Firebase

O arquivo de configuração do Firebase está em `public/js/firebase/configuracao.js`. Para rodar com seu próprio projeto Firebase:

1. Crie um projeto em [console.firebase.google.com](https://console.firebase.google.com)
2. Ative **Firestore Database** e **Authentication** (provedor de e-mail/senha)
3. Substitua os valores no arquivo de configuração:

```js
const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_PROJETO.firebaseapp.com",
  projectId: "SEU_PROJETO",
  storageBucket: "SEU_PROJETO.appspot.com",
  messagingSenderId: "SEU_SENDER_ID",
  appId: "SEU_APP_ID"
};
```

---

## 📖 Como Funciona a Plataforma

1. **Crie uma conta** e verifique seu e-mail
2. **Cadastre livros** que você não usa mais — cada livro cadastrado vale **1 ponto**
3. **Explore o catálogo** e encontre livros que deseja
4. **Use seus pontos** para solicitar um livro a outro usuário
5. **Combine a entrega** via chat integrado na plataforma
6. Em falta de pontos, é possível **comprar moedas** diretamente pela plataforma

---

## 👥 Autores

Desenvolvido como TCC — contribuições e detalhes dos autores a preencher.

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.
