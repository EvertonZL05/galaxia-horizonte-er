# Galáxia Horizonte ER

Jogo espacial feito no Godot 4 por Everton Kauã Ribeiro Tromps (ER).

- **Jogar no itch.io:** https://evertonzl05.itch.io/galaxy-horizon
- A pasta `web/` tem a versão para navegador (exportação HTML5 do Godot).

## Como as atualizações são publicadas

1. Uma nova exportação do Godot é colocada na pasta `web/`.
2. O GitHub Actions envia a pasta para o itch.io automaticamente (arquivo `.github/workflows/itch.yml`, usando o segredo `BUTLER_API_KEY`).
3. A Vercel publica a mesma pasta como site.
