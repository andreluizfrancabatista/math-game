# ➕ Conta Rápida — Jogo de Adição

Jogo educativo de contas de adição para crianças, desenvolvido em HTML, CSS e JavaScript puro. Sem dependências externas, sem frameworks — um único arquivo para abrir no navegador ou hospedar no GitHub Pages.

## 🎮 Como jogar

1. Uma conta de adição aparece em destaque no centro da tela (ex: `7 + 5 = ?`)
2. Clique no botão com a resposta correta entre os números de **0 a 20** na parte inferior
3. Se acertar, a conta avança automaticamente para a próxima
4. Se errar, o botão pisca em vermelho e você tenta de novo — **só avança quem acerta!**
5. O jogo tem **10 questões** por rodada

## ✨ Funcionalidades

- 🔢 Operações geradas aleatoriamente com parcelas entre 0 e 10
- 🎯 21 botões de resposta (0 a 20), sem campo de texto
- 📊 Barra de progresso ao longo das 10 questões
- ✅ Placar de acertos e 🔥 contador de sequência (*streak*)
- 🎊 Confetes ao manter sequência de acertos ou terminar o jogo
- 💬 Mensagens variadas de incentivo a cada resposta
- 🔄 Botão de reinício ao final da rodada
- 📱 Layout responsivo — funciona em celular e desktop

## 🚀 Como usar

### Localmente

Basta abrir o arquivo `index.html` diretamente no navegador. Nenhuma instalação necessária.

### GitHub Pages

1. Faça o upload do arquivo como `index.html` na raiz do repositório
2. Acesse **Settings → Pages**
3. Em *Source*, selecione a branch `main` e a pasta `/ (root)`
4. Clique em **Save** — o jogo estará disponível em `https://<seu-usuario>.github.io/<repositorio>/`

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Layout, animações e tema visual |
| JavaScript (ES6+) | Lógica do jogo, geração de questões e interatividade |
| Google Fonts | Fontes *Fredoka One* e *Nunito* |

## 📁 Estrutura do projeto

```
/
└── index.html   # Jogo completo (HTML + CSS + JS em um único arquivo)
```

## 📸 Prévia

> Tema escuro com estrelas, operação em destaque com fonte grande, botões coloridos organizados em grade e feedback animado a cada resposta.

## 📄 Licença

Distribuído sob a licença MIT. Livre para usar, modificar e compartilhar.
