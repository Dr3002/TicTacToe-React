<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:8b5cf6,100:a78bfa&height=200&section=header&text=Tic%20Tac%20Toe&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Jogo%20da%20Velha%20com%20React%2019&descAlignY=58&descSize=20&descFontColor=e0e7ff" width="100%"/>

<br/>

![React](https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=white&labelColor=0f172a)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black&labelColor=0f172a)
![CSS3](https://img.shields.io/badge/CSS3-Estilizado-1572B6?style=for-the-badge&logo=css3&logoColor=white&labelColor=0f172a)
![License](https://img.shields.io/badge/Licença-MIT-22c55e?style=for-the-badge&labelColor=0f172a)

<br/>

> **Jogo da Velha clássico** construído com React 19, com viagem no tempo entre jogadas e detecção automática de vencedor.

<br/>

[![▶ Jogar Agora](https://img.shields.io/badge/▶%20Jogar%20Agora-6366f1?style=for-the-badge&logoColor=white)](https://codesandbox.io)
&nbsp;
[![⭐ Dar Estrela](https://img.shields.io/badge/⭐%20Dar%20Estrela-f59e0b?style=for-the-badge)](https://github.com)

</div>

---

## ✨ Funcionalidades

<table>
<tr>
<td width="50%">

### 🎮 Jogabilidade
- Tabuleiro 3×3 interativo
- Turnos alternados entre **X** e **O**
- Detecção automática de vencedor
- Indicação do próximo jogador

</td>
<td width="50%">

### ⏪ Viagem no Tempo
- Histórico completo de jogadas
- Volte para qualquer momento do jogo
- Reinicie com um clique
- Estado imutável por jogada

</td>
</tr>
</table>

---

## 🖼️ Preview

<div align="center">

```
┌─────────────────────────────────────────┐
│         Jogo da Velha — React           │
├──────────────────┬──────────────────────┤
│                  │  Histórico           │
│   X  │  O  │    │ ─────────────────    │
│ ─────┼─────┼─── │ [Ir ao início]       │
│      │  X  │  O │ [Ir à jogada #1]     │
│ ─────┼─────┼─── │ [Ir à jogada #2]     │
│   X  │     │    │ [Ir à jogada #3]     │
│                  │                      │
│  Vencedor: X  🏆 │                      │
└──────────────────┴──────────────────────┘
```

</div>

---

## 🗂️ Estrutura do Projeto

```
TicTacToe-React/
│
├── 📁 public/
│   └── index.html          ← Ponto de entrada HTML
│
├── 📁 src/
│   ├── App.js              ← Lógica do jogo e componentes
│   ├── index.js            ← Renderização React DOM
│   └── styles.css          ← Estilos do tabuleiro
│
├── package.json            ← Dependências e scripts
└── README.md               ← Você está aqui!
```

---

## 🧱 Arquitetura de Componentes

```
Game
├── state: history[], currentMove
├── fn: handlePlay(), jumpTo()
│
└── Board
    ├── props: xIsNext, squares, onPlay
    ├── fn: handleClick(i), calculateWinner()
    │
    └── Square × 9
        ├── props: value, onSquareClick
        └── renders: "X" | "O" | null
```

<div align="center">

| Componente | Responsabilidade |
|:----------:|:-----------------|
| `Game` | Gerencia histórico e viagem no tempo |
| `Board` | Renderiza o grid 3×3 e detecta vencedor |
| `Square` | Botão individual clicável do tabuleiro |
| `calculateWinner` | Verifica todas as 8 combinações vencedoras |

</div>

---

## ⚙️ Lógica de Vitória

A função `calculateWinner` verifica **8 combinações possíveis**:

<div align="center">

| Tipo | Combinações de índices |
|:----:|:----------------------:|
| 🔵 Linhas | `[0,1,2]` · `[3,4,5]` · `[6,7,8]` |
| 🟣 Colunas | `[0,3,6]` · `[1,4,7]` · `[2,5,8]` |
| 🟠 Diagonais | `[0,4,8]` · `[2,4,6]` |

</div>

```js
// Visualização do tabuleiro (índices)
 0 | 1 | 2
───┼───┼───
 3 | 4 | 5
───┼───┼───
 6 | 7 | 8
```

---

## 🚀 Como Rodar Localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) v16 ou superior
- [npm](https://www.npmjs.com/) ou [pnpm](https://pnpm.io/)

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/TicTacToe-React.git

# 2. Entre na pasta do projeto
cd TicTacToe-React

# 3. Instale as dependências
npm install
# ou
pnpm install

# 4. Inicie o servidor de desenvolvimento
npm start
```

Abra [http://localhost:3000](http://localhost:3000) no navegador. 🎉

### Build para produção

```bash
npm run build
```

---

## 🛠️ Tecnologias

<div align="center">

| Tecnologia | Versão | Função |
|:----------:|:------:|:-------|
| ![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black) | ^19.1.0 | Biblioteca de UI |
| ![React DOM](https://img.shields.io/badge/-React%20DOM-61DAFB?logo=react&logoColor=black) | ^19.1.0 | Renderização no navegador |
| ![React Scripts](https://img.shields.io/badge/-React%20Scripts-09D3AC?logo=create-react-app&logoColor=white) | ^5.0.0 | Toolchain de build |

</div>

---

## 📖 Como Jogar

1. **O jogador X** começa sempre
2. **Clique** em qualquer quadrado vazio para marcar
3. Os jogadores **alternam automaticamente** os turnos
4. O primeiro a alinhar **3 marcas** em linha, coluna ou diagonal **vence** 🏆
5. Use o **painel de histórico** à direita para voltar a qualquer jogada anterior

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo `LICENSE` para mais detalhes.

---

<div align="center">

Desenvolvido seguindo o tutorial oficial do [React](https://react.dev/learn/tutorial-tic-tac-toe) ⚛️

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a78bfa,50:8b5cf6,100:6366f1&height=100&section=footer" width="100%"/>

</div>
