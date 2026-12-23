# Site principal — imagens ajustadas + camadas de proteção

Pacote: `site-principal-imagens-protecao.zip`
Site: https://solucoesdigitaisrs.com.br

## O que foi ajustado

### 1. Imagens quebradas corrigidas
As duas imagens que estavam faltando foram criadas de novo, em grafite e âmbar, nos mesmos caminhos — os cartões voltam a funcionar sem mexer no HTML:

- `assets/projetos/sites-comerciais.jpg` — arte de site comercial (janela de navegador, "Sua empresa na internet")
- `assets/projetos/cardapio-pizzaria.jpg` — arte de cardápio online de pizzaria (pizza + celular com cardápio e botão de WhatsApp)

Confira visualmente: se preferir as imagens originais depois, é só substituir os arquivos mantendo os nomes.
Varredura feita: nenhum outro arquivo local referenciado pelas páginas está faltando neste pacote.

### 2. Camadas contra curioso vendo o código-fonte
- **Código minificado:** HTML, CSS e JS entregues compactados, sem comentários e sem espaços — ilegível de relance para quem abrir.
- **Botão direito desativado** nas áreas comuns da página, com aviso discreto "Conteúdo protegido — EC Soluções Digitais RS". Links, área de contato e campos continuam normais (toque longo no celular para ligar/WhatsApp segue funcionando).
- **Teclas de inspeção bloqueadas** como dissuasão: F12, Ctrl+Shift+I/J/C, Ctrl+U e Ctrl+S mostram o mesmo aviso.
- **Imagens protegidas do arrastar** e com camada transparente sobre os cartões de projeto.
- **Sem comentários nem dados internos** nos arquivos públicos; conferido que não há chave, token ou dado privado no site principal.
- **SEO preservado:** título, descrição, canonical, Open Graph, JSON-LD, robots.txt e sitemap.xml continuam presentes após a minificação.

### Cabeçalhos de segurança
O site principal está hospedado no GitHub Pages (identificado pelos cabeçalhos do servidor), que **não permite** arquivo de configuração tipo `.htaccess` nem cabeçalhos personalizados. Por isso essa camada não entrou — não é esquecimento, é limite da hospedagem atual. Se um dia migrar para hospedagem própria/Cloudflare, dá para adicionar.

## ⚠️ Limite honesto da proteção (importante)
Essas camadas **afastam o curioso casual**, que é o pedido. Elas **não impedem** quem entende de programação: código de página pública sempre pode ser visto por outros caminhos (o navegador precisa receber o código para mostrar a página). Isso vale para qualquer site do mundo, inclusive os grandes.

A regra de verdade é: **segredo nunca vai para página pública**. E nisso tu estás bem: no ServiçosPRO Web, os dados dos prestadores ficam protegidos pelas regras do Firestore e pelo login — o que aparece no código é só a "vitrine", não os dados de ninguém.

## Como publicar
1. Extrai o zip por cima da pasta do site principal (a mesma de onde tu publicas hoje), substituindo os arquivos.
2. Publica do jeito de sempre (GitHub Pages).
3. Aguarda alguns minutos e confere:
   - https://solucoesdigitaisrs.com.br — cartões "Sites comerciais" e "Pizzarias & delivery" com imagem
   - Botão direito na página mostra o aviso de conteúdo protegido
   - Links de WhatsApp e contato funcionando normalmente
   - https://solucoesdigitaisrs.com.br/robots.txt e /sitemap.xml abrindo

## Versão legível guardada
Como o pacote público vai minificado, a versão legível (para futuras edições) ficou guardada na workspace do Xará em `~/workspace/servicos-pro/site-principal-fonte-legivel/`. Quando quiseres mexer no site, pede a partir dela — não edita direto o arquivo minificado.
