# GameTrack 1.0 — checklist de lançamento

Como usar: cada item é **feito** ou **não**. Não marque feito sem evidência (print, URL, ID de produto, ticket da Apple/Google, build number).  
Se não der pra verificar agora, deixe `[ ]` e leia a nota.

**O que este arquivo NÃO é:** status inventado. A coluna “Nota da auditoria” descreve o que foi visto em 2026-09-13 no checkout `diaselegaletalvez/gametrack-app` (PWA export de 2026-07-03) + glance público em `gametrack-site` e `gametrack-admin`. O repo-fonte Expo (`diaselegaletalvez/gametrack` / `~/projetos/gametrack`) **não estava neste checkout**.

**Regra de produto:** qualquer `FEATURES` que hoje é `false` **permanece `false` em 1.0**. Pet trading **não** entra. Sem mudanças de código neste arquivo.

---

## 1. Caminho de pagamento — TRAVADO (CADE / iOS Brasil)

Decisão de Dias (2026-09-13), não negociar no 1.0:

- iOS Brasil = caminho CADE: **StoreKit External Purchases or Offers Entitlement** + **Apple IAP no mesmo ecrã** que InfinitePay, em **todo** ecrã de mercadoria/pagamento.
- Storefront **Brazil**, **iPhone**, **iOS 26.5+**.
- **Folha de disclosure** in-app obrigatória.
- Página do produto na App Store **não** pode mencionar compra no site nem pagamento alternativo.
- **Menor de 18** não recebe oferta out-of-app / website.
- Códigos: Guideline **3.1.1** proíbe license keys como unlock. Preferir **entitlement na conta após a compra**. Campo visível de código: **cortar se der**.
- Google Play: se InfinitePay ficar no Android, **inscrever user-choice / alternative billing**. Senão: só Play Billing (consumo) **ou** nenhum CTA de compra in-app.

### 1.1 Apple — entitlement, IAP, disclosure, storefront

- [ ] Entitlement **StoreKit External Purchases or Offers** pedido na Apple (número do ticket / data / estado: pending | approved | rejected).  
  *Nota: não há `StoreKit`, `StoreKit2`, `ExternalPurchase` nem `eas.projectId` no export PWA. EAS `e3973961` citado no briefing **não aparece** neste checkout.*
- [ ] Entitlement **aprovado** para o bundle id de produção (anexar print do Certificates, Identifiers & Profiles).
- [ ] App usa a API StoreKit External Purchase / Offers **só** no storefront Brazil, iPhone, iOS 26.5+ (matrix de teste: iPhone iOS 26.5+ BR = opções visíveis; outro país / iPad / iOS < 26.5 = só IAP ou sem InfinitePay — escrever o comportamento observado).
- [ ] Produto IAP de produção criado no App Store Connect (Product ID, tipo non-consumable lifetime, preço, estado Ready to Submit / Approved).  
  *Nota: o bundle 1.0.0 só chama `create-checkout` + InfinitePay. Não há IAP.*
- [ ] Um IAP por plano pago que o 1.0 vende (listar Product IDs ↔ `basic` / `premium` / `elite` / `familia` / `escolar` / `youtuber`). Planos que o 1.0 **não** vende: marcar CUT abaixo, não criar IAP.
- [ ] IAP de sandbox testa compra e restaura (StoreKit Testing / sandbox Apple ID). Print: recibo válido + plano ativo na conta.
- [ ] Todo ecrã de mercadoria/pagamento mostra **as duas opções no mesmo ecrã**: Apple IAP **e** InfinitePay. Inventário atual a auditar:
  - [ ] `/planos` (hoje: só botão “Assinar” → InfinitePay)
  - [ ] Profile modal “Gerenciar Plano”
  - [ ] PlanGate (“Análises é um recurso Premium”, controle parental, sugestões)
  - [ ] Qualquer outro CTA de upgrade / “Ver Planos”
- [ ] Folha de disclosure in-app (requisito External Purchase) aparece **antes** do fluxo InfinitePay. Texto final colado no PR de store / legal.  
  *Nota: não existe disclosure sheet no bundle.*
- [ ] Menor de 18 **não** vê / não consegue oferta InfinitePay / website / out-of-app. Critério: conta com idade &lt; 18 (ou sem idade) = só IAP ou nenhum buy CTA externo.  
  *Nota: signup do app é só email+senha; **não há** campo de nascimento no bundle. Site/privacidade falam em 13+ e data de nascimento — desalinhado.*
