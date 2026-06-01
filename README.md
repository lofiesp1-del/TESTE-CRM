# CRM — Pipeline de Vendas

CRM simples com pipeline Kanban para gestão de leads e oportunidades de vendas.

## Funcionalidades

- Pipeline Kanban com 5 etapas: Prospecção → Qualificação → Proposta → Negociação → Fechamento
- Arrastar e soltar cards entre colunas
- Cadastro e edição de leads
- Filtro de busca por nome ou empresa
- Temperatura do lead: 🔥 Quente / 🌤 Morno / ❄️ Frio
- Resumo com total de leads, volume e fechamentos
- **Webhook automático** disparado sempre que um lead for marcado como ❄️ Frio

## Como usar

Abra o arquivo `index.html` diretamente no navegador — não precisa de servidor ou dependências.

## Webhook

Quando um lead é criado ou editado com temperatura **Frio**, o sistema dispara automaticamente um `POST` para o endpoint configurado com o seguinte payload:

```json
{
  "evento": "lead_frio",
  "id": 1,
  "nome": "Nome do Lead",
  "empresa": "Empresa",
  "valor": 5000,
  "estagio": "Qualificação",
  "data": "01/06",
  "timestamp": "2026-06-01T12:00:00.000Z"
}
```

Para alterar o endpoint, edite a constante `WEBHOOK_URL` no início do script em `index.html`.

## Deploy

Você pode hospedar gratuitamente arrastando o `index.html` para [Netlify Drop](https://app.netlify.com/drop) ou ativando o **GitHub Pages** neste repositório:

1. Vá em **Settings → Pages**
2. Em *Source*, selecione `main` / `root`
3. Salve — sua URL estará disponível em `https://<seu-usuario>.github.io/<nome-do-repo>`
