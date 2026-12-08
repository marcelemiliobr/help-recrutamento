# Grupo Help — Site institucional

Site do **Grupo Help** (Help Recrutamentos · Help Check · Help Serviços) com cadastro de currículos no banco de talentos.

## Funcionalidades
- Página institucional com as 3 especialidades do grupo
- Cadastro de currículo (banco de talentos) com envio ao Supabase (tabela `banco_talentos`)
- Consentimento LGPD, validação de campos, limite de envios e máscara de WhatsApp
- Layout responsivo e acessível

## Estrutura
- `index.html` — site (HTML/CSS/JS)
- `img/logos/` — logos do grupo e das 3 empresas (preta e branca, fundo transparente)
- `img/fundadora.jpg`, `img/empresas.jpg`, `img/candidatos.jpg` — fotos das seções
- `vendor/` — biblioteca supabase-js hospedada no próprio site (sem CDN)
- `_headers` — cabeçalhos de segurança (CSP etc.) aplicados pelo Cloudflare
- Favicons na raiz (`favicon.ico`, `apple-touch-icon.png`, `android-chrome-*.png`)

## Publicar
Cloudflare Workers (`wrangler.jsonc`) serve a pasta inteira. Commit na `main` e o deploy é automático.
