# 3Negros &amp; 1Colono

Página de divulgação do grupo de WhatsApp **3Negros &amp; 1Colono** — Edmilson, Vanilson, Adolfo e Alessandro.

**No ar:** https://3negros-1colono.vercel.app

Identidade visual brutalista em preto e branco: letreiro rolando no topo, título gigante com bloco invertido, botões de sombra dura, faixa de números com borda rasgada, janelas invertidas (A resenha, As regras, O aviso) e uma onda de voz que reage ao ponteiro.

## Stack

- Um único `index.html` autocontido (HTML + CSS + JS inline, sem build e sem dependências).
- Fontes do Google Fonts: Archivo (variável), Instrument Serif (itálico) e Space Mono.
- Canvas 2D para a onda de voz; `prefers-reduced-motion` respeitado; funciona sem JavaScript (conteúdo visível, animações em CSS).
- Deploy na Vercel conectado a este repositório (push na `main` publica em produção).

## Rodar localmente

```bash
python -m http.server 8137
# abra http://127.0.0.1:8137/
```

Ou simplesmente abra `index.html` no navegador.

## Configurar o convite

No script de `index.html`, preencha:

```js
var GROUP_INVITE_URL = 'https://chat.whatsapp.com/...';
```

Todos os botões de convite (`[data-join]`) passam a apontar para esse link. Enquanto estiver vazio, eles abrem o WhatsApp com a mensagem “Salve! Quero entrar no grupo 3Negros & 1Colono. Quem me puxa?”.

## Estrutura

```
index.html            página completa (estilos, marcação e script)
shots/desktop.png     captura em 1440×900
shots/mobile.png      captura em 390×844
shots/desktop-early.png  captura durante a entrada
```

## Aviso

Deboche pesado. Respeito intacto. O grupo é sobre amizade e resenha entre amigos — nada na página é convite a preconceito, intimidação ou humilhação de verdade.
