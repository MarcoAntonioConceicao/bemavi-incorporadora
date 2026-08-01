# Bemavi Incorporadora — Site e gestor de empreendimentos

Site institucional da **Bemavi Incorporadora**, incorporadora do Grupo Fontanive com atuação em Curitiba e no litoral de Santa Catarina, desenvolvido durante minha atuação na **Quax Websites**.

🔗 **Site no ar:** [bemavi.com.br](https://bemavi.com.br)

![Home da Bemavi](docs/home.png)

---

## Sobre o projeto

A Bemavi tem um portfólio de empreendimentos em estágios diferentes — pré-lançamento, lançamento, obras e entregues. O site precisava apresentar esse catálogo de forma navegável e, principalmente, permitir que a equipe de marketing mantivesse tudo atualizado sozinha.

Empreendimento imobiliário muda de status o tempo todo. Se cada mudança dependesse de um desenvolvedor, o site estaria desatualizado em um mês. Por isso o foco do projeto foi **autonomia do cliente**.

## O que foi entregue

**Site público**
- Home com hero, sobre, catálogo de empreendimentos, região e depoimentos
- Catálogo com página individual por empreendimento: galeria, características, localização e estágio da obra
- Página da região, institucional e blog
- Trabalhe conosco com vagas e cadastro de candidatos
- Formulários de contato e newsletter, com todo contato virando lead registrado

**Painel administrativo**
- Empreendimentos com categorias, itens e tags
- Acompanhamento de estágio de obra
- Blog com categorias, banners e depoimentos
- Leads e newsletter
- Vagas e candidatos
- **Controle de páginas**: a equipe cria uma rota nova, define a URL e ajusta título e descrição para o Google, sem deploy
- Usuários com permissão por módulo e recuperação de senha

## Arquitetura

Arquitetura MVC em PHP construída sob medida:

```
Requisição
   → Front controller (URL amigável + sanitização de entrada)
      → Roteamento orientado a dados (permalink → controller)
         → Controller → Model → View
```

O roteamento é resolvido em banco. Cada página cadastrada carrega seu permalink, seu controller e seus metadados de SEO — é isso que permite criar páginas pelo painel. Rotas dinâmicas aceitam parâmetro, como `empreendimento/{permalink}` e `blog/{permalink}`.

## Destaques técnicos

| Área | Implementação |
|---|---|
| **Roteamento** | Orientado a dados, com rotas parametrizadas e metadados de SEO por página |
| **Catálogo** | Modelagem de empreendimentos com categorias, itens, tags e estágios de obra |
| **Leads** | Captura unificada dos formulários do site, registrada e gerenciada no painel |
| **Banco de dados** | Migrações SQL versionadas para evoluir o schema em produção com segurança |
| **Autenticação** | Login do painel com permissão por módulo e fluxo de recuperação de senha |
| **Performance** | Imagens em WebP, carregamento sob demanda e CSS próprio com variáveis |
| **SEO** | Sitemap e robots dinâmicos, metadados gerenciados pelo cliente |

## Stack

`PHP` · `MySQL` · `JavaScript` · `CSS3` · `Apache` · `WebP` · `Git`

---

## Sobre o código-fonte

Este repositório é um **case study**. O código não é público porque o projeto pertence ao cliente e o sistema está em produção — publicar o fonte de um site ativo, incluindo seu painel administrativo, exporia a aplicação sem benefício para ninguém.

Se você é recrutador ou tech lead e quiser conversar sobre as decisões técnicas, detalhes de implementação ou ver trechos específicos, é só me chamar.

---

## English summary

Corporate website and property manager for **Bemavi**, a real estate developer operating in Curitiba and the coast of Santa Catarina, Brazil. Built with a custom PHP MVC architecture and MySQL, the project centres on client autonomy: routing is resolved from the database, so the marketing team creates new pages, sets URLs and manages SEO metadata directly from the admin panel with no deployment. Includes a property catalog with categories, tags and construction-stage tracking, unified lead capture from site forms, versioned SQL migrations for safe production schema changes, and module-level permissions with password recovery. Source code remains private: the project belongs to the client and the system is live in production.

---

**Marco Antônio da Conceição**
[LinkedIn](https://www.linkedin.com/in/marcoantonioconceicao/) · [GitHub](https://github.com/MarcoAntonioConceicao)
