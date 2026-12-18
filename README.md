# Print Art — Página de links

Página pública de links da Print Art (estilo Linktree), em um único `index.html`
autocontido: sem dependências externas, sem build. Projeto **separado** do
aplicativo/calculadora interna — nada aqui expõe o sistema interno.

Botões: orçamento no WhatsApp, catálogo no WhatsApp, loja na Shopee e Instagram.

## Publicar em projeto Vercel separado

Opção A — pelo GitHub (recomendada, atualiza sozinha a cada push):

1. Criar um repositório novo no GitHub (ex.: `print-art-links`) — o conector
   usado pelo assistente não cria repositório novo, então essa criação é manual.
2. Subir `index.html` e este `README.md` para a raiz do repositório.
3. Na Vercel: **Add New → Project**, importar o repositório, sem framework
   (preset "Other"), sem comando de build, diretório raiz padrão. Deploy.
4. O endereço temporário fica algo como `print-art-links.vercel.app`
   (o nome exato depende do nome do projeto e de disponibilidade).

Opção B — sem GitHub: na Vercel, **Add New → Project** e arrastar a pasta
`links-vercel` (ou o zip descompactado) para o deploy manual. Funciona, mas
cada alteração futura exige novo upload manual.

## Apontar o domínio próprio depois

Quando o domínio for comprado (ex.: no Registro.br):

1. Na Vercel, abrir o projeto da página de links → **Settings → Domains** →
   adicionar o domínio (ex.: `printartoficial.com.br` e `www`).
2. A Vercel mostra os registros DNS a criar (geralmente um `A` para o domínio
   raiz e um `CNAME` para `www`). Criar esses registros onde o domínio foi
   comprado e aguardar a propagação — a Vercel emite o HTTPS sozinha.
3. Com o domínio no ar, trocar o link da bio do Instagram pelo domínio.
   O endereço `vercel.app` continua funcionando como reserva.

## Editar os links

Todos os endereços estão direto no `index.html`, nos botões dentro de
`<nav aria-label="Links da Print Art">`. É só trocar o `href` e publicar de novo.