- [ ] Sem campo visível de código de ativação na build de loja (ou justificado por escrito se restar um fallback interno/admin).  
  *Nota atual (CUT se possível): Configurações tem “Ativar Código de Ativação”, placeholder `GT-PREMIUM-ABC123XY`, RPC `redeem_activation_code`. 3.1.1 trata isso como license key.*
- [ ] Após compra (IAP **ou** InfinitePay) o plano entra como **entitlement da conta** (`user_subscriptions` / equivalente), sem o utilizador colar código.
- [ ] Webhook InfinitePay + `payment-check` e o listener IAP (StoreKit) convergem no **mesmo** estado de plano. Teste: comprar pelos dois caminhos, mesma conta vê o mesmo plano.
- [ ] Copy in-app **não** diz “assinatura” / “Assinar” se o produto é lifetime. Critério: grep na build de loja por `Assinar`, `assinatura`, `Assinatura`.  
  *Nota atual (verbatim): botão “Assinar”; label “Plano de Assinatura”; Escolar `periodo: 'por ano'`.*
- [ ] Copy in-app **não** manda o utilizador ao website para comprar.  
  *Nota: o bundle não contém `gametrack.app.br`. Contém “o pagamento … acontece no navegador” + InfinitePay — isso é pagamento alternativo, não menção a site, mas tem de coexistir com IAP + disclosure.*

### 1.2 App Store Connect — página do produto

- [ ] Página do produto (PT-BR) lida do primeiro ao último campo: **zero** menções a compra no site, InfinitePay, “compre em gametrack.app.br”, “ative com código”, “pague fora do app”.
- [ ] Description / What’s New / Promotional Text / Keywords / Support URL notes **auditados** (colar a data da auditoria e o nome de quem leu).
- [ ] Screenshots e preview **não** mostram ecrã de código, URL de checkout, nem “compre no site”.
- [ ] Review Notes (só o reviewer vê) podem explicar CADE + entitlement + IAP lado a lado; **não** copiar isso para o texto público.

### 1.3 Google Play

Escolher **uma** linha e cumprir todas as caixas dessa linha:

**Linha A — InfinitePay permanece no Android**

- [ ] Programa Play **user choice billing / alternative billing** inscrito para o app (ID da inscrição / estado).
- [ ] Build Android mostra InfinitePay **e** Play Billing no mesmo ecrã de compra (requisitos atuais do programa).
- [ ] Disclosure / ecrãs do programa Play implementados e testados em conta de teste.

**Linha B — InfinitePay sai do Android**

- [ ] Play Billing (produtos lifetime / consumo conforme o plano) **ou**
- [ ] **Nenhum** CTA de compra in-app no Android (planos só informativos; compra só iOS / outro canal fora do APK).
- [ ] Grep na AAB: sem `create-checkout`, sem URL InfinitePay, sem “Assinar” que abre browser.

- [ ] Decisão A ou B escrita aqui: `________________` (data / quem).

### 1.4 Produção — códigos, trial, preços

- [ ] Códigos de teste / admin **desativados** em produção (`activation_codes.ativo = false` ou tabela vazia de códigos de QA). Critério: query no Supabase `gtcsjmcbvizdfnssufpw` devolve 0 códigos ativos de teste.
- [ ] Placeholder `GT-PREMIUM-ABC123XY` não é um código real (hoje é só placeholder — confirmar que nenhum código igual existe na tabela).
- [ ] Plano `trial` (10 dias) ou entra com IAP/oferta Apple correspondente, ou está CUT da UI de 1.0.
- [ ] Preços in-app = preços IAP = preços InfinitePay (mesmo valor por plano). Tabela a preencher na build de loja:

| Plano | Preço UI | Product ID IAP | Preço App Store BR | Preço InfinitePay |
|---|---|---|---|---|
| Basic | R$ 20 vitalício (bundle 2026-07-03) | | | |
| Premium | R$ 50 vitalício | | | |
| Elite | R$ 100 vitalício | | | |
| Família | R$ 75 vitalício | | | |
| Escolar | R$ 100 **por ano** (bundle) | | | |
| Youtuber | R$ 80 vitalício | | | |
| Trial | Grátis / 10 dias | | | |

- [ ] Escolar: ou vira lifetime alinhado aos outros, ou tem IAP auto-renewable + disclosure de subscrição. Hoje o briefing diz lifetime; o bundle diz “por ano”. Resolver **antes** de criar o IAP.

### 1.5 Copy de compra / ativação que existe hoje (verbatim, para auditar)

Não apagar esta lista até cada string ser reescrita ou cortada na build de loja.

**`/planos`**

