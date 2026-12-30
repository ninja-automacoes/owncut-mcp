<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="marca/assinatura-fundo-escuro.svg">
    <img src="marca/assinatura-fundo-claro.svg" alt="Owncut" width="260">
  </picture>
  <h1>MCP de edição de vídeo pro Claude e pro ChatGPT</h1>
  <p><strong>Você manda a gravação, pede a edição na conversa e recebe o vídeo pronto pra postar.</strong><br>O Owncut corta as pausas, põe a legenda, cria as cenas e coloca o som, no seu computador.</p>
  <p>Criado por <a href="https://www.youtube.com/@ninja.automacoes"><strong>Matheus Pessoa, o Ninja das Automações</strong></a></p>
  <p>
    <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Funciona no Claude Code">
    <img src="https://img.shields.io/badge/Codex-412991?style=flat-square" alt="Funciona no Codex">
    <img src="https://img.shields.io/badge/macOS-555555?style=flat-square&logo=apple&logoColor=white" alt="Mac">
    <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square" alt="Windows">
    <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  </p>
  <p><a href="https://getowncut.com/pt?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=owncut-mcp"><img src="https://img.shields.io/badge/Conhecer%20o%20Owncut-0640FB?style=for-the-badge" alt="Conhecer o Owncut" height="38"></a></p>
  <p><a href="#como-funciona">Como funciona</a> · <a href="#os-formatos">Formatos</a> · <a href="#como-instalar">Instalar</a> · <a href="#pedidos-prontos">Pedidos prontos</a> · <a href="#dúvidas">Dúvidas</a> · <a href="https://getowncut.com/pt/docs/">Documentação</a> · <a href="https://getowncut.com/en">English</a></p>
</div>

<p align="center"><img src="imagens/antes-e-depois.webp" alt="Gravações em preto e branco passam por uma linha vermelha e viram vídeos editados, com cor, legenda e efeitos" width="100%"></p>

## Como funciona

1. **Mande a gravação.** Arraste o vídeo pra conversa e escreva `edita esse vídeo pra Reel em tela dividida`.
2. **O agente lê a sua fala.** O Owncut transcreve o vídeo e corta as pausas. O Claude ou o ChatGPT desenha as cenas a partir do que você disse.
3. **Aprove as cenas.** Você recebe o link de uma página com todas. Aprove, reprove ou escreva o que mudar, clique em "Copiar revisão" e cole na conversa.
4. **Receba o vídeo.** O Owncut monta o `video-final.mp4`. A sua gravação original não muda.

<p align="center"><img src="imagens/gravacao-e-edicao.webp" alt="À esquerda, a gravação. À direita, o mesmo trecho editado em tela dividida, com título, cena animada e legenda" width="560"><br><sub>A gravação e o mesmo trecho editado pelo Owncut.</sub></p>

## Os formatos

<table>
  <tr>
    <td align="center" width="50%"><img src="imagens/dividida.webp" alt="Reel em tela dividida: a cena em cima e a pessoa embaixo" height="380"><br><strong>Reel em tela dividida</strong><br>A cena em cima, você embaixo.</td>
    <td align="center" width="50%"><img src="imagens/cheia.webp" alt="Reel em tela cheia: efeitos em volta da pessoa" height="380"><br><strong>Reel em tela cheia</strong><br>Você na tela, com legenda e efeitos em volta.</td>
  </tr>
  <tr>
    <td align="center"><img src="imagens/yt-rosto.webp" alt="Vídeo deitado de YouTube com a pessoa falando e tarjas na tela" width="400"><br><strong>YouTube com você</strong><br>Telas e tarjas onde ajudam, com capítulos e legenda em arquivo.</td>
    <td align="center"><img src="imagens/yt-sem.webp" alt="Vídeo deitado de YouTube todo desenhado, sem ninguém na tela" width="400"><br><strong>YouTube só com a sua voz</strong><br>Mande a narração, e a tela inteira é desenhada.</td>
  </tr>
</table>

