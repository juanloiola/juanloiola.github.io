# Portfólio — Juan Carlos Loiola

Site pessoal de portfólio de **Juan Carlos Loiola Pereira de Oliveira**, Analista de
Suporte Técnico N2 Sênior em Brasília/DF, em transição para desenvolvimento,
infraestrutura e cibersegurança defensiva (Blue Team/SOC).

Publicado com GitHub Pages a partir deste repositório (`juanloiola.github.io`).

- GitHub: https://github.com/juanloiola
- LinkedIn: https://www.linkedin.com/in/juan-carlos-8578252b3

## Estrutura

```
.
├── index.html                              # página principal (hero, sobre, stack, projetos, artigos, formação, contato)
├── posts/
│   ├── automacao-sla-python.html           # artigo: automação de SLA no suporte com Python
│   └── deteccao-forca-bruta-logs.html      # artigo: detecção de força bruta em logs
└── README.md                               # este arquivo
```

É um site estático, sem frameworks e sem etapa de build: HTML com CSS embutido em
cada página, tema escuro e layout responsivo. Os projetos linkados são projetos de
estudo, descritos como tal na página.

## Como editar

1. **Texto da home:** edite `index.html` diretamente. As seções estão marcadas com
   comentários de `id` (`#sobre`, `#stack`, `#projetos`, `#artigos`, `#formacao`,
   `#contato`), o que facilita achar cada bloco.
2. **Novo artigo:** copie um arquivo de `posts/`, troque título e conteúdo mantendo
   o mesmo CSS, e adicione um card para ele na seção `#artigos` do `index.html`.
3. **Novo projeto:** adicione um card na seção `#projetos` do `index.html` seguindo
   o padrão dos existentes (tag de área, título, descrição, stack e link do GitHub).
4. **Cores e estilo:** as variáveis no topo do `<style>` do `index.html`
   (`--bg`, `--card`, `--accent` etc.) controlam o tema inteiro.

Depois de editar, basta fazer commit e push na branch principal: o GitHub Pages
republica o site automaticamente em alguns minutos.

## Como testar localmente

Abra o `index.html` direto no navegador ou sirva a pasta com um servidor simples:

```bash
python -m http.server 8000
# depois acesse http://localhost:8000
```
