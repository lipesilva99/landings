COMO PUBLICAR SEU SITE
=====================

Este projeto contém arquivos estáticos HTML, CSS, JavaScript e assets.
O arquivo principal é index.html. Extraia o ZIP antes de abrir o site.

Você pode hospedar em Netlify, Cloudflare Pages, Vercel, GitHub Pages,
cPanel ou qualquer servidor compatível com arquivos estáticos.
Envie TODO o conteúdo extraído, preservando as pastas e nomes.
No cPanel, envie para public_html. Nas demais plataformas, escolha
publicação de site estático e a pasta que contém index.html.
Consulte as instruções do serviço para upload de pastas, ZIP ou repositório.

Os links entre páginas são relativos e também funcionam em subpastas.
O site não depende do Copy Ninja para continuar disponível.

LIMITAÇÕES
Leia export-report.json para recursos externos e avisos de importação.
Serviços, iframes, formulários, checkouts, fontes externas e rastreamento
podem precisar de internet ou do backend de terceiros.
O Meta Pixel depende de internet, consentimento quando aplicável e
uma hospedagem HTTP/HTTPS; não valide seu disparo usando apenas file://.
Purchase não é disparado automaticamente por visita. Quando habilitado,
chame window.copyNinjaTrackPurchase(valor, 'BRL') após uma compra confirmada.
Scripts originais ficam desativados por padrão para preservar suas edições.

UTMs: o repasse de parâmetros utm_* vem ativado por padrão no projeto.
As UTMs recebidas na URL seguem nos links entre páginas e para o checkout.
Os demais parâmetros do destino são preservados; UTMs recebidas substituem
os valores antigos da mesma UTM. Links sem UTMs não recebem valores inventados.
Desative em Configurações > Checkout > Repassar UTMs nos links e gere outro ZIP.
Checkouts externos precisam aceitar os parâmetros recebidos; o site não
controla redirecionamentos ou páginas internas desses serviços.
