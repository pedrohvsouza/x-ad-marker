# Ad Marker for X

Extensão para Brave, Chrome e outros navegadores Chromium que identifica os posts patrocinados no X (Twitter).

Os anúncios ficam esmaecidos e em preto e branco, com um rótulo "Anúncio" discreto. Deixe o mouse parado sobre o post para vê-lo normalmente.

É só CSS: não executa JavaScript, não coleta dados e não faz requisições.

![Feed sem e com a extensão](store/screenshot.png)

## Instalação manual

1. Baixe ou clone este repositório.
2. Abra `brave://extensions` ou `chrome://extensions` e ative o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e escolha a pasta do projeto.

## Como detecta um anúncio

Basta um destes sinais:

- o rótulo de anúncio do próprio X, que muitas vezes não aparece;
- um link com `twclid`, o código de clique em anúncios do X;
- um post com autor, mas sem data: o X mostra a data nos posts normais e a omite nos anúncios.

O X pode mudar a página a qualquer momento e quebrar a detecção.

## Gerar o pacote para a loja

```sh
mkdir -p dist && zip -r dist/ad-marker-for-x.zip manifest.json style.css icons
```

## Privacidade

Veja [PRIVACY.md](PRIVACY.md).

Projeto independente, sem vínculo com a X Corp.