- “O pagamento é seguro e acontece no navegador. Assim que o InfinitePay confirmar, seu plano é ativado automaticamente na sua conta.”
- “Assinar”
- “Gerando link…”
- “Não foi possível iniciar o pagamento, tente de novo.”

**Configurações (código — candidato a CUT)**

- “Código não chegou? Verifique sua pasta de spam ou entre em contato conosco. Os códigos são enviados automaticamente após confirmação do pagamento.”
- “Após completar seu pagamento, você receberá um código de ativação por email. Cole o código abaixo para ativar seu plano premium.”
- “Ativar Plano” / “Ativar Código de Ativação”
- “Cole o código que você recebeu por email para ativar seu plano.”
- Placeholder: `GT-PREMIUM-ABC123XY`

**`/pagamento-recebido`**

- “Confirmando seu pagamento…”
- “Pagamento em processamento” / texto InfinitePay “ainda não devolveu a confirmação final”
- “Se você pagou de verdade, seu plano será ativado automaticamente pelo webhook…”

**Outros**

- “Plano de Assinatura”
- “Análises é um recurso Premium” / “Faça upgrade do seu plano…”
- “Disponível apenas para assinantes Premium e Elite.”
- “Voltar para o Plano Grátis”

**Site (`gametrack-site`, 2026-07-01) — desalinhado e perigoso para a ficha da loja**

- FAQ: “Planos pagos … vêm mais pra frente — no lançamento você consegue usar de graça.”
- “Pagamento via InfinitePay e ativação por código chegam no lançamento.”
- Página do produto Apple **não** pode repetir InfinitePay / código / site. O site marketing também não deve contradizer a build (checkout **já existe** no PWA).

---

## 2. CUT do 1.0 (não ligar, não anunciar)

Tudo atrás de `FEATURES === false`, pet trading, e trabalho a meio. **Não marcar feito o “ligar”.** Marcar feito só o “continua desligado / fora da UI de loja”.

Valores atuais no bundle (`_expo/static/js/web/entry-01aabc19f0324aa621f72b5c81b39ad7.js`):

```js
FEATURES = {
  notificacoes: false,
  iaKiro: false,
  resumoSemanalIA: false,
  missoesCoop: false,
  trocaPets: false,
  uploadBanner: false,
  vincularContasJogos: false,
  seletorTema: false,
  horasControleParental: false,
}
```

Caminho-fonte do ficheiro FEATURES: **não está neste checkout** (PWA compilado). Procurar no repo Expo `constants/features.ts` ou `lib/features.ts` quando o source estiver disponível.

| Flag / item | Valor hoje | O que trava | 1.0 |
|---|---|---|---|
| `notificacoes` | false | Sino no drawer | CUT — [ ] continua false na build de loja |
| `iaKiro` | false | “Converse com o Kiro” | CUT — [ ] continua false |
| `resumoSemanalIA` | false | “Resumo Semanal da IA” | CUT — [ ] continua false |
| `missoesCoop` | false | Tab Cooperativas | CUT — [ ] continua false |
| `trocaPets` | false | Tabs de troca de pets | CUT — [ ] continua false |
| `uploadBanner` | false | “Carregar Banner” | CUT — [ ] continua false |
| `vincularContasJogos` | false | Steam / Xbox / PSN | CUT — [ ] continua false |
| `seletorTema` | false | Seletor / loja de temas | CUT — [ ] continua false |
| `horasControleParental` | false | Horas no perfil infantil | CUT — [ ] continua false |
| Pet trading | — | “Opções de Troca”; comunidade “Use “Enviar Pet” para trocar pets…” | CUT — [ ] texto/CTA de troca **ausente** na build de loja (hoje o texto da comunidade **ainda aparece**) |
| Steam / Xbox / PSN | — | “Integração com Steam, Xbox e PSN chega em uma próxima fase.” | CUT |
| Campo de código visível | — | ver secção 1 | CUT se possível — [ ] |
| Admin `ovos` / `contas` | placeholder | `gametrack-admin` “Em breve” | fora da loja (admin nunca vai à store) |

Features de plano com `soon: true` no bundle (não vender como prontas):

- [ ] “Dicas personalizadas por IA” (Premium)
- [ ] “Ideias e roteiros por IA” (Youtuber)
- [ ] “Análise de engajamento” (Youtuber)

---

## 3. Itens de rejeição de loja (os chatos)

### 3.1 Privacidade, dados, contacto, idade

