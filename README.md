<picture>
  <source media="(prefers-color-scheme: dark)" srcset="marca/assinatura-fundo-escuro.svg">
  <img src="marca/assinatura-fundo-claro.svg" alt="Owncut" width="280">
</picture>

# Owncut

O Owncut é um MCP que edita vídeo no seu computador, pelo Claude Code ou pelo Codex. Você grava falando, manda o arquivo e pede a edição na conversa. O vídeo volta sem as pausas, com cenas animadas e efeitos de som. No Reel, também com legenda.

Site: [getowncut.com](https://getowncut.com/pt) · [Documentação](https://getowncut.com/pt/docs/)

## O que ele faz

- Transcreve a fala no seu computador e corta as pausas.
- Cria cenas animadas a partir do que você disse.
- Mostra uma imagem com as cenas numeradas. Você aprova ou pede mudança antes de o vídeo ser montado.
- Faz Reel em pé e vídeo deitado de YouTube.
- Entrega um `video-final.mp4`. O seu arquivo original não muda.

## O que você precisa

- Mac com chip Apple e macOS 15 ou mais novo, Windows 10 ou 11 de 64 bits, ou Ubuntu 22.04 ou mais novo de 64 bits.
- Claude Code ou Codex, com a assinatura do Claude ou do ChatGPT, paga à parte.
- Uma licença do Owncut. Ele é pago: veja em [getowncut.com](https://getowncut.com/pt?utm_source=github&utm_medium=readme&utm_campaign=owncut-mcp).

O que cada computador precisa ter e quanto baixa: [prepare o computador](https://getowncut.com/pt/docs/antes-de-comecar/).

## Como instalar

Cole a frase do seu sistema no Claude Code ou no Codex.

Mac e Linux:

```
Instale o Owncut: curl -fsSL https://getowncut.com/instalar.sh | sh
```

Windows:

```
Instale o Owncut: powershell -ExecutionPolicy ByPass -c "irm https://getowncut.com/instalar.ps1 | iex"
```

Leia o script antes de rodar: [Mac e Linux](https://getowncut.com/instalar.sh) · [Windows](https://getowncut.com/instalar.ps1).

## O que sai do seu computador

Nós não recebemos o seu vídeo, o áudio nem o texto da sua fala. O Claude ou o ChatGPT que você usa recebe o texto da fala, alguns quadros do vídeo e imagens das cenas, na sua conta. Registramos os passos do uso, como instalação, erros e vídeos prontos. A lista está em [vídeos e dados](https://getowncut.com/pt/docs/videos-e-dados/).

Pra relatar uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Este repositório

Aqui ficam a apresentação e as instruções de instalação. O código do Owncut não é aberto. Dúvidas e problemas: suporte@getowncut.com.

Owncut não é afiliado à Anthropic nem à OpenAI.
