# ✈️ Flappy Plane

Um jogo arcade inspirado em *Flappy Bird*, no qual você controla um pequeno avião e precisa desviar de obstáculos para alcançar a maior pontuação possível!

## 🎮 Sobre o jogo

**Flappy Plane** é um jogo desenvolvido em HTML, CSS e JavaScript, utilizando o elemento Canvas para renderizar os gráficos e a Web Audio API para gerar músicas e efeitos sonoros.

O objetivo é controlar o avião, evitando colidir com os obstáculos e com o chão. A cada obstáculo ultrapassado, você ganha um ponto. Tente superar seu próprio recorde!

## 🕹️ Como jogar

- Dê impulsos para manter o avião no ar.
- Desvie dos obstáculos que aparecem pelo caminho.
- Atravesse as aberturas sem colidir.
- Acumule pontos e tente alcançar seu recorde.

## 🎯 Controles

| Ação | Controle |
|---|---|
| Dar impulso | Espaço |
| Dar impulso | Seta para cima |
| Dar impulso | Clique do mouse |
| Dar impulso | Toque na tela |
| Pausar / Continuar | P |
| Ativar / Desativar música | M |
| Ativar / Desativar efeitos sonoros | S |

Também é possível controlar os sons pelos ícones no canto superior direito da tela.

## ✨ Funcionalidades

- Sistema de pontuação.
- Recorde salvo no navegador.
- Diferentes tipos de obstáculos.
- Obstáculos com movimentação.
- Física de voo com gravidade e impulsos.
- Detecção de colisões.
- Música gerada proceduralmente.
- Efeitos sonoros gerados em tempo real.
- Controles para música e efeitos sonoros.
- Sistema de pausa automática ao perder o foco da janela.
- Layout responsivo para diferentes tamanhos de tela.
- Compatibilidade com controles por toque.

## 🧱 Tecnologias utilizadas

- **HTML5:** estrutura do jogo.
- **CSS3:** estilização e adaptação da tela.
- **JavaScript:** lógica, física, pontuação e movimentação.
- **Canvas API:** renderização dos elementos gráficos.
- **Web Audio API:** geração de música e efeitos sonoros.
- **LocalStorage:** armazenamento do recorde e das preferências de áudio.

## 🚀 Como executar

O jogo não necessita de instalação de dependências ou configuração de servidor.

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno.
4. Clique, toque na tela ou pressione **ESPAÇO** para começar.

## 📁 Estrutura do projeto

```text
Flappy-Plane/
│
└── index.html
```

Todo o jogo está implementado em um único arquivo HTML, incluindo estilos, lógica e áudio.

## 💾 Armazenamento

O jogo utiliza o LocalStorage do navegador para salvar:

- Melhor pontuação (`flappyPlaneBest`).
- Preferência de efeitos sonoros (`flappyPlaneSfxMuted`).
- Preferência de música (`flappyPlaneMusicMuted`).

Os dados permanecem salvos no navegador utilizado.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

**Divirta-se jogando Flappy Plane! ✈️**