- [ ] Política de privacidade **alcançável** num URL https estável (200, sem banner “RASCUNHO”, sem `[PLACEHOLDER]`).  
  *Visto: https://diaselegaletalvez.github.io/gametrack-site/privacidade.html está no ar **com** “⚠ RASCUNHO”, `[DATA]`, `[NOME DA EMPRESA]`, `[CNPJ]`, `[EMAIL DE SUPORTE]`, `[NOME DO DPO]`. `https://gametrack.app.br` devolveu HTTP 500 em 2026-09-13.*
- [ ] O mesmo URL está no App Store Connect **e** no Play Console **e** (se o 1.0 tiver ecrã legal) no app.  
  *Nota: o bundle do app **não** contém `privacidade`, `mailto:`, nem `gametrack.app.br`.*
- [ ] Declaração de recolha (App Privacy / Data safety) bate com o que o 1.0 **realmente** recolhe. Conferir uma a uma:
  - [ ] Email (login) — o app pede
  - [ ] Nome / gametag — no perfil, não no signup
  - [ ] Data de nascimento — política diz que sim; **signup do bundle não pede**
  - [ ] Foto de perfil — política diz; settings diz “contate o suporte”; upload de banner está CUT
  - [ ] Jogos / sessões / conquistas / pets — o utilizador introduz
  - [ ] Comunidade / mensagens
  - [ ] Identificador de dispositivo / logs de ecrãs — política afirma; **não verificado** neste export
  - [ ] Pagamento: cartão **não** no app (InfinitePay / Apple / Play)
- [ ] Age rating preenchido (provável 12+ / 13+). Site diz idade mínima **13** e &lt;18 precisa de responsável.  
  *Não há questionário de rating neste repo.*
- [ ] Contacto real (email que responde) na ficha da loja e no site.  
  *Hoje: `[EMAIL DE SUPORTE]` e `[EMAIL DE PRIVACIDADE]`.*
- [ ] Exclusão de conta **dentro do app** testada numa conta real: Configurações → Zona de Perigo → “Excluir Minha Conta” → Edge Function `delete-account` → sessão cai.  
  *Código existe. Teste logado **não** foi feito nesta auditoria. Site pede confirmação por senha; o invoke compilado é POST sem senha visível — alinhar docs e fluxo.*
- [ ] Página pública de exclusão sem placeholders: https://diaselegaletalvez.github.io/gametrack-site/exclusao-conta.html (ou o URL canónico).
- [ ] Termos no ar, sem RASCUNHO: `termos.html` do site.

### 3.2 Screenshots, ícone, first launch

