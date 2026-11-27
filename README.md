# 🐠 Peixito Aquarium

![Versão](https://img.shields.io/badge/versão-1.7-168aad)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![Níveis](https://img.shields.io/badge/níveis-50-2a9d8f)

**Um quebra-cabeça oceânico inspirado em Tetris e Dr. Mario.**

Resgate os animais marinhos, combine blocos coloridos e supere 50 desafios em um aquário animado, acompanhado de uma trilha sonora calma e divertida.

## 🎮 Jogue online

**[Jogar Peixito Aquarium](https://braisvilela.github.io/PeixitoAquarium/)**

[Repositório no GitHub](https://github.com/braisvilela/PeixitoAquarium)

## 🌊 Como jogar

- Mova e rotacione as peças monocromáticas que caem no aquário.
- Combine quatro ou mais quadrados da mesma cor em uma linha ou coluna.
- Resgate todos os animais identificados por emojis para avançar.
- Utilize a reserva de peças e os poderes especiais para facilitar as combinações.
- Evite preencher o aquário até o topo.

As peças novas utilizam as cores das espécies que ainda precisam ser resgatadas. Os animais iniciais ficam fixos até serem eliminados.

## 🐚 Animais e cores

| Animal | Cor |
|---|---|
| 🦀 Caranguejo | Vermelho |
| 🐟 Peixe | Azul |
| 🐢 Tartaruga | Verde |
| 🐠 Peixe tropical | Amarelo |
| 🐙 Polvo | Preto |
| 🐚 Concha | Branco |

## ⌨️ Controles

| Tecla | Ação |
|---|---|
| A / ← | Mover para esquerda |
| D / → | Mover para direita |
| W / ↑ | Rotacionar |
| S / ↓ | Acelerar queda |
| Espaço | Queda instantânea |
| C | Reservar peça |
| P | Ativar poder |
| Esc | Pausar |

Também há botões na tela para jogar em dispositivos móveis.

## 🫧 Poderes especiais

A cada 12 peças, um poder pode ficar disponível.

- **🌊 Limpar espécie:** remove os blocos da cor mais presente entre os animais restantes.
- **🫧 União de cores:** elimina blocos de duas cores vizinhas.

## 🏆 Campanha

São 50 níveis com configurações determinísticas, iguais para todos os jogadores. A dificuldade aumenta com a quantidade de animais, a variedade de cores e a velocidade de queda. Ao concluir a campanha, uma tela de vitória permite começar novamente.

## ✨ Recursos

- Aquário de 12 × 18 quadrados.
- Blocos semitransparentes e emojis destacados nos animais iniciais.
- Próxima peça, reserva e indicação de queda.
- Combos, pontuação e recorde salvo localmente.
- Algas, corais, areia, peixes decorativos e bolhas animadas.
- Música procedural original e controle de volume de 0% a 100%.
- Efeitos sonoros de quebra e vitória, partículas e animações comemorativas.
- Interface adaptável a computadores e celulares.

## 🛠️ Tecnologias

HTML5, CSS3, JavaScript, Canvas 2D, Web Audio API e localStorage. O jogo funciona em um único arquivo `index.html`, sem bibliotecas, sprites ou arquivos de áudio externos.

## 🚀 Executar localmente

```bash
git clone https://github.com/braisvilela/PeixitoAquarium.git
cd PeixitoAquarium
```

Abra o arquivo `index.html` em um navegador moderno. Não é necessário instalar dependências.

## 🌐 Publicação no GitHub Pages

No repositório, acesse **Settings → Pages → Build and deployment**. Escolha **Deploy from a branch**, selecione a branch que contém o `index.html` (por exemplo, `main`) e a pasta `/ (root)`. Salve e aguarde a publicação.

## 💙 Sobre o projeto

Peixito Aquarium faz parte da família de jogos Peixito, explorando o universo marinho com mecânicas acessíveis, visuais coloridos e diversão casual.

---

🐠 **Boa sorte nos 50 desafios oceânicos!**
