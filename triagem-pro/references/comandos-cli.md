# Catálogo de comandos — CLI `scripts/whatsapp.py`

> Extraído de `skills/whatsapp/SKILL.md` para caber no teto Cowork (11.264 B).
> Pasta de skill contém só SKILL.md (G2). Este arquivo vive na raiz do plugin, em `references/`.
> Invocação: `python3 scripts/whatsapp.py [--json] <comando> [args...]`

## Resolucao de Identificadores

Todos os comandos que aceitam `<numero|nome>` fazem smart resolution:
- Numero direto: `5511999999999`
- ChatID completo: `5511999999999@s.whatsapp.net` ou `GROUPID@g.us`
- Nome do contato: `"Fulano"` (fuzzy match contra lista de chats)

Se multiplos resultados, retorna lista para desambiguacao.

## Status

| Comando | Descricao |
|---------|-----------|
| `status` | Status da conexao |
| `presence <available\|unavailable>` | Define presenca online/offline |

## Leitura

| Comando | Descricao |
|---------|-----------|
| `unread [limite]` | Conversas com msgs nao lidas (padrao: 50) — NUNCA use pra triagem; use `triagem` |
| `chats [limite]` | Ultimas conversas (padrao: 20) |
| `messages <numero\|nome> [limite]` | Mensagens de um contato (padrao: 20) |
| `search-chat <termo>` | Busca conversas por nome |
| `search-msg <termo> [numero\|nome]` | Busca mensagens por conteudo |
| `contact-info <numero\|nome>` | Info detalhada de contato + dados de lead |

## Envio

| Comando | Descricao |
|---------|-----------|
| `send <numero\|nome> <texto>` | Envia texto |
| `reply <numero\|nome> <msgid> <texto>` | Responde mensagem especifica |
| `send-media <numero\|nome> <url> [tipo] [legenda]` | Envia midia (image/video/audio/document) |
| `send-contact <numero\|nome> <nome_contato> <numero_contato>` | Envia cartao de contato |
| `send-location <numero\|nome> <lat> <lon> [nome] [endereco]` | Envia localizacao |
| `send-menu <numero\|nome> <json>` | Envia menu interativo (JSON inline ou arquivo) |

## LID Cache (resolve sender vazio)

A API Zappfy as vezes retorna `senderName=''` em mensagens enviadas por WhatsApp Web (vem so o LID — Linked Identifier). O CLI mantem cache persistente em `memory/lid_cache.json` que aprende LID → nome automaticamente.

| Comando | Descricao |
|---------|-----------|
| `lid-bootstrap [chats] [msgs_por_chat]` | Scan inicial pra popular cache (default: 200 chats × 30 msgs). Rodar uma vez ao instalar |
| `lid-stats` | Mostra total de LIDs cacheados e amostra |

O cache e atualizado **automaticamente** sempre que rodar `messages`, `search-msg`, `triagem` ou `group-recap`. Quanto mais uso, mais completo o cache.

## Acoes em Mensagens

| Comando | Descricao |
|---------|-----------|
| `markread <numero\|nome>` | Marca conversa como lida |
| `react <numero\|nome> <msgid> <emoji>` | Reage com emoji |
| `delete <numero\|nome> <msgid> [everyone]` | Deleta mensagem |
| `edit <numero\|nome> <msgid> <novo_texto>` | Edita mensagem enviada |
| `typing <numero\|nome> [duracao]` | Envia indicador de digitando |

## Gerenciamento de Chat

| Comando | Descricao |
|---------|-----------|
| `pin <numero\|nome>` | Fixa/desfixa conversa |
| `archive <numero\|nome>` | Arquiva/desarquiva |
| `mute <numero\|nome> [horas]` | Silencia conversa |
| `labels <numero\|nome> [list\|add\|remove] [label]` | Gerencia labels |
| `block <numero\|nome>` | Bloqueia contato |
| `unblock <numero\|nome>` | Desbloqueia contato |

## CRM / Leads

| Comando | Descricao |
|---------|-----------|
| `lead-info <numero\|nome>` | Info completa do lead |
| `lead-update <numero\|nome> <json_campos>` | Atualiza campos (JSON) |
| `lead-tag <numero\|nome> <add\|remove> <tag>` | Gerencia tags |
| `lead-assign <numero\|nome> <attendant_id>` | Atribui a atendente |
| `lead-ticket <numero\|nome> <open\|close>` | Abre/fecha ticket |
| `lead-status <numero\|nome> <status>` | Atualiza status do lead |

## Grupos

| Comando | Descricao |
|---------|-----------|
| `groups [limite]` | Lista grupos |
| `group-info <nome\|id>` | Info detalhada com participantes |
| `group-recap <nome> [horas]` | Recap de mensagens (padrao: 48h) |
| `group-create <nome> <num1> [num2...]` | Cria grupo |
| `group-participants <nome\|id> <add\|remove\|promote\|demote> <num...>` | Gerencia participantes |
| `group-update <nome\|id> <name\|description\|image> <valor>` | Atualiza grupo |
| `group-invite <nome\|id>` | Gera link de convite |
| `group-admin-only <nome\|id> <on\|off>` | Modo somente admins |

## Contatos

| Comando | Descricao |
|---------|-----------|
| `contacts [limite] [pagina]` | Lista contatos com paginacao |
| `contact-add <numero> <nome>` | Adiciona contato |
| `contact-remove <numero>` | Remove contato |

## Raw

| Comando | Descricao |
|---------|-----------|
| `raw <GET\|POST> <endpoint> [json_body]` | Chamada direta a API |

Para endpoints nao cobertos pelos comandos acima, consultar:
`references/api-reference.md`
