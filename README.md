# JkDeV — Portfólio profissional (Etapa 11: disponibilização confirmada)

**O portfólio está acessível em <https://jkdev31.github.io/>.** Em 19/11/2026, a página carregou em uma aba de navegador usando HTTPS, e o conteúdo principal foi visualizado. Isso confirma a disponibilização básica do site, mas não substitui testes de links, interações, acessibilidade e desempenho.

O repositório contém o portfólio estático elaborado nas etapas anteriores. A autorização histórica para ativação do Pages não pôde ser reconstruída nesta revisão; o estado público do site foi observado de forma independente.

## Decisão de endereço

- Repositório criado: [`JkDeV31/JkDeV31.github.io`](https://github.com/JkDeV31/JkDeV31.github.io) (público), na branch `main`.
- Endereço público acessado no navegador em 19/11/2026: <https://jkdev31.github.io/>.
- Primeiro commit dos arquivos: [`bcfdafd9ed1b76c6f11e82e62bca8b3c5a23abdc`](https://github.com/JkDeV31/JkDeV31.github.io/commit/bcfdafd9ed1b76c6f11e82e62bca8b3c5a23abdc) — `feat: adiciona portfolio JkDeV - versao inicial`.
- O site está disponível publicamente; **a configuração exata de origem do GitHub Pages** (branch e pasta em Settings → Pages) ainda não foi conferida nesta revisão.
- Não há domínio customizado nem arquivo `CNAME`.

## Mudanças da Etapa 09 para a Etapa 10

1. `index.html`: adicionadas as tags `canonical`, `og:url`, `og:image`, dimensões e tipo da imagem, texto alternativo, e `twitter:image`; `twitter:card` mudou de `summary` para `summary_large_image`.
2. `img/preview-social-jkdev.png`: arte 1200 × 630 produzida localmente para apresentação da JkDeV, usando a geometria do símbolo SVG presente no favicon e no cabeçalho. A composição de interface à direita é **conceitual**; não retrata um trabalho de cliente nem uma captura literal de site.
3. `.nojekyll`: arquivo vazio para indicar ao GitHub Pages que o site estático não precisa do processamento Jekyll.
4. `README.md`: documentação de publicação e validação.

**Todo o conteúdo fora do `<head>`, CSS, JavaScript e imagens dos três projetos permanece inalterado.**

## Capa social atual — V2

O arquivo `img/preview-social-jkdev.png` (1200 × 630 px) apresenta o logotipo oficial **JkDeV Signature Tech V03**, a mensagem sobre **sites e landing pages responsivas** para pequenos negócios e profissionais autônomos, e a identificação do portfólio de Cleverson Lemes. A paleta azul-escuro, ciano e violeta segue a identidade da marca.

As interfaces de computador e celular na capa são **ilustrações conceituais**, não capturas literais do site nem trabalhos entregues a clientes. O `index.html` utiliza esse arquivo nos metadados Open Graph e Twitter Card, com textos alternativos descritivos.

## Estrutura enviada ao repositório

Os 14 arquivos foram enviados à branch `main`, mantendo `index.html` e `.nojekyll` **na raiz do repositório**, sem a pasta intermediária `jkdev-portfolio-etapa-10`:

```text
/
├── .nojekyll
├── index.html
├── favicon.ico
├── css/
│   └── style.css
├── js/
│   └── mobile-menu.js
├── img/
│   ├── favicon.svg
│   ├── favicon-16.png
│   ├── favicon-32.png
│   ├── apple-touch-icon.png
│   ├── projeto-barber.webp
│   ├── projeto-arquitetura.webp
│   ├── projeto-calculadora.webp
│   └── preview-social-jkdev.png
└── README.md
```

## Checklist — preparação registrada

- [x] Revisar a arte de compartilhamento e as informações textuais.
- [x] Confirmar e criar `JkDeV31.github.io` na conta `JkDeV31` como repositório do site principal.
- [x] Revisar a ausência de telefone, localização pessoal e conteúdo de clientes nos arquivos aprovados.
- [x] Autorizar explicitamente a criação do repositório público e o envio dos arquivos.
- [x] Confirmar acesso público ao site usando HTTPS em 19/11/2026.

A confirmação documental da autorização específica para ativação do Pages não está disponível neste registro. Isso não impede registrar a disponibilidade pública observada.

## Checklist — validação pós-publicação

- [ ] Confirmar o GitHub Pages em **Settings → Pages**, com branch correta (ex.: `main`, pasta `/`).
- [x] Abrir <https://jkdev31.github.io/> usando HTTPS e visualizar o conteúdo principal (19/11/2026).
- [ ] Abrir <https://jkdev31.github.io/img/preview-social-jkdev.png> e verificar a imagem pública.
- [ ] Testar navegação interna, fechamento do menu móvel, botões de projetos e e-mail, teclado e celular real.
- [ ] Conferir o `<link rel="canonical">`, Open Graph, Twitter Card e prévias de compartilhamento em ferramentas apropriadas.
- [ ] Medir desempenho e fazer revisão adicional de acessibilidade em URL pública.
- [ ] Conferir a consistência dos links atuais no GitHub e considerar divulgação em outros canais somente com autorização específica.

## Segurança, autenticidade e manutenção

- Os três projetos exibidos continuam identificados como educacionais.
- O contato inicial usa `mailto:junindeveloper31@gmail.com`; não foi incluído telefone, localização pessoal ou conteúdo de cliente.
- Nenhum resultado comercial, depoimento, certificação, métrica de desempenho ou cliente foi inventado.
- O arquivo SVG da marca foi reutilizado no design da prévia social; não foram incluídos arquivos de fontes.
- A URL canônica já corresponde ao endereço público acessível. A **imagem de prévia social** e a renderização de cartões em redes externas ainda precisam ser verificadas; algumas redes podem conservar versões em cache.
- O pacote local da Etapa 10 permanece como referência para reversão/continuidade. A Etapa 09 foi preservada separadamente.