- [ ] Screenshots iPhone nos tamanhos exigidos pela App Store na data do submit (6.7" e o que a Connect pedir).  
  *Neste repo: zero assets de loja. Site tem mock CSS “prévia ilustrativa — as telas reais chegam no lançamento”.*
- [ ] Screenshots **não** mostram flags CUT (troca de pets, Kiro, código de ativação, SQL “Fase 2”).
- [ ] Screenshots Play (telefone) nos tamanhos do console.
- [ ] Ícone / splash / nome “GameTrack” consistentes (bundle: `icon.png`, version `1.0.0`, slug `gametrack`).
- [ ] **Cold start sem conta:** app abre o login e **não crasha**.  
  *Web PWA https://diaselegaletalvez.github.io/gametrack-app/ — verificado: ecrã “Entrar na sua conta”. iOS/Android nativo: **não verificado** (sem projeto nativo neste checkout).*
- [ ] Sem caminho guest / “usar sem conta” (hoje não há). First launch = login. Confirmar que isso é aceite (app com conta obrigatória: exclusão in-app já existe).

### 3.3 Builds e identidade

- [ ] EAS project `e3973961` (briefing) está ligado ao app de produção.  
  *Ausente do manifest exportado (`extra.router` só).*
- [ ] Bundle ID iOS / applicationId Android escritos aqui: `________________`
- [ ] Build de loja **não** é o PWA `gametrack-app` (esse repo é só GitHub Pages).
- [ ] Supabase produção = `gtcsjmcbvizdfnssufpw` (está no PWA). Confirmar que a build nativa aponta para o mesmo e que anon key de prod é a de prod.

---

## 4. O que o 1.0 inclui (verificar e2e na build de loja)

Marcar só depois de um humano (ou agente com browser/device) percorrer o fluxo.

| Superfície | Critério de “funciona” | Nota da auditoria |
|---|---|---|
| [ ] Login / cadastro / “Esqueci minha senha” | Email+senha; reset envia email | Existe no bundle. Signup **não** pede nome/gametag/nascimento (site diz que pede). |
| [ ] Painel | Abre logado, sem crash | Existe |
| [ ] Meus Jogos + `/jogo-form` | CRUD + sessão de horas | Existe |
| [ ] Painel de Jogos | Catálogo → biblioteca | Empty state ainda diz “Rode o SQL da Fase 2” se a tabela estiver vazia |
| [ ] Favoritos | Marcar / listar | Existe |
| [ ] Conquistas + form | Criar / listar | Existe |
| [ ] Análises | Gate de plano `analises` | Copy de upgrade tem de cumprir secção 1 |
| [ ] Loja de pontos | `purchase_shop_item` | Empty: “Loja vazia. Rode o SQL da Fase 2.” |
| [ ] Meus Pets | Coleção só (sem troca) | Empty: SQL `010_indice_pets.sql` |
| [ ] Missões | Solo only | Coop CUT |
| [ ] Controle parental | Gate `controle_parental` | Horas CUT |
| [ ] Comunidade | Amigos / mensagens | CTA “Enviar Pet” ainda no texto |
| [ ] Sugestões | Gate de plano; IA “em breve” não vendida como pronta | |
| [ ] Planos + pagamento | Cumprir **secção 1** | Hoje só InfinitePay |
| [ ] Configurações | Perfil, downgrade `set_self_plan`, exclusão | Código de ativação: ver 1.1 |
| [ ] Exportar dados | Botão do painel funciona | Não testado |

RPCs / functions vistas no bundle: `redeem_activation_code`, `set_self_plan`, `start_user_mission`, `claim_user_mission`, `purchase_shop_item`, `create-checkout`, `payment-check`, `delete-account`.

---

## 5. Meio-feito que a build de loja não pode mostrar

- [ ] Sumir “Loja vazia. Rode o SQL da Fase 2.”
- [ ] Sumir “Catálogo vazio. Rode o SQL da Fase 2.”
- [ ] Sumir “Catálogo vazio. Rode o SQL `010_indice_pets.sql` no Supabase.”
- [ ] Catálogo / loja / pets **com dados de produção** (ou empty state para utilizador, sem SQL).
- [ ] Sumir “Use “Enviar Pet” para trocar pets com seus amigos!”
- [ ] “Painel de Testes Administrativo” / “Apenas para Administradores:” invisível em conta não-admin **e** ausente de screenshots.
- [ ] Site FAQ / planos alinhados com pagamento TRAVADO (secção 1) e com o que o 1.0 realmente vende.
- [ ] `gametrack.app.br` responde 200 com o site final (2026-09-13: HTTP 500).

---

## 6. Repos e o que esta auditoria não viu

| Repo | Neste checkout? | Último commit visto | Uso |
|---|---|---|---|
| `diaselegaletalvez/gametrack-app` | sim | 2026-07-03 | PWA export — **não** é o binário da loja |
| `diaselegaletalvez/gametrack` | não | — | 404 no GitHub; admin README aponta `~/projetos/gametrack` |
| `diaselegaletalvez/gametrack-admin` | não (glance) | 2026-07-01 | Interno; gera códigos; **não** vai à store |
| `diaselegaletalvez/gametrack-site` | não (glance) | 2026-07-01 | Privacidade / termos / suporte / exclusão — todos RASCUNHO |

**Intocado desde julho de 2026 (neste checkout):** *todo* o `gametrack-app` (único histórico = 2026-07-03). Não há `git blame` de `app/(drawer)/planos.tsx` etc. porque o source não está aqui.

Não verificado (deixar `[ ]` até haver device / App Store Connect / Play Console / source):

- Crash nativo first launch
- Entitlement Apple e IAP
- Inscrição Play alternative billing
- Screenshots nos tamanhos certos
- Age rating questionnaire
- Emails de suporte reais
- Códigos ativos em produção no Supabase
- Checkout InfinitePay e2e nesta sessão (briefing diz que já funciona; não re-testado aqui)

---

## 7. Ordem mínima para submeter

1. Fechar **secção 1** (sem isto a 3.1.1 / CADE / Play derruba o review).
2. Cortar ou esconder código visível; entitlement de conta após compra.
3. Legal no ar sem placeholders; contacto real; exclusão in-app testada.
4. Privacy nutrition / Data safety alinhados ao 1.0 real.
5. Screenshots sem CUT e sem checkout/site.
6. Página do produto Apple **sem** InfinitePay / site / códigos.
7. Flags FEATURES todas false na build que sobe.
8. Cold start sem conta = login, sem crash, iPhone iOS 26.5+ storefront BR.
)
