# Diagnóstico da operação comercial imobiliária

Landing page estática da 4Improvements para o diagnóstico da operação comercial (público: brokers e diretores comerciais de agências imobiliárias), feita segundo o guia «Identidade visual 4IMPROVEMENTS · v1».

- Sem dependências nem build: `index.html`, `fonts/` (Lexend Giga e Inter Tight, licença OFL, alojadas localmente), `logos/` e `favicon.png`.
- Sem tracking, pixels ou cookies.
- O CTA final é um `mailto:` para 4improvementsportugal@gmail.com. Para usar um calendário ou formulário, substituir o `href` do botão «Marcar conversa» da secção `#contacto` (os outros dois botões apontam para essa secção).
- Cores, tipografia, elementos (constelação, grelha, janela, etiquetas) e tom («tu», português de Portugal) seguem o guia de identidade.
- Publicação: GitHub Pages a partir da raiz do branch `main`.
- Fundo animado (canvas) no topo e no fecho, e faixa de logótipos de clientes no topo (`logos/clientes/`, versões a branco das imagens do site 4improvements.com). Com «reduzir movimento» ativo, ambos ficam parados. Sem as duas clínicas dentárias do site, por a página ser para imobiliárias.
- Topo com o parceiro em destaque (`logos/parceiro-remax-prestige.webp`) e os números do site 4improvements.com. Secções com ilustrações em CSS/SVG que animam ao entrar no ecrã.
- Vídeos em `videos/` (versões comprimidas para a web, com imagem de capa; `preload="none"`): conversa do 4Talks com o diretor da ERA Benfica e testemunho da Viver nas Ondas. Já não há carregamento a partir do Instagram.