Tem um vídeo que você gosta? Mande junto e peça [no estilo dele](https://getowncut.com/pt/docs/estilo-de-referencia/).

## Como instalar

Cole a frase do seu sistema no Claude Code ou no Codex. O agente instala, e no fim você entra com o e-mail da compra.

**Mac e Linux**

```text
Instale o Owncut: curl -fsSL https://getowncut.com/instalar.sh | sh
```

**Windows**

```text
Instale o Owncut: powershell -ExecutionPolicy ByPass -c "irm https://getowncut.com/instalar.ps1 | iex"
```

Quer ler o script antes? [Mac e Linux](https://getowncut.com/instalar.sh) · [Windows](https://getowncut.com/instalar.ps1).

| Você precisa de | |
|---|---|
| **Computador** | Mac com chip Apple e macOS 15 ou mais novo, Windows 10 ou 11 de 64 bits, ou Ubuntu 22.04 ou mais novo de 64 bits |
| **Claude ou ChatGPT** | Claude Pro, ChatGPT Plus ou um plano acima, pago à parte |
| **Licença do Owncut** | Vitalícia: você paga uma vez, com 7 dias de garantia. [Veja o preço no site](https://getowncut.com/pt?utm_source=github&utm_medium=readme&utm_campaign=owncut-mcp) |

Os detalhes e o tamanho do download estão em [prepare o computador](https://getowncut.com/pt/docs/antes-de-comecar/).

## Pedidos prontos

Arraste o vídeo pra conversa e cole um destes:

```text
edita esse vídeo pra Reel em tela cheia, com efeitos em cima de mim
```

```text
edita esse vídeo pra Reel em tela dividida e abre com o título "SEU TÍTULO"
```

```text
edita a minha gravação no estilo deste outro vídeo
```

[Veja todos os pedidos](https://getowncut.com/pt/docs/pedidos-prontos/).

## Quem faz o quê

| Quem | O que faz |
|---|---|
| **Você** | Grava, diz o formato e aprova as cenas |
| **Claude ou ChatGPT** | Lê a sua fala, escolhe o que aparece e desenha as cenas |
| **Owncut, no seu computador** | Transcreve, corta as pausas, põe legenda e som e monta o vídeo |
| **Nossos servidores** | Conferem a sua conta e entregam as atualizações |

## Dúvidas

**Preciso saber editar?** Não. Você diz o que quer e confere as cenas antes de montar.

**Quantos vídeos dá pra fazer?** O Owncut não põe limite. Cada vídeo gasta um pouco do uso do seu plano do Claude ou do ChatGPT.

**Funciona no celular?** Você grava no celular e edita no computador.

**Meu vídeo vai pra internet?** Ele não vai para os nossos servidores. O Claude ou o ChatGPT recebe o texto da fala e alguns quadros. Registramos os passos do uso, como instalação, erros e vídeos prontos. A lista está em [vídeos e dados](https://getowncut.com/pt/docs/videos-e-dados/).

**É seguro instalar?** No Mac e no Windows, ele não pede senha de administrador. No Linux, pode pedir uma vez, pra instalar peças do sistema. Pra tirar é [um comando](https://getowncut.com/pt/docs/remover/), e nenhum vídeo é apagado. Achou uma falha? Veja [SECURITY.md](SECURITY.md).

**O código é aberto?** Não. Aqui ficam a apresentação e as instruções de instalação.

## Documentação

- [Primeiro vídeo](https://getowncut.com/pt/docs/primeiro-video/): do arquivo gravado ao vídeo pronto
- [Referência do MCP](https://getowncut.com/pt/docs/referencia/): cada ferramenta e cada efeito
- [Deu erro](https://getowncut.com/pt/docs/deu-erro/): a mensagem que apareceu e o que fazer
- [Guias](https://getowncut.com/pt/docs/guias/): edição de vídeo com o Claude e com o ChatGPT

## Onde conferir

- **Registro oficial de MCP:** [com.getowncut/owncut](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.getowncut/owncut), com o domínio getowncut.com confirmado
- **Glama:** [ficha do Owncut](https://glama.ai/mcp/servers/ninja-automacoes/owncut-mcp)
- **Instalador:** dá pra ler o script inteiro, no [Mac e Linux](https://getowncut.com/instalar.sh) ou no [Windows](https://getowncut.com/instalar.ps1). Ele só instala se a assinatura e a soma do pacote baterem
- **Conexão do site:** nota A+ no [teste da SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=getowncut.com), em 29/12/2026. Ela avalia só a conexão, e não o programa

## Quem faz

O Owncut é do **Matheus Pessoa, o Ninja das Automações**, do [YouTube](https://www.youtube.com/@ninja.automacoes) e do [Instagram](https://www.instagram.com/ninja.automacoes/). Suporte: suporte@getowncut.com.

Ranking semanal de agentes de IA: [ViralAgent.si](https://viralagent.si/).

<sub>Sem ligação com a Anthropic nem com a OpenAI. Há vídeos e imagens feitos com IA. Uso do programa: <a href="https://getowncut.com/pt/termos">termos</a>.</sub>
