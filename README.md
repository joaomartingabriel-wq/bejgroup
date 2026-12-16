# BEJ Group — Site institucional

Site institucional da **BEJ Group**, gráfica e editora premium de Porto Alegre/RS.

| | |
|---|---|
| **Produção** | https://www.bejgroup.com.br |
| **Cliente** | BEJ Group |
| **Responsável** | Martin Base |
| **Status** | Em produção |

## Stack

- HTML, CSS e JavaScript puros, sem etapa de build
- [Decap CMS](https://decapcms.org/) com autenticação via DecapBridge, para o cliente editar o conteúdo
- Deploy automático a cada push na branch `main`

## Estrutura

```
index.html          Página única do site
_data/site.json     Conteúdo editável (dados da empresa, textos, contatos)
admin/index.html    Painel de edição, acessível em /admin
admin/config.yml    Campos editáveis do painel e configuração do Decap CMS
```

## Como editar o conteúdo

1. Acesse `https://www.bejgroup.com.br/admin` e faça login.
2. Edite os campos em **Empresa → Dados Gerais da Empresa**.
3. Salve: a alteração vira um rascunho (`editorial_workflow`) e só vai ao ar depois de aprovada.

Também dá para editar `_data/site.json` direto no GitHub; o site republica sozinho.

## Fluxo de trabalho

- `main` é a branch de produção: tudo o que entra nela vai ao ar.
- Mudanças de código entram por pull request.
- Arquivos de design, briefing e materiais do cliente ficam no Google Drive, em `01_Agencia/01_Clientes/BEJ Group`. Este repositório guarda só o código.
