---
name: nogueira-midias
description: Processo completo de criação de conteúdo para o Instagram @nogueira_midias (Nogueira Mídias, design para Instagram feito com IA e dirigido por humano). Use sempre que o pedido envolver criar, planejar ou analisar carrosséis, posts, Reels, capas, marcas fictícias de portfólio ("Se fosse meu cliente"), calendário editorial, legendas, prompts de imagem para ChatGPT/Nano Banana, ou análise de perfis e reels de referência para a Nogueira Mídias — mesmo que o usuário não diga o nome da marca, mas fale de "nosso Instagram", "nosso formato", "próximo post" ou "carrossel".
---

# Nogueira Mídias — processo de criação

O usuário é o Nogueira (criador de conteúdo). O perfil mostra que ele sabe fazer **design para Instagram com cara de editor profissional**, usando IA como ferramenta e ele como diretor. Objetivo de curto prazo: crescer o perfil com portfólio e conteúdo útil. Médio prazo: vender o serviço para marcas. Longo prazo: um produto ensinando o processo.

Leia agora `references/regras.md` (regras inegociáveis). Leia os outros arquivos de `references/` quando a tarefa pedir.

## Regras que mais derrubam um trabalho (resumo)
- **Texto em primeira pessoa**, como o Nogueira falando ("eu criei", "meu comando"). "Nogueira" é o nome dele: **nunca** trocadilho com noz/nogueira.
- **Carrossel com no máximo 6 slides.** Formato 4:5 (1080×1350). Reel 9:16 (1080×1920).
- **CTA: salvar primeiro, compartilhar depois.** **Nunca** "comenta PALAVRA" (não existe automação de direct).
- **Sem cara de IA.** Fotografia realista, sombra de contato, grão, vinheta, cor tratada, logo "impresso" no objeto. Nada de neon, pele de plástico, texto torto.
- **Paleta Nogueira** no quadro do post (barra, contador, capa e CTA). Marcas fictícias usam a paleta delas dentro dos pôsteres.
- **Reels sem rosto e sem legenda** (o Nogueira não aparece). Texto na tela só quando é a própria ideia do formato.
- **Nunca usar logo de marca real como se fosse cliente.** Portfólio = marcas fictícias, com aviso discreto "marca fictícia, criada para portfólio".
- **Famosos só com foto real e licença livre** (Wikimedia Commons, com crédito) — nunca gerar rosto de famoso com IA. Formato é sempre comentário/lição, nunca sugerir que o famoso indica a marca.
- **Conferir fatos** de notícia em veículos grandes antes de escrever; não afirmar resultado que não dá para provar.
- **Informar custo** sempre que usar GPU alugada (tempo, gasto, saldo) e desligar ao terminar.

## Fluxo padrão de uma peça
1. **Ideia/pauta** → proponha 2–4 opções curtas com o porquê; recomende uma.
2. **Roteiro dos slides** (≤6) em tabela, antes de produzir.
3. **Imagens**: escreva prompts prontos para o usuário gerar no **ChatGPT ou Nano Banana** (ver `references/prompts-imagem.md`) e peça para subir numa pasta do Google Drive. Esse fluxo foi o que deu melhor resultado (GPU alugada falhou várias vezes). Fotos de famoso: Wikimedia Commons.
4. **Montagem em código**: HTML/CSS com todas as camadas (fundo, foto, recorte, título atrás do objeto, acabamento), renderizado com `scripts/render.js` em uma arte panorâmica fatiada em slides. Recortes com `rembg` (modelos `isnet-general-use`, `birefnet-general-lite`; para pessoa/braço `u2net_human_seg`).
5. **Revisão visual obrigatória**: monte uma folha de miniaturas e olhe cada slide. Corrija texto sobreposto, contraste (laranja escuro `#A64F08` sobre fundo claro), logo fora do lugar, elementos cortados.
6. **Entrega**: JPGs na ordem + legenda sugerida em primeira pessoa + quando postar.

## Formatos
Detalhes, estrutura de slides e exemplos em `references/formatos.md`:
- **Do zero ao post** (processo em camadas)
- **Se fosse meu cliente** (portfólio de marca fictícia: pôsteres de um segmento)
- **Planejei o Instagram de uma marca** (celular com o perfil + grades 2×2 + vídeos)
- **Notícia → lição** com rosto/marca famosa na capa (modelo V4 Company, com a nossa cara)
- **Capa animada**: texto gigante passando ATRÁS do objeto recortado; cinemagraph
- **Reels sem rosto**: Marca em todo lugar · Do zero ao post · Sem Photoshop · Qual você escolheria?

## Analisar referências do Instagram
Ver `references/analise-referencias.md`: baixar reels/carrosséis públicos pela página `/embed/captioned/`, extrair métricas e música, medir quadro a quadro os cortes e o BPM, e **copiar o ritmo exato** quando o usuário pedir para replicar um vídeo (ele percebe quando "não está no ritmo").

## Arquivos
- `references/regras.md` — regras completas, identidade, tom.
- `references/formatos.md` — cada formato com estrutura de slides.
- `references/prompts-imagem.md` — prompt mestre e padrões de prompt.
- `references/analise-referencias.md` — como baixar e medir referências.
- `references/calendario.md` — bio e semana-modelo.
- `assets/tokens.css` — paleta e fontes.
- `assets/modelo-noticia-licao.html` — carrossel modelo (notícia → lição).
- `assets/modelo-reel-marca-em-todo-lugar.html` — Reel modelo (logo fixo, 52 cortes).
- `scripts/render.js` — `node render.js <pasta> <nSlides>` renderiza `carrossel.html` e fatia.
- `scripts/video.js` — `node video.js <pagina.html> <saida.mp4> <seg> 30 "" 1080 1920` grava uma página com `window.setT(p)` em MP4.
