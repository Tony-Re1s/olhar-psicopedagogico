# 💜 Olhar Psicopedagógico: Instagram no piloto automático

Automação completa do Instagram de uma psicopedagoga: as artes são geradas com a identidade visual dela, ela aprova pelo Telegram e o post sai sozinho no horário, sem nenhum computador ligado.

## Como funciona

```
Pauta da semana ──► Estúdio gera artes e Reels ──► Prévia no Telegram
                                                        │
                         ✅ aprovar  /  🔄 trocar (texto ou áudio)
                                                        │
               GitHub Actions publica seg/qua/sex às 19h via API oficial da Meta
                                                        │
                                    Aviso no Telegram com o link do post
```

- **Estúdio** (`instagram/estudio.py`): monta imagens, carrosséis, stories e Reels sempre no mesmo padrão visual (cores, fontes e rodapé tirados do logo).
- **Bot do Telegram** (`instagram/telegram.py`): manda a prévia da semana, recebe a aprovação ou o pedido de ajuste (inclusive por áudio) e mostra os próximos posts.
- **Criação com IA** (`instagram/criador.py`): pelo comando `/novo`, a cliente descreve o post e a arte chega pronta para aprovar, usando a API do Claude.
- **Publicação** (`instagram/publicar.py`): usa a Graph API da Meta, converte as mídias, publica o post e o story e registra o que já saiu para nunca duplicar.
- **Checagem** (`instagram/checar.py`): confere se o token da Meta continua válido, sem publicar nada.

## Destaques técnicos

- Roda 100% no **GitHub Actions**: um horário principal e outro de reserva, porque o agendador costuma atrasar, e uma janela de segurança das 18h às 23h.
- Bot em *long polling* que se religa sozinho a cada turno, para responder na hora.
- Mídias publicadas num branch separado (`instagram-midia`), servidas pelo jsDelivr.
- Todos os tokens ficam nos **Secrets** do GitHub; nenhuma chave no código.

## Stack

`Python` · `Playwright` (HTML → imagem) · `Pillow` · `faster-whisper` (áudio → texto) · `GitHub Actions` · `Instagram Graph API` · `Telegram Bot API` · `Claude API`
