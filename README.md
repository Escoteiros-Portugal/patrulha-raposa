# Patrulha Raposa · A Grande Jornada

Protótipo de um jogo de plataformas cooperativo (1 a 5 jogadores) sobre uma patrulha de escoteiros.
Cada escoteiro tem uma especialidade (bordão, nós, fogo, tenda, primeiros socorros) e os que não têm
jogador são controlados pelo computador e seguem a patrulha.

**Jogar:** https://escoteiros-portugal.github.io/patrulha-raposa/

## Controlos
| | Teclado 1 | Teclado 2 | Comando |
|---|---|---|---|
| Andar | A / D | ← / → | Analógico |
| Saltar (e entrar no jogo) | Espaço / W | ↑ | A |
| Agachar | S | ↓ | ↓ |
| Tarefa | E | Enter / L | X / B |
| Trocar de escoteiro | Q | K | Y |
| Chamar o especialista | F | J | LB / RB |
| Pausa | Esc / P | ⌫ | Start |

## Estrutura
- `index.html`: o jogo inteiro (HTML + canvas + JavaScript, sem dependências nem build).
- `assets/`: ilustrações opcionais em PNG. Cada imagem tem de estar listada em `assets/manifest.json`;
  as que faltam são desenhadas com gráficos provisórios.
- `DESIGN.md`: conceito do jogo, mecânicas e a lista de imagens (nomes e tamanhos).

Os nomes e as cores dos escoteiros estão na lista `SCOUTS`, no início do script em `index.html`.

## Correr localmente
```
python3 -m http.server
```
e abrir http://localhost:8000 (abrir o ficheiro diretamente não carrega as imagens de `assets/`).
