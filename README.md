# Copa Bot

Bot de Discord que acompanha a Copa do Mundo 2026 em tempo real, direto da API oficial da FIFA — jogos, gols, cartões, escalações, chaveamento e artilharia, sem depender de scraping ou fontes terceirizadas.

## Funcionalidades

### Monitoramento ao vivo

- Anúncio automático de gols, cartões e escalações por partida, com janela de confirmação antes de publicar (evita anunciar gol/cartão que é revertido pelo VAR).
- Avisos de pré-jogo (60min/30min antes), intervalo, início do 2º tempo e fim de partida.
- Intervalo de checagem mais curto para partidas do Brasil.
- Escalações publicadas assim que disponíveis, com posição de cada jogador.

### Comandos (slash)

| Comando | Descrição |
|---|---|
| `/copa` | Jogos da rodada atual, paginados por dia |
| `/copa-time <seleção>` | Jogos de uma seleção específica |
| `/copa-artilharia` | Artilharia da Copa, renderizada como imagem com foto dos jogadores |
| `/chaveamento` | Imagem do chaveamento do mata-mata (R32 → Final), gerada a partir dos dados da API |
| `/copa-quando` | Minutos até a próxima partida |
| `/config-copa` | Configuração de canal e notificações (admin) |
| `/limpar` | Limpeza de mensagens do canal (moderação) |

### Moderação

- Armadilha anti-selfbot: detecta rajadas de mensagens suspeitas de um mesmo usuário e responde automaticamente, com canal de log dedicado.
- Canal público restrito por servidor: comandos só respondem no canal configurado pelos admins.

## Arquitetura

```
main.py            # bootstrap: carrega cogs e sincroniza slash commands
cogs/
  copa.py           # comandos públicos + loop de monitoramento ao vivo
  fenrir.py         # configura o canal onde comandos públicos são permitidos
  selfbot_trap.py    # detecção e resposta a selfbots
  limpar.py         # moderação (limpeza de mensagens)
services/
  copa.py           # cliente da API oficial da FIFA — cache local, tradução PT/EN, bandeiras
  copa_monitor.py    # monitoramento assíncrono: gols, cartões, escalações, janela de VAR
  bracket.py         # deriva a árvore completa do mata-mata a partir de cada confronto e renderiza a imagem
  artilharia.py      # renderização da tabela de artilheiros com foto (Pillow)
  photos.py          # busca de fotos dos jogadores
  youtube.py         # integração com YouTube (ex.: vídeo dos gols)
  db.py              # persistência por servidor (MongoDB via motor)
  gate.py            # controle de canal permitido por comando
```

O chaveamento do mata-mata não é montado manualmente: a árvore inteira (quem enfrenta quem, em cada fase) é derivada dos campos `PlaceHolderA/B` e `Winner` retornados pela própria API da FIFA para cada confronto.

## Stack

`discord.py`, `motor` (MongoDB assíncrono), `curl-cffi`, `Pillow`

## Configuração

Copie `.env.example` para `.env` e preencha:

- `DISCORD_BOT_TOKEN` — token do bot no Discord.
- `DISCORD_APP_ID` — application ID do bot.
- `MONGO_URI` — string de conexão do MongoDB.
- `MONGO_INITDB_DATABASE` — nome do banco.
- `YOUTUBE_API_KEY` — opcional, usado para linkar vídeos de gols.

## Execução

```
pip install -r requirements.txt
python main.py
```

## Testes

```
pytest
```

## Referências

`CLAUDE.md` documenta contratos técnicos e convenções do projeto.
