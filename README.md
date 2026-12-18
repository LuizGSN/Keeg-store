# Keeg Store — Loja virtual front-end

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react) ![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite) ![Styled Components](https://img.shields.io/badge/Styled-Components-DB7093?style=for-the-badge&logo=styled-components) ![React Router](https://img.shields.io/badge/React-Router-7-CA4245?style=for-the-badge&logo=react-router)

E-commerce front-end completo desenvolvido com React 19 + Vite, consumindo a API pública DummyJSON para catálogo de produtos.

**Demonstração online:** https://keeg-store.vercel.app

![Keeg Store — página inicial](docs/images/keeg-store.png)

## ✨ Funcionalidades

- 🛒 Carrinho de compras
- ⭐ Lista de desejos (wishlist)
- 🔍 Filtros de produtos
- 💳 Checkout integrado
- 🧭 Navegação entre páginas com React Router (home, produtos, detalhes do produto, carrinho, wishlist e checkout)

## 🛠️ Tecnologias

| Front-end | Estilização | Ferramentas |
|---|---|---|
| React 19 | Styled Components 6 | Vite 6 |
| React Router DOM 7 | React Icons 5 | ESLint 9 |
| React Slick (carrossel) | Slick Carousel | React Toastify |

- **API de produtos:** DummyJSON

## 🖥️ Demonstração

Acesse a demonstração online: https://keeg-store.vercel.app

## 🚀 Como rodar

### Pré-requisitos

- Node.js 18+
- npm 9+

### Instalação

```bash
# Clone o repositório
git clone https://github.com/LuizGSN/Keeg-store.git
cd Keeg-store

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
npm run dev
```

## 📁 Estrutura do projeto

```text
Keeg-store/
├── src/
│   ├── assets/      # Imagens e recursos estáticos
│   ├── components/  # Componentes reutilizáveis
│   ├── context/     # Contextos globais (carrinho, wishlist)
│   ├── pages/       # Páginas da loja
│   ├── styles/      # Estilos globais
│   ├── App.jsx      # Componente raiz com as rotas
│   └── main.jsx     # Entry point da aplicação
├── index.html
├── package.json
└── vite.config.js
```

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para detalhes.

## 👨‍💻 Autor

Desenvolvido por **LuizGSN** — Suporte Técnico & Desenvolvimento Full Stack.

[Portfólio](https://portfolio-luizgsn.vercel.app) · [GitHub](https://github.com/LuizGSN) · [LinkedIn](https://www.linkedin.com/in/luizgsn/)
