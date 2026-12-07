# Grupo Help — Site e plataforma de vagas

Site institucional do **Grupo Help** (Help Recrutamentos · Help Check · Help Serviços) com a plataforma de vagas e o banco de talentos da Help Recrutamentos.

## Funcionalidades
- Página institucional com as 3 especialidades do grupo
- Vagas abertas com busca e filtros (categoria, cidade e contrato gerados automaticamente a partir do `vagas.js`)
- Detalhes da vaga + candidatura com formulário completo
- Banco de talentos (cadastro de currículo sem vaga específica)
- Consentimento LGPD, validação de campos, limite de envios e máscara de WhatsApp
- Layout responsivo, acessível (foco visível, menu mobile, Esc fecha modais)

## Estrutura
- `index.html` — site (HTML/CSS/JS) + envio ao Supabase
- `vagas.js` — vagas publicadas (gerado pelo `admin.html`)
- `admin.html` — painel para cadastrar vagas e gerar o `vagas.js`
- `img/logos/` — logos do grupo e das 3 empresas (preta e branca, fundo transparente)
- `img/parceiros/` — logos das empresas parceiras
- `img/fundadora.jpg` — foto da hero
- `img/empresas.jpg` e `img/candidatos.jpg` — fotos das seções "Para empresas" e "Para candidatos" (opcionais: sem elas aparece um painel com a logo)

## Publicar
Cloudflare Workers (`wrangler.jsonc`) serve a pasta inteira. Commit no GitHub e o deploy é automático.
