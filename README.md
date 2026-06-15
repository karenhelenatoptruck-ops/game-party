🎉 Jogos de Festa - Site de Jogos para Adultos

Um site interativo com vários jogos de festa para adultos com temática picante, desenvolvido com HTML, CSS e JavaScript puro.

## 🎮 Funcionalidades

### Jogos Disponíveis

1. **🤥 Verdade ou Desafio**
   - Escolha entre responder uma verdade picante ou aceitar um desafio atrevido
   - Perguntas e desafios completamente customizáveis
   - Sistema de rotação automática

2. **🍷 Eu Nunca**
   - Descubra os segredos dos outros jogadores
   - Perguntas provocantes em tema único
   - Modo compartilhado entre jogadores

3. **💌 Desafios Secretos**
   - Escreva mensagens picantes sem saber para quem
   - Instrções dinâmicas para inspiração
   - Leia as mensagens recebidas dos outros jogadores
   - Identidades anônimas mantidas

### 🔐 Painel Admin (Karen)

Somente Karen pode acessar o painel de administração onde pode:

- ✏️ Adicionar novas verdades para o jogo "Verdade ou Desafio"
- ✏️ Adicionar novos desafios
- ✏️ Adicionar perguntas para "Eu Nunca"
- ✏️ Adicionar instruções para "Desafios Secretos"
- 🗑️ Remover itens existentes
- 💾 Salvar alterações que são sincronizadas automaticamente para os outros jogadores

### 👥 Jogadores

O site tem 3 jogadores pré-definidos:
- 👑 **Karen** (Admin)
- 🎭 **Miguel**
- 🌟 **Bia**

## 🚀 Como Usar

### Instalação

1. Clone ou baixe os arquivos do repositório
2. Abra o arquivo `index.html` no navegador
3. Pronto! O site está funcionando localmente

### Jogabilidade

1. **Página Inicial**: Escolha um dos 3 jogos disponíveis
2. **Seleção de Jogador**: Escolha qual jogador você é
3. **Jogar**: Siga as instruções do jogo específico
4. **Admin** (apenas Karen): Clique no botão 🔐 Admin na página inicial para gerenciar conteúdo

## 💾 Armazenamento de Dados

O site usa **localStorage** do navegador para:
- Armazenar dados do jogo
- Sincronizar mudanças entre abas abertas
- Manter histórico de mensagens nos Desafios Secretos

**Nota**: Os dados são perdidos se você limpar o cache do navegador.

## 📁 Estrutura dos Arquivos

```
game-party/
├── index.html              # Página inicial com seleção de jogos
├── game-selection.html     # Página de seleção de jogadores
├── verdade-desafio.html    # Jogo Verdade ou Desafio
├── eu-nunca.html           # Jogo Eu Nunca
├── desafios-secretos.html  # Jogo de Desafios Secretos
├── admin.html              # Painel de administração
├── styles.css              # Estilos CSS
├── script.js               # Lógica JavaScript
├── data.json               # Dados iniciais dos jogos
└── README.md               # Este arquivo
```

## 🎨 Design

- Interface responsiva e moderna
- Gradientes coloridos e visuais atraentes
- Emojis para facilitar navegação
- Animações suaves
- Otimizado para mobile e desktop

## 🔄 Sincronização

Quando Karen (admin) faz alterações:
1. As mudanças são salvas no localStorage
2. Outras abas abertas recebem notificação de atualização
3. Os outros jogadores veem as mudanças na próxima ação no jogo

## 🔒 Segurança

⚠️ **Nota Importante**: Este é um projeto local para diversão entre amigos.
- As identidades nos Desafios Secretos são anônimas no navegador
- Não há criptografia de dados
- Tudo é armazenado localmente no dispositivo

## 🛠️ Personalizando o Jogo

### Editar Dados Iniciais

Abra o arquivo `data.json` e modifique as seções:
- `verdade-desafio.verdades` - Verdades do jogo
- `verdade-desafio.desafios` - Desafios do jogo
- `eu-nunca` - Perguntas "Eu Nunca"
- `desafios-secretos.instrucoes` - Instruções para escrever mensagens

### Adicionar Novos Jogadores

Para adicionar novos jogadores, modifique:
1. `game-selection.html` - Adicione um novo card de jogador
2. `script.js` - Modifique o array `PLAYERS`
3. `data.json` - Adicione entrada nas mensagens secretas

## 📝 Exemplo de Uso

1. **Iniciar Verdade ou Desafio**:
   - Home → Verdade ou Desafio → Selecionar Jogador → Escolher Verdade ou Desafio

2. **Usar Desafios Secretos**:
   - Home → Desafios Secretos → Selecionar Jogador → Escrever Mensagem → Ler Mensagens Recebidas

3. **Gerenciar Conteúdo** (Karen):
   - Home → 🔐 Admin → Selecionar Aba → Adicionar/Remover Itens → Salvar

## 🎯 Próximas Melhorias Possíveis

- [ ] Sistema de pontuação
- [ ] Histórico de rodadas
- [ ] Temas customizáveis
- [ ] Exportar/Importar dados
- [ ] Suporte a mais jogadores
- [ ] Modo multiplayer online
- [ ] Modo escuro/claro

## 📄 Licença

Projeto criado para diversão entre amigos. Sinta-se livre para modificar e usar!

---

**Desenvolvido com ❤️ para diversão garantida! 🎉**
