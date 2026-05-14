# Bortolini Pizzaria e delivery

Sistema local pronto para demonstracao e uso interno de pizzaria/delivery.

## Rodar agora

Opção simples: dê dois cliques em `INICIAR_BORTOLINI.bat`.

Ou rode no PowerShell:

```powershell
python server.py
```

Depois acesse:

```text
http://127.0.0.1:8000
```

## Logins

Todos usam PIN `1234`.

| Email | Perfil |
| --- | --- |
| admin@bortolini.com | Dono/Admin |
| gerente@bortolini.com | Gerente |
| atendente@bortolini.com | Atendente |
| cozinha@bortolini.com | Cozinha |
| entregador@bortolini.com | Entregador |
| financeiro@bortolini.com | Financeiro |

## O que está pronto

- Login por perfil e menus por permissão
- Dashboard operacional
- Cardápio QR com carrinho e checkout
- Produtos com foto, edição e ativar/pausar
- Promoções
- Pedidos com telefone, endereço, observações, impressão e WhatsApp
- Fila da cozinha
- Entregas com mapa, GPS real quando autorizado e simulação como fallback
- App do entregador
- Financeiro com filtros
- Clientes e histórico básico
- Configurações da pizzaria
- Integrações para PIX/gateway, WhatsApp, GPS e checklist de deploy
- Permissões validadas também no backend para ações administrativas
- Itens de pedido estruturados na tabela `order_items`
- Status público limitado do pedido em `/api/public/orders/<id>`
- Fotos de produtos salvas em `uploads/`, fora do banco

## Arquivos

```text
index.html
styles.css
app.js
server.py
assets/bortolini-logo.jpeg
uploads/.gitkeep
INICIAR_BORTOLINI.bat
.env.example
requirements.txt
Procfile
render.yaml
DEPLOY_ONLINE.md
SEGURANCA_PRODUCAO.md
SUBIR_NO_GITHUB.md
```

## Segurança

O banco local `bortolini.db` fica no seu computador e não deve ser enviado ao GitHub.
Arquivos gerados em `uploads/` também ficam fora do Git; em produção, use disco persistente ou storage externo.

Antes de publicar online, leia:

```text
SEGURANCA_PRODUCAO.md
DEPLOY_ONLINE.md
```

Para produção, use `.env` ou variáveis de ambiente no provedor com:

```text
APP_ENV=production
APP_SECRET=uma-chave-forte
HOST=0.0.0.0
PORT=porta-do-provedor
DATABASE_PATH=caminho-persistente-do-banco
```
## Railway + Supabase

O backend Python tambem aceita `DATABASE_URL` para usar Postgres no Supabase.
Quando `DATABASE_URL` estiver definida, o sistema usa Supabase/Postgres; sem ela,
continua usando o SQLite local `bortolini.db`.

Leia `DEPLOY_RAILWAY_SUPABASE.md` antes de publicar.
