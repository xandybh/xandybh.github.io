# xandybh.github.io

Site da **Naves Games** e página oficial do jogo **Blockscend** (Android), publicado no GitHub Pages em https://xandybh.github.io

## Estrutura

| Caminho | O que é |
|---|---|
| `index.html` | Landing page do Blockscend (HTML, CSS e JS no mesmo arquivo, sem dependências externas) |
| `app-ads.txt` | Arquivo do AdMob. **Não alterar nem remover.** |
| `og.jpg` | Imagem de prévia para redes sociais (1200x630) |
| `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest` | Ícones do site |
| `img/` | Logo, ícones, capturas dos mundos, telas do final especial e posters dos vídeos (WebP) |
| `midia/hero_loop.mp4` | Trailer sem som, em loop, dentro do celular do topo da página |
| `midia/modo_*.mp4` | Loops curtos (sem som) dos modos Aventura, Online e Acorrentado |
| `midia/trailer_720.mp4` | Trailer com som (abre no botão "Ver trailer com som") |
| `midia/blockscend_trailer.mp4` | Trailer original em 1080x1920, mantido para links antigos |
| `fonts/` | Fontes Lilita One e Nunito hospedadas no próprio site (licença SIL OFL, arquivos `OFL-*.txt`) |

## Como testar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Notas

- Os vídeos dos modos só carregam quando aparecem na tela; o trailer com som só carrega quando o botão é clicado.
- Quem ativa "reduzir movimento" no aparelho não vê animações nem vídeos tocando sozinhos.
- A política de privacidade é a mesma aberta pelo jogo (Ajustes > Política de privacidade).
- Contato: xandytiradao@gmail.com
