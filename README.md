# EXPA06 — Aplicação dos Princípios de Animação: Notification Bell

**Disciplina:** Programação e Sistemas de Informação (PSI) — Módulo 17
**Exercício Prático:** 06
**Código:** `1I-PSI-M17-14785-EXPA06`
**Docente:** Pedro Paiva
**Data:** 09.06.2026
**Turma:** 1.º I — N.º 14785
**Ano Letivo:** 2025/2026

Microinteração animada para interface digital, desenvolvida em Figma e exportada em formato Lottie. Opção escolhida: Opção B — Notification Bell.

---

## Ficheiros

| Ficheiro | Descrição |
|---|---|
| `icons8-notification-bell.gif` | GIF de demonstração da animação |
| `notification.png` | Frame estático do estado final |
| `icons8-notification-bell-badges/icons8-notification-bell-48.png` | Asset base do ícone (48px) |
| `icons8-notification-bell-badges/icons8-notification-bell-96.png` | Asset base do ícone (96px) |
| `EXP.A06-1I-PSI-M17-FERRAMENTASANIMACAOGRAFICA-2025.2026.pdf` | Enunciado oficial |
| `README.md` | Este ficheiro |

Nota: a exportação Lottie JSON foi entregue ao docente separadamente.

---

## Enunciado

Criar uma microinteração original para uma aplicação mobile ou web, demonstrando a aplicação consciente dos princípios fundamentais da animação gráfica.

Opções disponíveis no enunciado:

| Opção | Descrição |
|---|---|
| A | Like Button — botão com alteração de estado |
| B | Notification Bell — ícone com feedback visual (opção escolhida) |
| C | Download Button — animação de progresso e confirmação |
| D | Favorite Icon — animação de ativação |

---

## Descrição da Animação

A animação simula o comportamento do ícone de sino ao receber uma nova notificação. Parte de um estado de repouso, executa uma sequência de movimentos que comunica a chegada de uma notificação, e retorna ao repouso em ciclo contínuo.

```
Estado inicial — Anticipation — Ação principal — Follow Through — Repouso
(sino estático)  (compressão)  (balanço + badge) (estabilização)  (loop)
```

---

## Princípios de Animação Aplicados

| Princípio | Descrição | Aplicação na animação |
|---|---|---|
| Timing | Controlo da duração dos movimentos | Duração total entre 2 e 3 s — batida no pico cerca de 0,1 s |
| Easing | Aceleração e desaceleração adequadas | ease-in-out na rotação — ease-out na estabilização |
| Anticipation | Movimento preparatório antes da ação | Leve inclinação do sino antes do balanço |
| Follow Through | Continuação após a ação principal | Oscilações decrescentes após o balanço máximo |
| Squash and Stretch | Deformação controlada para dinamismo | Escala ligeira no pico do balanço (aprox. 105%) |
| Hierarchy in Motion | Sequência visual dos movimentos | Sino anima primeiro — badge aparece depois |

---

## Requisitos Técnicos Cumpridos

| Requisito | Detalhe |
|---|---|
| Duração entre 2 e 5 segundos | Cumprido |
| Mínimo de 3 keyframes | Cumprido |
| Alteração de escala | Squash and Stretch aplicado no sino |
| Alteração de rotação | Balanço do sino em torno do eixo superior |
| Easing | ease-in-out aplicado nas transições |
| Loop ou interação simulada | Loop contínuo |

---

## Keyframes Principais

| Keyframe | Tempo aprox. | Estado |
|---|---|---|
| K1 | 0,0 s | Estado inicial — sino em repouso, sem badge |
| K2 | 0,3 s | Anticipation — sino inclina levemente |
| K3 | 0,6 s | Ação máxima — balanço completo — badge surge em fade-in |
| K4 | 1,2 s | Follow Through — oscilações decrescentes |
| K5 | 2,0 s | Repouso — sino estático, badge visível |
| K6 | 2,5 s | Início do loop |

---

## Ferramentas Utilizadas

| Ferramenta | Utilização |
|---|---|
| Figma | Criação dos frames e da animação |
| Lottie | Exportação em formato JSON para web e mobile |
| icons8 | Asset base do ícone de sino |

---

## Conceitos Abordados

```
Motion Design
|
+-- Princípios de animação
|   +-- Timing e Spacing — ritmo e intervalo entre frames
|   +-- Easing — curvas de Bézier para movimentos naturais
|   +-- Anticipation — preparação percetível antes da ação
|   +-- Follow Through — dissipação de energia após o pico
|   +-- Squash and Stretch — elasticidade para transmitir massa
|
+-- Microinterações UI
    +-- Feedback visual imediato ao utilizador
    +-- Estados: repouso — ativação — confirmação — repouso
    +-- Loop funcional para demonstração
```

---

## Entrega

| Formato | Estado |
|---|---|
| GIF de demonstração | Concluído |
| Exportação Lottie JSON | Entregue ao docente |
| Assets do ícone PNG (48px / 96px) | Incluídos |
| Enunciado PDF | Incluído |
| Link Figma | A publicar |

---

## Navegação — Módulo 17

| Posição | Repositório |
|---|---|
| Anterior | [EXPA02 — Interface Music Player](https://github.com/a14785-oficina/interface-music-player) |
| Portfólio | [oficina-jpc](https://github.com/a14785-oficina/oficina-jpc) |

---

*PSI — Módulo 17 — Ferramentas de Animação Gráfica — OFICINA — 2025/2026*
