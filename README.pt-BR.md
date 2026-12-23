# Ad Marker for X (Twitter)

[English](README.md) | **Português**

Extensão de navegador que mostra quais posts do X (Twitter) são anúncios. Funciona no Brave, Chrome, Edge e outros navegadores Chromium.

O X deixou os posts patrocinados quase iguais aos normais, e o rótulo "Anúncio" muitas vezes nem aparece. Esta extensão esmaece os posts patrocinados, deixa-os em preto e branco e coloca um rótulo "Anúncio" discreto, para você pular o anúncio sem que ele chame sua atenção. Deixe o mouse parado sobre ele para vê-lo normalmente.

Ela não bloqueia nem remove anúncios. É só CSS: não executa JavaScript, não coleta dados e não faz requisições.

![Feed do X sem e com a extensão: o post patrocinado fica esmaecido e com rótulo](screenshot.png)

## Instalação

1. Baixe `ad-marker-for-x.zip` na [versão mais recente](https://github.com/pedrohvsouza/x-ad-marker/releases/latest) e descompacte.
2. Abra `brave://extensions`, `chrome://extensions` ou `edge://extensions` e ative o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e escolha a pasta descompactada. Não apague a pasta: o navegador carrega a extensão a partir dela.
4. Recarregue as abas do X que já estavam abertas.

Requer Chromium 120 ou mais recente. Ela não se atualiza sozinha: para atualizar, substitua os arquivos da pasta e clique em recarregar na página de extensões.

## Como detecta um post patrocinado

Basta um destes sinais:

- o rótulo de anúncio do próprio X, quando existe;
- um link com `twclid`, o código de clique que o X coloca nos links de anúncios;
- um post com autor, mas sem data: o X mostra a data nos posts normais e a omite nos anúncios.

O X pode mudar a página a qualquer momento e quebrar a detecção. Se um anúncio passar sem marca, ou um post normal for marcado, [abra uma issue](https://github.com/pedrohvsouza/x-ad-marker/issues).

Ela não marca trends patrocinadas, contas patrocinadas em "Quem seguir" nem parcerias pagas declaradas por criadores.

## Personalizar

Mude `opacity: 0.35` no `style.css`: quanto menor o número, mais apagado o anúncio.

## Privacidade

Nenhum dado é coletado. Veja [PRIVACY.md](PRIVACY.md).

Projeto independente, sem vínculo com a X Corp.
