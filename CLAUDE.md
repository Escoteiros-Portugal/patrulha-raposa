# Regras do projeto

## Ortografia: "escoteiro", sempre com O
- Escreve SEMPRE **escoteiro**, **escoteira**, **escoteiros**, **escotismo**, **escotista**, com O.
- NUNCA escrevas estas palavras com U ("escuteiro", "escutismo", "escutista"), em lado nenhum:
  texto do jogo, código, comentários, nomes de ficheiros, mensagens de commit, documentação ou respostas.
- Mantém as maiúsculas: Escoteiro, ESCOTEIROS.
- Isto não se aplica ao verbo "escutar" (ouvir), que não muda.
- Antes de cada commit, confirma que não ficou nenhuma ocorrência:
  `grep -rniE 'escuteir|escutism|escutist' --exclude-dir=.git .` não pode mostrar nada.
