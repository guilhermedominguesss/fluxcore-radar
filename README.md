# FluxCore Radar | 28/12/2026

Conversão da newsletter em HTML responsivo para publicação e uso no RD Station Marketing.

## Estrutura
- `index.html`: índice das edições (na raiz do repositório).
- `2026-12-28/index.html`: versão pública da newsletter, com imagens e fontes locais.
- `2026-12-28/email.html`: modelo de e-mail com tabelas, CSS inline e imagens HTTPS. É o arquivo que deve ser importado no RD.
- `2026-12-28/assets/`: imagens originais do PDF e fontes Poppins para a versão web (licença incluída).

## Antes de subir
1. Crie um repositório chamado `fluxcore-radar`. Em um plano gratuito, use Public se quiser ativar GitHub Pages. Publique somente conteúdo autorizado para leitura pública.
2. Abra `2026-12-28/email.html` no VS Code ou em outro editor de texto.
3. Localize e substitua **todas** as ocorrências de `https://SEU-USUARIO.github.io/fluxcore-radar/2026-12-28/` pela URL pública real da sua edição. Se a conta GitHub for `minha-empresa` e o repositório for `fluxcore-radar`, o endereço será `https://minha-empresa.github.io/fluxcore-radar/2026-12-28/`. São 3 ocorrências: duas imagens e o link "Ver no navegador".
4. Salve em UTF-8, sem mudar os nomes dos arquivos.

## Publicar no GitHub Pages
1. Extraia o ZIP para uma pasta.
2. Na aba Code do repositório, selecione Add file > Upload files.
3. Arraste o conteúdo extraído (o `index.html` da raiz, o README, o arquivo `.nojekyll` quando visível e a pasta `2026-12-28`) mantendo a estrutura. Não envie apenas o ZIP.
4. Confirme em Commit changes.
5. Na aba Settings > Pages, defina Source como Deploy from a branch, selecione `main` e `/(root)`. Salve.
6. Aguarde a publicação. A documentação informa que pode demorar até 10 minutos. Abra a URL final em uma janela anônima e confira a versão web, as imagens e o HTML de e-mail.
7. Verifique se `email.html` está acessível em HTTPS e se não há nenhuma ocorrência de SEU-USUARIO no arquivo publicado.

Para uso comercial recorrente ou grande volume, confira as regras e limites do Pages. É possível manter o código no GitHub e hospedar o mesmo HTML e assets em infraestrutura da FluxCore, um CDN ou domínio próprio; nesse caso, substitua a URL-base pelo endereço real.

## Importar no RD Station Marketing (novo editor)
1. Abra Canais > Email (ou E-mail Marketing) > Criar email.
2. Selecione **Importar via URL** e informe a URL pública de `2026-12-28/email.html`. Como alternativa, selecione **Escrever um código HTML**, abra o arquivo local no editor de texto e cole todo o código depois de configurar os endereços das imagens.
3. Escolha a finalidade Email marketing. Preencha remetente autenticado, assunto, destinatários segmentados e a base legal aplicável.
4. No editor, verifique cada seção, links e imagens, inclusive na prévia móvel. O modelo contém `*||UNSUBSCRIBE_LINK||*`, variável de descadastro do RD mencionada na comunidade oficial. Confirme no editor atual e no teste recebido; use o descadastro nativo da plataforma caso a variável não seja reconhecida. Se o RD inserir um rodapé obrigatório extra, mantenha o obrigatório e evite duplicação de links removendo apenas o redundante do template, se necessário.
5. Envie testes reais a contas Gmail, Outlook e celular. Confira imagens, links das fontes, CTA, versão web e descadastro. Não dispare enquanto houver uma URL de exemplo, variável crua, imagem quebrada ou erro de autenticação.
6. Quando aprovado, selecione a segmentação elegível, verifique a revisão final e agende ou envie a campanha.
7. Preserve os arquivos de edições anteriores; não altere suas URLs depois de disparar.

## Sugestões
- Nome interno: FluxCore Radar | 28/12/2026
- Assunto: FluxCore Radar: IA, automação e negócios nesta semana
- Remetente: FluxCore Radar (use o e-mail corporativo já autenticado na conta).

## Validação e limitações
- Todo o conteúdo editorial e as URLs de origem foram extraídos do PDF e conferidos. Não foi feita checagem jornalística individual das notícias.
- HTML estruturalmente validado. O modelo de e-mail usa Poppins se estiver disponível, com Arial/Helvetica como alternativas; a página web carrega Poppins localmente. Clientes de email podem variar na tipografia, espaçamento, bordas e modo escuro.
- Não foi realizado disparo real nem validação dentro da conta do RD. A substituição dos endereços e o envio de teste são necessários.
- Autentique o domínio no RD; valide SPF, DKIM, DMARC e os cabeçalhos de descadastro exigidos para o volume de envio.

## Documentação de referência
- GitHub Pages: https://docs.github.com/pt/pages/getting-started-with-github-pages/creating-a-github-pages-site
- Configurar fonte de publicação: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Limites do Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- Novo editor da RD: https://www.rdstation.com/blog/marketing/novo-editor-de-e-mails-descubra-todas-as-mudancas-que-ja-fizemos/
- Guia de campanha: https://www.rdstation.com/blog/marketing/marketing-digital/
- DNS no RD: https://ajuda.rdstation.com/s/article/Configurar-registros-DNS?language=pt_BR
- Requisitos Gmail: https://support.google.com/mail/answer/81126
