# Checkout InfinitePay

## Estado atual

- **Status:** ativo no ambiente de Desenvolvimento para homologação.
- **Código da landing:** `src/App.jsx` coleta o e-mail e `src/checkout.js` chama as Edge Functions.
- **Backend:** repositório irmão `../autorama-supabase`.
- **Desenvolvimento local:** Autorama Desenvolvimento (`wqzcimuetknagejrkuqh`).
- **Build público:** exclusivo para Autorama Producao (`nmenoqjgjtrpvowguvlg`), compras desativadas por padrão.
- **Produção remota:** checkout ainda não instalado; ver `PROJECT_PROFILE.md` e `deploy/RUNBOOK.md` na raiz.
- **Recebedor aprovado:** `$power-horse-p86`; configuração remota de Produção ainda pendente.
- **Catálogo local:** Bronze R$ 49, Prata R$ 89, Ouro R$ 149. Desenvolvimento remoto ainda usa Bronze R$ 1 até novo deploy.

Ao escolher Bronze, Prata ou Ouro, a página abre um modal e solicita um e-mail válido. O cliente envia
`{ package_id, email }`; preço, catálogo, credenciais e criação do pedido ficam no backend. A resposta
só é aceita quando contém uma URL HTTPS de um host exato da InfinitePay.

Depois do pagamento, os parâmetros de retorno não são tratados como prova. A landing chama
`founder-payment-status`, que consulta a InfinitePay antes de exibir a confirmação.

O código local exige booleanos literais de sucesso/pagamento e valor inteiro exato do pedido na
resposta autoritativa; ausência de valor é rejeitada. Esse endurecimento ainda não foi publicado.
Contrato conferido na [documentação oficial](https://www.infinitepay.io/checkout-documentacao).

## Piloto de afiliados

O checkout local ligado ao Supabase Dev aceita o parâmetro `ref` e mostra o campo opcional
**Código do criador**. O primeiro envio com código solicita uma cotação sem criar pedido.
O segundo envia `creator_code` e `quoted_amount`. O servidor consulta novamente o código ativo
e usa o próprio catálogo para aplicar 5% de desconto. O valor descontado e o ID do afiliado
ficam no pedido. O retorno e o webhook continuam verificando o valor exato no provedor.

O painel admin em `autorama-site2`, rota `/dashboard/affiliates`, gerencia os códigos e os
fechamentos. Cada pedido confirmado conta uma vez, no mês da confirmação em São Paulo.
O percentual final sobre o total pago pelos pedidos elegíveis é 15% para 1–19 vendas,
20% para 20–49 e 25% a partir de 50. A apuração arredonda para centavos no total do mês.
Após o fim do mês, o fechamento manual congela o valor. A equipe registra o repasse com a
referência do comprovante e pode registrar um estorno integral já confirmado no provedor.
Um estorno anterior ao fechamento retira a venda e seu valor do cálculo. Um estorno posterior
gera ajuste no mês em que é registrado e eventual saldo negativo passa ao mês seguinte.

Banco e permissões ficam na migração `20261215195732_founder_affiliates.sql` do
`autorama-supabase`. O teste `supabase/tests/founder_affiliates.sql` usa transação com rollback
e deve ser executado em Dev antes do primeiro fechamento. O teste de checkout com provedor
simulado roda com `node --test scripts/founder-checkout.test.mjs scripts/founder-payment-security.test.mjs`.

Em 15/12/2026, a migração e a função `infinitepay-create-checkout` foram publicadas em Dev.
O teste transacional aprovou acesso administrativo, faixas, virada de mês, fechamento, repasse
e estornos. A landing local exibiu R$ 46,55 para o Bronze com código válido e a InfinitePay
gerou o link. O pedido temporário ficou pendente e foi removido após a verificação.
O cadastro e o fechamento foram exercitados no navegador do painel local com respostas
simuladas. A confirmação de pagamento foi coberta por testes com provedor simulado.

O piloto foi ativado em Produção em 15/12/2026. A migração e a função de checkout foram
promovidas antes da landing. O campo público depende de `VITE_FOUNDER_AFFILIATES_ENABLED=true` no build.
Para suspender o piloto preservando o histórico, desative os códigos no painel e retire
a flag do próximo build. Pedidos iniciados antes da desativação mantêm sua atribuição.

`VITE_CHECKOUT_ENABLED=true` libera a UI após homologação; não é controle de acesso do backend.
Não enviar valores ou credenciais em `VITE_*`. O modal não promete notificação por e-mail enquanto
Resend não foi validado; entrega manual ainda exige rotina operacional antes de abrir vendas.

## Segurança

Não há credenciais da InfinitePay na landing. Chaves, InfiniteTag e URLs de retorno pertencem aos
secrets das Edge Functions do Supabase e não ao navegador. As origens permitidas são controladas por
`FOUNDER_ALLOWED_ORIGINS`.

O envio de e-mails via Resend permanece desabilitado no Desenvolvimento enquanto `RESEND_API_KEY` não
for configurada. A ausência dessa integração não reverte um pagamento já confirmado; a tentativa fica
registrada para tratamento operacional.

## Validação

- `npm run build` executado com sucesso em `2026-09-08`.
- `node --test scripts/founder-checkout.test.mjs` no backend: 4 testes aprovados.
- `deno check` nas três Edge Functions: aprovado.
- Funções publicadas no projeto de Desenvolvimento em `2026-09-08`: `infinitepay-create-checkout`,
  `infinitepay-webhook` e `founder-payment-status`.
- Smoke remoto: pacote Bronze com e-mail sintético retornou HTTP 200, CORS correto e host
  `checkout.infinitepay.io`.
- E2E no navegador: botão Bronze → modal → e-mail sintético → checkout InfinitePay carregado. Nenhum
  pagamento foi efetuado.

#integracoes #infinitepay #checkout
