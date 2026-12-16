# Pôster em folhas

Divide uma imagem ou um PDF (uma página ou todas de uma vez) em várias folhas e gera um PDF para imprimir e montar.
Roda 100% no navegador: os arquivos não saem do computador. Instalável (PWA), funciona offline e fala português e inglês.

**Usar agora:** https://posteremfolhas.pages.dev/ (endereço alternativo: https://leviss64.github.io/poster-em-folhas/)

## Capturas de tela

![Tela principal, com a prévia dividida em folhas](docs/screenshots/principal.png)

![Versão em inglês, com polegadas](docs/screenshots/english.png)

![Tela inicial, com a área de seleção de imagem ou PDF](docs/screenshots/inicial.png)

## O que faz

Transforma uma imagem ou um PDF em um pôster ou banner de tamanho gigante,
usando só folhas comuns de impressora: a ferramenta divide a arte em folhas,
gera um PDF pronto para imprimir e você recorta pelas guias e cola as bordas
até montar o pôster inteiro. É a alternativa gratuita às ferramentas pagas
desse tipo, com uma diferença importante: tudo acontece no seu navegador,
sem enviar arquivo para servidor nenhum, e funciona até sem internet depois
da primeira visita.

## Recursos
- Imagem ou PDF por seletor de arquivo, arrastar e soltar ou colar (Ctrl+V). Em PDF com várias páginas, dá para gerar uma página só ou **todas de uma vez**, em um único arquivo, com cada folha identificada pela página de origem.
- **Exemplo embutido**: um cartaz de demonstração em um clique, sem precisar de arquivo (funciona offline).
- **Configuração guiada**: ao carregar o arquivo, um tutorial oferece dois caminhos (passo a passo ou painel completo), com a opção de lembrar a escolha. O passo a passo pergunta papel, largura e altura do pôster (automática pela imagem, valores comuns de banner ou personalizada), recorte e cor, uma pergunta por vez, e aplica tudo no painel.
- Papel A4, A3, A5, Carta, Tabloid (11×17 pol) ou **personalizado**, em retrato ou paisagem (orientação em botões com ícone).
- Tamanho definido pelo número de folhas ou pelo tamanho final, em **centímetros ou polegadas** (o valor exato é guardado em milímetros; alternar a unidade não arredonda o tamanho).
- Margem e sobreposição para colagem sempre em milímetros (padrão das impressoras), resolução de 72 a 300 dpi, ajuste preencher/caber/esticar com **faixa de aviso quando o Preencher corta uma parte grande da imagem ou a resolução está baixa**, enquadramento arrastando a prévia ou com pinça de dois dedos para dar zoom (a roda do mouse também dá zoom), botão **Girar 90°**, **grade inicial inteligente** pelo formato da imagem (sem desfazer escolha manual) e **cadeado** para travar o enquadramento.
- Guias de corte **tracejadas ou pontilhadas** e numeração nas folhas, **mapa de montagem** na primeira página de cada pôster e opção de imprimir em **preto e branco**.
- **Página de calibração** no tamanho e na unidade do papel escolhido, com réguas e linha de referência (100 mm ou 4 pol), e **compensação automática**: o campo do valor medido aparece ao clicar no botão; informe quanto a linha mediu de verdade e o PDF gerado já sai corrigido, para imprimir em 100% e o tamanho final ser o escolhido. Dá para salvar o valor para as próximas impressões.
- Português e inglês (abre no idioma do navegador; em inglês, os padrões já vêm em polegadas e papel Carta; trocar o idioma pelo botão acompanha a unidade), tema claro/escuro e cor de destaque personalizável.
- Seção de calibração sempre visível no painel, botões de girar para os dois lados, centralizar e travar o enquadramento no canto da prévia, restaurar configurações (com confirmação), verificar atualizações no aplicativo instalado e campos numéricos com botões de aumentar/diminuir no celular e no computador.
- Blocos de informação sempre visíveis sob a prévia (folhas, papel, tamanho final e resolução), em 2×2 no celular. No celular, a prévia vem antes do painel depois de carregar o arquivo.
- Instalável como aplicativo e offline de verdade: o leitor de PDF já vem no pacote inicial, então até o primeiro PDF abre sem internet.

## Como funciona a calibração

Muitas impressoras encolhem o "tamanho real" em um ou dois por cento, e um pôster montado com várias folhas acumula esse erro. A calibração corrige isso:

1. Na seção **Calibração da impressora** do painel, baixe a **página de calibração** — ela sai no tamanho e na unidade do papel selecionado — e imprima em 100% (tamanho real, sem "ajustar à página").
2. Meça a linha de referência com uma régua de verdade e digite o valor no campo **valor medido** (ele aparece ao lado do botão depois do download). Só inserir o valor já aplica; marcar "salvar" guarda o valor para as próximas impressões. O botão **?** ao lado do título do grupo explica a conta.
3. A compensação entra automaticamente no PDF do pôster: se a linha de 100 mm mediu 97 mm, cada folha é gerada com a área do pôster ampliada em 103,1%, centrada na folha. A página continua do tamanho do papel — é a margem que absorve a diferença, então quanto maior a compensação, menor a margem que sobra. A impressora encolhe de volta e o tamanho final sai o escolhido, imprimindo em 100% normalmente.

A página de calibração em si nunca recebe a compensação: ela é a régua de referência, e ampliá-la anularia a medição. Em papéis pequenos demais para a linha de 100 mm (ou 4 pol), a referência cai para 50/25 mm (ou 2/1 pol) e o cálculo usa a referência real daquele papel.

## Arquivos
- `index.html`: o aplicativo (e o texto de apoio para buscadores)
- `vendor/pdfjs/`: leitor de PDF (pdf.js 5.4.624, Apache 2.0), incluído no pacote inicial do cache offline
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: instalação e cache offline
- `og-image.png`, `robots.txt`, `sitemap.xml`: compartilhamento e indexação
- `docs/screenshots/`: capturas de tela deste README

## Rodar localmente
Precisa de http (o leitor de PDF e o service worker não funcionam em `file://`):

    python -m http.server 8000

Abra http://localhost:8000. Imagens funcionam até com dois cliques no arquivo; PDF, não.
Se o PDF não abrir no Windows, o Python pode estar servindo `.mjs` com o tipo errado; use outro servidor (ex.: `npx serve`).

## Limites conhecidos
- PDF vira imagem (limite do navegador: ~80 megapixels por página).
- Fontes não embutidas no PDF e alguns PDFs asiáticos podem renderizar com fallback (não incluí `cmaps`/`standard_fonts` para manter leve).
- PDF com senha não abre.
- Em lote muito grande (todas as páginas em 300 dpi), o arquivo final tem dezenas de MB e ocupa isso de memória durante a geração.

## Licença
O código deste projeto está sob a licença GNU Affero General Public License v3.0 (AGPLv3, arquivo `LICENSE`): livre para usar, modificar e distribuir, desde que qualquer versão modificada — inclusive quando oferecida como serviço na web — também seja liberada com o código-fonte sob a mesma licença. O projeto permanece, assim, sempre livre e gratuito.
O leitor de PDF em `vendor/pdfjs/` é o pdf.js, da Mozilla, sob licença Apache 2.0 (arquivo `vendor/pdfjs/LICENSE`); mantenha esse arquivo ao publicar.
