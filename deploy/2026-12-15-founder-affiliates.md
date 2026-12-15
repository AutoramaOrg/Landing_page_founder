# Afiliados dos Pacotes de Fundador — 15/12/2026

Publicação autorizada em Produção. O piloto concede 5% de desconto por código e aplica 15%, 20% ou 25% ao total elegível do mês de cada criador. O cadastro, o fechamento e o registro do repasse ficam em [Afiliados no painel admin](https://admin.horsepower-studio.com/dashboard/affiliates).

| Componente | Versão publicada |
| --- | --- |
| Landing | `242175586d2c9c0c03ceac8e8d7538d7dedfaaa6` |
| Painel admin | `92973572df26f68e87bce35fffafaf010ca36774` |
| Supabase | `ab8cb98555d808804166313f45c8cf52f15a92e5` |
| Migração | `20261215195732_founder_affiliates` |
| Edge Function | `infinitepay-create-checkout` |

## Publicação e validação

- A migração isolada foi aplicada somente ao projeto Supabase de Produção `nmenoqjgjtrpvowguvlg`. O teste SQL com rollback passou em Produção para os níveis de 19, 20, 49 e 50 vendas, virada de mês, idempotência, acesso administrativo e estornos.
- A função confirmou cotação de R$ 49 sem desconto, rejeitou código inválido com HTTP 422 e origem indevida com HTTP 403.
- O painel ficou saudável às 17h20 de Brasília. A rota, o login e o módulo de afiliados responderam pela borda. O fluxo de cadastro, fechamento e repasse foi exercitado anteriormente no navegador local com API simulada.
- A landing ficou saudável às 17h22 de Brasília. Uma primeira verificação procurava a grafia acentuada em um asset minificado e acionou a reversão. A segunda publicação usou a mesma imagem e corrigiu a verificação.
- Landing, Estabelecimentos, painel e site principal responderam HTTP 200. O APK respondeu HTTP 200 ao HEAD com 287.120.020 bytes. POST e acesso a arquivo oculto na landing retornaram HTTP 403. Os dois containers ficaram saudáveis e com zero reinicializações. O arquivo Caddy preservou o SHA-256 `58a30ccc876b253b45935cbdda501d4470234df81b45ec9ef475483793f7f85a`.

- No teste público pelo navegador, os três pacotes estavam habilitados. O código temporário reduziu o Bronze para R$ 46,55 na landing e na InfinitePay. O Supabase registrou o pedido pendente de 4.655 centavos no afiliado correto. O pedido e o criador temporários foram removidos. A validação terminou antes de qualquer pagamento.

## Artefatos e reversão

- Landing em `/home/yandias/autorama-founder/releases/242175586d2c9c0c03ceac8e8d7538d7dedfaaa6`. SHA-256 do pacote `92b9bf833f002032b407415680e2fbfdef9a6bc5e02b60b87fb9f7adf9eab434`. Imagem `sha256:15024d308e959d9915916a1d975cd96180ae4572dd9258da088997a3d2f4e6ba`. Build com `VITE_CHECKOUT_ENABLED=true`, `VITE_SUPABASE_PROJECT_REF=nmenoqjgjtrpvowguvlg` e `VITE_FOUNDER_AFFILIATES_ENABLED=true`.
- Painel em `/home/yandias/autorama-dashboard/releases/affiliates-20261215-92973572df26f68e87bce35fffafaf010ca36774`. SHA-256 do pacote `5835e8504ba28a0a0725263090a987b2e1f6de4b70faf344e37c3efb869463a6`. Imagem `sha256:61f450aae48fdf35c5ba0aaed3e8a1ec18c6f0831c64ca7141b03cf387860407`.
- Backup da landing em `/home/yandias/autorama-founder/backups/affiliates-20261215`. Para reverter, recriar somente `landing` com o Compose de `/home/yandias/autorama-founder/releases/9b17a30da0bc99e027bab893d9969378ac4bcd07/deploy/compose.yaml`, `FOUNDER_IMAGE=sha256:d1319aadb2146f3e8cb49804dc345e166165fab422e990c5fcd7838e01f31aa7`, a rede `horsepower-studio_default` e o diretório de downloads existente.
- Backup do painel em `/home/yandias/backups/autorama-dashboard/affiliates-20261215`, com o arquivo `public-config.tar.gz` verificado e a imagem anterior preservada em `autorama/dashboard-angular:rollback-affiliates-20261215`. Para reverter, restaurar `public` do backup e recriar somente `autorama-dashboard` conforme seu perfil.
- O backup lógico do checkout foi cifrado na estação de publicação e depois conferido por decifragem. O backup de código da função anterior foi obtido do Supabase e conferido com a base Git. Se necessário, reimplantar somente a função anterior, depois de remover a oferta de códigos da landing. Preservar a migração e os pedidos existentes.
