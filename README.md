# portfolio

Site de apresentação pessoal de **Weslley Larroza**: Desenvolvedor Full Stack & Automação.
Página estática (HTML/CSS puro, sem build), publicada em https://weslleylarroza.com (Hostinger).

## Estrutura

| Arquivo | O que é |
| --- | --- |
| `index.html` | O site inteiro (estilos inclusos) |
| `cv/Weslley-Larroza-CV.pdf` | Currículo baixado pelos botões "Baixar CV" (adicionar) |
| `certificados/` | PDFs dos cursos listados na seção Formação |
| `assets/img/` | Prints dos projetos e `og.png` (prévia de link 1200×630) |
| `assets/fonts/` | Fontes hospedadas no próprio site (Bricolage Grotesque e Instrument Sans, licença OFL) |
| `robots.txt`, `sitemap.xml` | Indexação no Google |
| `.htaccess` | Força HTTPS, bloqueia listagem de pastas, cache |

## Ver localmente

```bash
python -m http.server 8000
# abrir http://localhost:8000
```

## Publicar na Hostinger

O site é publicado pela integração **Git** da Hostinger, ligada a este repositório. Cada push (ou merge) na `main` atualiza https://weslleylarroza.com sozinho.

Configuração (feita uma vez):

1. hPanel → **Sites** → `weslleylarroza.com` → **Painel**.
2. Menu lateral **Avançado → Git** → **Continuar com GitHub** e autorize o app da Hostinger **só neste repositório** (`weslley-larroza/portfolio`).
3. Escolha o repositório, a branch `main` e a pasta `public_html` (ela precisa estar vazia; apague o `default.php` se existir).
4. Confirme. A implantação automática já vem ligada. Para forçar uma atualização, use **Reimplantar**.
5. Em **Segurança → SSL**, instale o certificado grátis para o domínio.

O `.htaccess` força HTTPS e esconde `.git`, `.github`, `README.md` e `LICENSE`, que também são copiados para a hospedagem.

## Pendências

- [x] Adicionar o PDF do currículo em `cv/`
- [ ] (Opcional) trocar o e-mail do Outlook por um e-mail no domínio
- [ ] Atualizar o LinkedIn com o cargo atual

## Adicionar um certificado

1. Copie o PDF para `certificados/` com um nome curto (ex.: `docker-fundamentos.pdf`).
2. No `index.html`, duplique uma linha `<li data-area="...">` da lista `cert-list` e ajuste nome, horas, data e link.
   Áreas: `ia`, `dev`, `dados`, `infra`.
3. Atualize o total de certificados e horas no texto da seção.

## Licença

O **código** deste site (HTML, CSS, JavaScript e o workflow de deploy) está sob a licença MIT. Veja [`LICENSE`](LICENSE).

O **conteúdo pessoal** não está coberto pela licença MIT e continua sendo de Weslley Larroza, com todos os direitos reservados:

- textos sobre trajetória, projetos e serviços;
- o currículo em `cv/`;
- os certificados em `certificados/`;
- as imagens em `assets/img/` (prints dos projetos, `og.png` e ícones).

Você pode usar o código como base para o seu próprio site, desde que troque esse conteúdo pelo seu.

As fontes em `assets/fonts/` (Bricolage Grotesque e Instrument Sans) seguem a própria licença, a SIL Open Font License, incluída na mesma pasta.
