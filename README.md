# Catálogo com a Fake Store API

Aplicativo de uma atividade de desenvolvimento mobile com Ionic e Angular. Consulta produtos da Fake Store API e permite navegar entre itens, listar o catálogo, buscar e filtrar por categoria.

O app é organizado em abas. A consulta fica em `src/app/services/produtos.service.ts`; o modelo dos dados está em `src/app/models/produto.ts`.

## Executar

Use uma versão de Node compatível com Angular 18.

```bash
npm ci
npm run ng -- serve
```

Abra `http://localhost:4200`.

```bash
npm run ng -- build
```

O build é gerado em `www/`. Os scripts `start` e `build` usam a CLI Ionic, que precisa ser instalada separadamente; os comandos acima usam a CLI Angular do próprio projeto.

A URL dos produtos fica em `src/environments/environment.ts`. Os dados são mantidos em memória durante o uso do aplicativo; este projeto não tem checkout ou pagamento.
