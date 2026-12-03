# Portfólio — Leandro Rodrigues

Meu portfólio de desenvolvedor front-end: apresentação, tecnologias, projetos com tela e links, experiência profissional e contato pelo WhatsApp.

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**Site:** [meu-portfolio-leandro-rodrigues.vercel.app](https://meu-portfolio-leandro-rodrigues.vercel.app)

![Página inicial do portfólio](docs/desktop.png)

## Projetos em destaque

A seção de projetos funciona como uma janela de app: a lista fica à esquerda e o projeto escolhido abre ao lado, com a tela, as tecnologias e os links do site e do código.

![Seção de projetos com o Arquivo Malharia aberto](docs/projetos.png)

| Projeto | O que é |
|---|---|
| **Arquivo Malharia** | App desktop offline (Electron + SQLite) feito para a malharia onde trabalho na TI: clientes com dados fiscais, fichas técnicas com custo calculado, pedidos impressos e backup. Código privado. |
| **FinanceFlow** | Controle financeiro com dashboard, transações, importação de extratos OFX e relatórios. |
| **Caderneta** | Controle de gastos em PWA que funciona sem internet. |
| **Loja de Materiais** | Landing page com pedido de orçamento pelo WhatsApp. |
| **Restaurante** | Modelo de site com cardápio, pedidos pelo WhatsApp e mapa. |
| **Pokédex** | Os 1025 Pokémon com busca, filtros e evoluções, em JavaScript puro. |

## Destaques técnicos

- **Conteúdo separado da interface:** projetos, tecnologias, experiências e contatos ficam em `src/data/`. Para adicionar um projeto, basta incluir um objeto em `projects.js`. Os links de site e código são opcionais: sem eles, o card mostra uma observação (usado no projeto de código privado).
- **Design kit próprio em `public/kit/`:** CSS e JS de layout, componentes de interface, ícones, fundos, animações de entrada e o efeito de letras do título "Do layout ao deploy", carregados pelo `index.html`.
- **Acessibilidade:** seções com `aria-labelledby`, botões reais na lista de projetos (`aria-pressed`) e painel com `aria-live` para anunciar o projeto aberto.
- Estilização em CSS puro, com layout responsivo e sem bibliotecas de UI.

## Estrutura

```
src/
├── components/
│   ├── layout/      # Header, Footer
│   ├── sections/    # Hero, Projects, Statement, Tech, About (com experiência)
│   └── ui/          # Arrow
├── data/            # projects.js, techs.js, experiences.js, contact.js
├── assets/images/   # foto de perfil e telas dos projetos
└── styles/
public/kit/          # design kit (layout, ui, ícones, fundos, animações)
docs/                # imagens deste README
```

## Como executar

```bash
git clone https://github.com/EldenXLe/Meu-Portfolio-Leandro-Rodrigues.git
cd Meu-Portfolio-Leandro-Rodrigues
npm install
npm run dev
```

## Contato

[LinkedIn](https://www.linkedin.com/in/leandrorodrigues-dev/) · [GitHub](https://github.com/EldenXLe)
