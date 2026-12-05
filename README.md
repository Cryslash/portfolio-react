# 🚀 Portfólio Pessoal — Crystofher Lins

Aplicação web responsiva desenvolvida com **React 19**, **TypeScript** e **Vite** para apresentar minha trajetória, habilidades técnicas, projetos desenvolvidos e canais de contato.

🔗 **Demo online:** [portfolio-react-five-tawny.vercel.app](https://portfolio-react-five-tawny.vercel.app)

---

## ✨ Funcionalidades e Arquitetura

- **Navegação por rotas e scroll:** páginas dedicadas para **Início** (`/`), **Tecnologias** (`/tecnologias`), **Projetos** (`/projetos`) e **Contato** (`/contato`), com tratamento para rotas não encontradas (`*`).
- **Transições animadas:** animações entre páginas e componentes com **Framer Motion** (`AnimatePresence`).
- **Catálogo interativo de projetos:** exibição dos projetos em cards com modal de detalhamento (`ProjectDialog`), tecnologias utilizadas e descrição.
- **Componentização e organização modular:** separação clara entre `pages/`, `components/`, `contexts/`, `data/`, `routers/`, `templates/` e `styles/` com CSS Modules.

---

## 🧰 Tecnologias Utilizadas

- **Core:** React 19, TypeScript, Vite
- **Roteamento & Animações:** React Router v7, Framer Motion
- **Ícones & UI:** Lucide React, CSS Modules
- **Qualidade de Código & Deploy:** ESLint, Prettier, Vercel

---

## 📁 Estrutura do Projeto

```text
src/
├── components/   # Componentes reutilizáveis (Menu, TypingText, ScrollNavigator, ProjectDialog, etc.)
├── contexts/     # Contexto de navegação por scroll (ScrollContext)
├── data/         # Dados de projetos, tecnologias/skills e contatos
├── lib/          # Utilitários de mapeamento de ícones e assets
├── pages/        # Páginas Home, Skills, Projects, Contact e NotFound
├── routers/      # Configuração de rotas (MainRouter e RouterContent)
├── styles/       # Estilos globais e tema
└── templates/    # Layout base da aplicação (MainTemplate)
```

---

## ⚙️ Como Executar Localmente

```bash
# 1. Clone o repositório
git clone https://github.com/Cryslash/portfolio-react.git
cd portfolio-react

# 2. Instale as dependências
npm install

# 3. Execute o servidor de desenvolvimento
npm run dev
```

Outros scripts disponíveis:
- `npm run build` — compila TypeScript e gera o bundle de produção
- `npm run lint` — executa a verificação com ESLint
- `npm run preview` — pré-visualiza o build de produção localmente
