# Última Aula — RPG colegial de apocalipse zumbi

Site estático completo para jogar RPG de mesa pelo celular ou PC, inspirado no clima de escola em colapso zumbi, mas com sistema e mundo originais.

## O que tem

- Criação e edição de personagens.
- Arquétipos com bônus automáticos.
- Atributos, status e 20 perícias.
- Rolador de dados com animação.
- Inventário por personagem.
- Catálogo com exatamente 250 itens jogáveis.
- Ferramentas do mestre: evento, loot, infectado, local e missão rápida.
- Relógio de Horda e Energia.
- Backup/exportação em JSON.
- Funciona em celular e PC.
- Não precisa de servidor, banco de dados ou instalação.

## Como abrir

1. Baixe os arquivos.
2. Abra `index.html` no navegador.
3. Ou no VS Code, use a extensão **Live Server** e clique em **Go Live**.

## Como publicar no GitHub Pages

1. Suba estes arquivos para um repositório.
2. No GitHub, vá em **Settings > Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/root` se o site estiver na raiz, ou `/docs` se você mover para docs.

## Arquivos

- `index.html`: estrutura do app.
- `style.css`: visual responsivo escuro/neon.
- `app.js`: sistema, dados, catálogo, fichas e rolagens.

## Sistema base

Teste padrão: `1d20 + atributo + perícia` contra uma ND.

NDs sugeridas:

- 8: fácil
- 12: normal
- 16: difícil
- 20: insano
- 24: quase impossível

Contaminação chega a 3 pontos e vira missão urgente para o grupo.


## Atualização desta versão

- Agora dá para alterar PV, Stress e Contaminação diretamente no Painel usando botões +/-.
- Adicionado botão **Salvar personagem** na aba Personagem.
- Adicionado upload de foto na ficha do personagem, salvo junto no navegador.
- Adicionado o arquétipo **Químico do laboratório**.
- Catálogo expandido de 150 para 250 itens.
