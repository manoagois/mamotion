<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Mamotion" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

# Mamotion

**Motion de marca desenhado em código.**

[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-0F7B5F)](LICENSE)
![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Claude%20Code-0B1412)
![Saída](https://img.shields.io/badge/sa%C3%ADda-MP4%2016%3A9%20%C2%B7%209%3A16-3DDC97)

A skill que eu uso para fazer motion de marca com o Claude Code, sem gerar vídeo por IA.

Você traz uma referência e uma ideia. O Claude desenha cada tela em HTML e CSS, anima com uma função do tempo e entrega MP4. Antes de animar qualquer coisa, ele monta um storyboard cartela por cartela, e você refina até aprovar.

O design das telas deixa o motion bonito. A dinâmica (como uma tela vira a outra, como a câmera mergulha, como as letras entram) é o que faz alguém lembrar dele. A skill trabalha as duas coisas.

<p align="center"><img src="assets/demoreel.gif" alt="Demo reel: stories de Natal da Officina e de Natal e Ano Novo da Livetek" width="100%"></p>

<p align="center"><sub>Stories animados que fiz em código com o Claude Code para a Officina e a Livetek. Em vídeo: <a href="assets/demoreel.mp4">demoreel.mp4</a>. As quatro cenas de exemplo da skill, com a marca fictícia Atlas PRO: <a href="assets/exemplo.mp4">exemplo.mp4</a>.</sub></p>

## Instalação (30 segundos)

<details open>
<summary><strong>Claude Code</strong> (plugin)</summary>

```text
/plugin marketplace add manoagois/mamotion
/plugin install mamotion@mamotion
```

</details>

<details>
<summary><strong>Claude Code</strong> (copiando a pasta)</summary>

```bash
git clone https://github.com/manoagois/mamotion.git
ln -s "$PWD/mamotion/skills/mamotion" ~/.claude/skills/mamotion
```

No Windows, copie `skills/mamotion` para `%USERPROFILE%\.claude\skills\`.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
git clone https://github.com/manoagois/mamotion.git
ln -s "$PWD/mamotion/skills/mamotion" ~/.codex/skills/mamotion
```

</details>

Depois abra uma conversa nova, dentro da pasta onde os vídeos devem ficar, e peça um motion. A skill entra sozinha.

Ela precisa de um terminal: no claude.ai pelo navegador não dá para renderizar.

## O que precisa ter

| O quê | Para quê | Como instalar |
| --- | --- | --- |
| **Node.js 18.17+** | roda o motor | macOS: `brew install node` · Windows: `winget install OpenJS.NodeJS.LTS` |
| **Google Chrome** (ou Chromium; no Windows, o Edge) | desenha cada quadro | macOS: `brew install --cask google-chrome` · Windows: `winget install Google.Chrome` |
| **ffmpeg** | junta os quadros em vídeo e lê a referência | macOS: `brew install ffmpeg` · Windows: `winget install Gyan.FFmpeg` · Linux: `sudo apt install ffmpeg` |
| ~5 GB livres | guarda os quadros enquanto você ajusta | — |

Não precisa instalar nada antes. Na primeira vez a skill confere a máquina, diz o que falta e mostra o comando do seu sistema. O `playwright-core` ela instala sozinha, dentro da própria pasta.

## O que você recebe

- **Um storyboard** numa página: cada cartela com o primeiro e o último quadro já desenhados com a sua marca, a ideia de movimento, as batidas com tempo ("0,3 s: o título sai do desfoque palavra a palavra") e como cada tela passa para a próxima.
- **A animação** em MP4 a 60 quadros por segundo (ou 30), em 16:9, 9:16 ou nos dois. O vertical é recomposto, nunca recortado.
- **Uma página de entrega** com os vídeos tocando, as cenas, o storyboard, a capa em PNG, um MP4 por cena se você quiser, as versões anteriores e um "Baixar tudo".
- **Rodadas de ajuste**: você fala como falaria com quem animou ("segura mais um segundinho no fim") e ele refaz só o que mudou.

## Como pedir

Diga **o que é**, **a ideia ou o texto**, **onde vai rodar** e **de onde vem o design**. Um vídeo de referência ajuda muito.

> Quero uma vinheta de 6 segundos para abrir os vídeos do meu canal. A logo está em ~/Desktop/logo.svg, as cores são preto e laranja. Gosto do ritmo deste vídeo: ~/Downloads/referencia.mp4.

> Motion de lançamento do nosso app, uns 20 segundos, para Reels. O texto é: "Seu dinheiro organizado. Sem planilha. Em um toque." Os prints estão em ~/Desktop/prints.

> Cartela final de logo animada para o fim dos nossos vídeos. Me mostra três ideias de entrada para eu escolher.

Serve como referência de design: a logo (SVG de preferência), o design system (PDF, guia, Figma), o site, um repositório com os assets ou imagens de peças da marca. Como referência de movimento: o arquivo de um vídeo de que você gosta (mp4, mov, webm ou gif).

**Dica:** com o Opus e a palavra *ultracode* no pedido, a primeira versão demora mais e já sai bem mais acertada.

## Como funciona

1. **Confere a máquina** e diz o que falta.
2. **Lê as referências de verdade**: o vídeo quadro a quadro (cortes, curvas, entrada das letras, câmera, ritmo) e o design da marca. Pergunta só o que faltar.
3. **Monta o storyboard** e abre a página para você.
4. **Você refina** quanto quiser. Ao aprovar, escolhe: 16:9, 9:16 ou os dois.
5. **Anima**, confere a fluidez quadro a quadro e abre a página de entrega.
6. **Você dá o retorno**, ele ajusta e gera uma versão nova.

## Dicas

- **Mande o arquivo** do vídeo de referência, não o link. A skill não baixa vídeo de rede social.
- **Texto pronto?** Mande. Se não tiver, ela propõe no storyboard. Número, preço, nome e depoimento ela nunca inventa.
- **Mande a fonte da marca.** Sem ela, a skill usa a mais parecida e avisa.
- **Mude no storyboard.** É muito mais rápido mudar o desenho antes de animar.

## Perguntas

**Quanto tempo leva?** O storyboard sai em minutos. O render de 30 segundos a 60 quadros por segundo leva alguns minutos, e a skill avisa antes.

**Tem som?** Não. O vídeo sai mudo, com um arquivo do tempo de cada corte e batida para quem for sonorizar.

**Quais formatos?** 16:9 e 9:16 (Reels, Stories, TikTok, Shorts). Quadrado e 4:5, não.

**Serve para qualquer marca?** Sim. A skill não tem marca dentro: segue o método e veste o seu design.

**Dá para levar para a edição?** Sim. Peça a versão em ProRes (`.mov`) e, se quiser, uma peça por cena.

## Onde ficam os arquivos

Na pasta onde você abriu o Claude Code, em `mamotion-output/motion-design/<projeto>/`:

- `storyboard/index.html`: o storyboard
- `previa.html`: a página de entrega
- `render/v1/`, `render/v2/`…: os vídeos de cada versão, a capa e o `.zip`

## Estrutura

```
.claude-plugin/              manifesto do plugin e do marketplace
skills/mamotion/
  SKILL.md                   o fluxo e as regras de gosto
  referencias/               método, storyboard, movimento, dinâmicas, técnicas, marca, formatos, qualidade, entrega
  motor/                     o motor: tempo, câmera, tipografia, transições, player
  scripts/                   checar, novo projeto, storyboard, quadros, fluidez, renderizar, prévia
  modelos/                   briefing e cenas de partida
  exemplos-de-nivel/         quatro cenas que servem de barra mínima
assets/                      imagens deste README
```

## Licença

[MIT](LICENSE). As fontes Inter dos exemplos seguem a SIL Open Font License; detalhes em [NOTICE](NOTICE).
