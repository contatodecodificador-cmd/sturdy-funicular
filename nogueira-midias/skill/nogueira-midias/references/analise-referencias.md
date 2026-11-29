# Analisar referências do Instagram

## Baixar post/reel público (sem login)
`curl -sL -A "Mozilla/5.0" "https://www.instagram.com/reel/<SHORTCODE>/embed/captioned/"` (ou `/p/`). No HTML:
- `video_url` / `display_url` aparecem escapados (`\\\/`, `&`) — desescape várias vezes e baixe (hosts `scontent-*.cdninstagram.com` podem precisar ser liberados na rede).
- Métricas: `video_view_count`, `edge_liked_by.count`, `edge_media_to_comment.count`, `video_duration`, `owner.username`, `edge_followed_by.count`, música em `song_name`/`artist_name`. Legenda no bloco `class="Caption"`.
- Alguns reels (música licenciada/longos) não liberam o vídeo: peça ao usuário para baixar e subir no Drive.
- Perfil: `https://www.instagram.com/<handle>/embed/` traz seguidores e ~12 posts recentes (shortcodes); abra cada um pelo embed para métricas.
- Busca de perfis/explorar exige login — peça os @ ao usuário.

## Ler um vídeo
- Folha de quadros: `ffmpeg -i v.mp4 -vf "fps=N,scale=200:-1,tile=8x2" sheet.jpg` e olhe.
- **Cortes exatos**: diferença média entre quadros em tons de cinza (numpy); corte quando > ~12. Liste os quadros — é isso que se copia para "ficar no ritmo".
- BPM e batidas: `librosa.beat.beat_track`. Guarde áudio só como referência; na postagem a música vem do app ("Usar áudio").
- Sempre compare o vídeo gerado com o original: mesmos quadros de corte.

## O que reportar
Perfil (seguidores), views/curtidas/comentários e taxa, duração, música, estrutura cena a cena, por que funcionou, e **a nossa versão** adaptada (paleta Nogueira, sem rosto, marca fictícia).
