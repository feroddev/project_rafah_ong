# Projeto Rafah

Site institucional da **Projeto Rafah**, ONG que oferece apoio emocional e financeiro a pacientes e famílias em situação de vulnerabilidade. O projeto leva acolhimento, alegria e esperança a hospitais, abrigos e comunidades por meio de ações voluntárias.

## Site publicado

Após o deploy no GitHub Pages, o site fica disponível em:

**https://feroddev.github.io/project_rafah_ong/**

## Páginas

| Página | Arquivo | Descrição |
|--------|---------|-----------|
| Início | `index.html` | Hero, missão e carrossel de ações |
| Quem somos | `quem-somos.html` | História, missão e equipe |
| Ações | `acoes.html` | Hospitais parceiros e iniciativas |
| Depoimentos | `depoimentos.html` | Relatos de impacto |
| Seja voluntário | `voluntario.html` | Como participar como Rafah |
| Doar | `doar.html` | PIX e doação de itens |
| Admin | `admin.html` | Dashboard interno (não indexado) |

## Tecnologias

- HTML5 semântico
- CSS3 (design tokens, layout responsivo, acessibilidade)
- JavaScript vanilla (menu mobile e carrossel)
- Google Fonts: Poppins, DM Serif Display, Playfair Display

## Estrutura do projeto

```
Projeto_Rafah/
├── index.html
├── quem-somos.html
├── acoes.html
├── depoimentos.html
├── voluntario.html
├── doar.html
├── admin.html
├── style.css
├── assets/          # Logo, imagens do Instagram e mídia do site
├── public/          # Ícones, fotos e logos de parceiros
└── .github/
    └── workflows/
        └── deploy-pages.yml
```

## Executar localmente

Não há dependências nem build. Abra `index.html` no navegador ou use um servidor estático:

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Acesse `http://localhost:8080`.

## Deploy (GitHub Pages)

O deploy é automático via GitHub Actions ao fazer push na branch `main`.

### Primeira configuração (uma vez)

1. Acesse o repositório no GitHub: [feroddev/project_rafah_ong](https://github.com/feroddev/project_rafah_ong)
2. Aguarde o workflow **Deploy GitHub Pages** concluir em **Actions** (ele cria a branch `gh-pages`)
3. Vá em **Settings → Pages**
4. Em **Build and deployment**, selecione **Deploy from a branch**
5. Branch: **gh-pages** | Pasta: **/ (root)**
6. Salve — em alguns minutos o site ficará em `https://feroddev.github.io/project_rafah_ong/`

### Deploy manual

No GitHub: **Actions → Deploy GitHub Pages → Run workflow**.

## Contato e redes

- Instagram: [@projetorafah](https://www.instagram.com/projetorafah/)
- Facebook: [projetorafah](https://www.facebook.com/projetorafah/)
- WhatsApp: [31 99751-0829](https://wa.me/5531997510829)
- Bazar solidário: Rua Piauí, 164
- PIX (CNPJ): `58693669000196`

## Repositório

https://github.com/feroddev/project_rafah_ong

## Licença

Conteúdo e identidade visual pertencem ao Projeto Rafah. Consulte a organização antes de reutilizar materiais.
