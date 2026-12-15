![Copa Bot](docs/img/banner.png)

<h1 align="center">Copa Bot</h1>

<p align="center">Bot de Discord que acompanha a <b>Copa do Mundo 2026</b> em tempo real, direto da API oficial da FIFA.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/discord.py-2.4-5865F2?logo=discord&logoColor=white">
  <img src="https://img.shields.io/badge/MongoDB-motor-47A248?logo=mongodb&logoColor=white">
  <img src="https://img.shields.io/badge/imagens-Pillow-3776AB">
  <img src="https://img.shields.io/badge/testes-pytest-0A9EDC?logo=pytest&logoColor=white">
</p>

Gols, cartões, escalações, chaveamento e artilharia sem scraping nem fontes terceirizadas. Antes de anunciar um gol ou cartão,
o bot espera uma janela de confirmação, para não publicar o que o VAR anula.

<table><tr>
<td width="50%"><img src="docs/img/chaveamento.png" alt="Imagem do chaveamento gerada pelo /chaveamento"></td>
<td width="50%"><img src="docs/img/gol.png" alt="Anúncio de gol no canal do Discord"></td>
</tr><tr>
<td align="center"><sub><code>/chaveamento</code>: árvore do mata-mata gerada a partir da API</sub></td>
<td align="center"><sub>Anúncio automático de gol</sub></td>
</tr><tr>
<td width="50%"><img src="docs/img/escalacao.png" alt="Anúncio de escalação no Discord"></td>
<td width="50%"><img src="docs/img/artilharia.png" alt="Imagem de artilharia gerada pelo bot"></td>
</tr><tr>
<td align="center"><sub>Escalações publicadas antes do jogo</sub></td>
<td align="center"><sub><code>/copa-artilharia</code>: ranking de goleadores</sub></td>
</tr></table>

## Funcionalidades

**Ao vivo**
- Anúncio de gols, cartões e escalações por partida, com janela anti-VAR.
- Avisos de pré-jogo (60 e 30 min), intervalo, segundo tempo e fim de jogo.
- Checagem mais frequente nos jogos do Brasil.

**Comandos**

| Comando | O que faz |
|---|---|
| `/copa` | Jogos da rodada, paginados por dia |
| `/copa-time <seleção>` | Jogos de uma seleção |
| `/copa-artilharia` | Artilharia em imagem, com foto dos jogadores |
| `/chaveamento` | Imagem do mata-mata, das oitavas de 32 à final |
| `/copa-quando` | Tempo até a próxima partida |
| `/config-copa` | Canal e notificações (admin) |
| `/limpar` | Limpeza de mensagens (moderação) |

**Moderação:** armadilha anti-selfbot com canal de log e restrição dos comandos ao canal escolhido pelos admins.

## Como o chaveamento é montado

A árvore do mata-mata não é escrita à mão. Ela é derivada dos campos `PlaceHolderA/B` e `Winner` que a própria API da FIFA
devolve em cada confronto, então se atualiza sozinha a cada resultado.

## Arquitetura

```
main.py                bootstrap: carrega cogs e sincroniza slash commands
cogs/                  copa (comandos + loop ao vivo), selfbot_trap, limpar, fenrir
services/
  copa.py              cliente da API da FIFA: cache, tradução PT/EN, bandeiras
  copa_monitor.py      gols, cartões, escalações e janela de VAR
  bracket.py           árvore do mata-mata e renderização da imagem
  artilharia.py        tabela de artilheiros com foto (Pillow)
  db.py                configuração por servidor (MongoDB)
```

## Rodando

```bash
pip install -r requirements.txt
cp .env.example .env
python main.py
```

| Variável | Obrigatória | O que é |
|---|---|---|
| `DISCORD_BOT_TOKEN` | sim | Token do bot |
| `DISCORD_APP_ID` | sim | Application ID |
| `MONGO_URI` / `MONGO_INITDB_DATABASE` | sim | Conexão e nome do banco |
| `YOUTUBE_API_KEY` | não | Liga os vídeos dos gols |

Testes: `pytest`. Convenções técnicas em [`CLAUDE.md`](CLAUDE.md).
