# CNADV — Automações

Automações do escritório **Chrispim Nascimento Advogados** via n8n + Playwright.

## Workflows n8n

| Workflow | Descrição | Status |
|---|---|---|
| CNADV - Atividades → Trello | Busca atividades do DataJuri e cria cards no Trello a cada minuto | Produção |
| CNADV - Arquiva Cards Concluídos | Move cards concluídos para o board de arquivo morto (disparo manual) | Desativado |
| CNADV - Explorador DataJuri | Exploração e mapeamento da API DataJuri | Interno |
| CNADV - Auth DataJuri | Gera o token OAuth do DataJuri, usado pelo Explorador (login e senha não são versionados) | Interno |

## Infraestrutura

```
Trello (webhook)
      ↓
n8n (orquestração)
      ↓
playwright-api (automação de browser)
      ↓
DataJuri (sistema alvo)
```

| Serviço | Repositório |
|---|---|
| n8n workflows | este repo — `prod-workflow/` |
| Automação Playwright | [ragheria/playwright-api](https://github.com/ragheria/playwright-api) |

## Estrutura

```
prod-workflow/cnadv/   ← workflows exportados do n8n
```
