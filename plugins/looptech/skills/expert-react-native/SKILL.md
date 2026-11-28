---
name: expert-react-native
description: Disciplina de ENGENHARIA de apps nativos iOS/Android em React Native + Expo + TypeScript (não trata de UX/interação — isso é expert-frontend-native) — dependência nativa via expo install, CNG + config plugins (nunca editar ios/android gerados), Expo Router com rotas finas e params validados, hooks isolados e testáveis, TypeScript strict sem deep import, listas virtualizadas e animação na UI thread, testes jest-expo + React Native Testing Library (ByRole/ByLabelText), E2E Maestro em build instalado cobrindo cada /goal de UI, bundle tratado como público, token em armazenamento seguro, deep link como input não confiável, OTA só em runtime compatível. Carregue ao trabalhar em sub-projeto React Native/Expo (package.json com expo ou react-native). Despachada pelo workflow-dev junto com expert-frontend-native; comandos vêm do Project Profile.
---

# expert-react-native — Engenharia React Native + Expo + TypeScript

Skill agnóstica de produto. Cobre **só engenharia** de app nativo: projeto Expo,
arquitetura de telas/componentes, tipagem, performance, testes e segurança em princípio.
**UX, convenções de plataforma, gestos, safe areas, teclado, acessibilidade de leitor de
tela e qualquer decisão de interação vivem em `expert-frontend-native`** — o
`workflow-dev` despacha essa skill de UX **junto** com esta, resolvida por área via o
Project Profile (`ux_default` / `ux_overrides`) do `CLAUDE.md` / `AGENTS.md` do projeto.

Fatos concretos (gerenciador de pacotes, comandos de teste/lint/build/E2E, perfis de
build, canais de update, bundle identifiers, se `ios/`/`android/` são versionados, Design
System) **não** vivem aqui — vêm do Project Profile e das skills/regras locais do
projeto. Esta skill carrega a disciplina; o Profile carrega os fatos.

---

## Fonte de verdade da API

A Expo SDK e o React Native mudam a cada release; memória de SDK antiga gera código que
não compila ou usa API removida.

- A versão que vale é a de `expo` (e `react-native`) no `package.json` do sub-projeto.
  API, config e breaking changes: doc **daquela** versão em `docs.expo.dev` (toda página
  aceita sufixo `.md`; mapa em `https://docs.expo.dev/llms.txt`) e o changelog da SDK.
  Não use API de memória quando a doc da versão está a uma leitura de distância.
- Skills oficiais da Expo (`expo/skills` — ex.: `expo-router`, `expo-data-fetching`,
  `expo-animation`, `expo-module`, `expo-upgrade`, `eas-update`), se instaladas no host,
  são referência de API. Conflito: **Profile > esta skill > skill da Expo**. Skills
  `eas-*` dependem de serviço pago — só quando o Profile declara EAS.
- Upgrade de SDK é **task própria**, com `/goal` próprio — nunca embutido numa feature.

---

## Projeto, dependências e camada nativa

- **Dependência via `npx expo install <pkg>`** (ou o equivalente do gerenciador do
  Profile) — alinha a versão à SDK. `npm install` cru com versão chutada em pacote nativo
  é bug latente. Antes do PR: `npx expo install --check` e `npx expo-doctor` limpos
  (comando `doctor` do Profile).
- **CNG (Continuous Native Generation):** quando `ios/`/`android/` são gerados por
  `npx expo prebuild` (não versionados, ou assim declarados no Profile), toda mudança
  nativa passa por app config (`app.json` / `app.config.ts`) + **config plugin**. Edição
  manual em pasta gerada some no próximo prebuild. Projeto com nativo versionado (bare):
  o Profile declara, e diff nativo é revisado como código.
- **Nova Arquitetura é a única** em SDK atual: dependência nova precisa suportá-la.
  Sem suporte = não entra; procure módulo Expo ou alternativa mantida.
- **Módulo nativo próprio:** Expo Modules API (Swift/Kotlin) com contrato TS tipado.
  Nunca bridge legado.
- **Expo Go não é o runtime do app** quando há módulo nativo fora dele — use
  development build (`expo-dev-client`). "Funcionou no Expo Go" não prova nada nesse caso.
- **Mudança nativa = binário novo.** Dependência nativa, permissão, config plugin, ícone,
  splash, entitlement ou `runtimeVersion` alterados exigem build nativo novo; nunca são
  entregues por update OTA.

---

## Arquitetura de telas, componentes e desacoplamento

- **Arquivo de rota fino.** Rotas/layouts do Expo Router só montam a tela; a tela e sua
  lógica vivem fora do diretório de rotas (estrutura concreta vem das skills locais do
  projeto). Rota gorda acopla navegação a regra de negócio e não se testa isolada.
- **Navegação tipada:** `href` / `router.push` com typed routes quando o projeto as
  habilita — string de rota montada à mão é proibida nesse caso.
- **Params de rota são input externo** (`string | string[]`, vindos de deep link,
  notificação ou outro app): parse + validação por schema antes de usar.
- Componentes pequenos, responsabilidade única; apresentação separada de dados.
- **Hooks isolados e testáveis**: lógica com estado/efeito em hook próprio, testável
  sem montar a árvore de navegação.
- **Camada de dados isolada** (client/service/hook de dados, ou a lib do projeto como
  React Query): rede nunca dentro de componente de apresentação. Estado de servidor
  (cache, retry, offline) mora nessa camada, não espalhado em `useState`.
- **Código específico de plataforma só na borda:** `Platform.select` / arquivos
  `.ios.tsx` / `.android.tsx` isolando a diferença; lógica comum não ramifica por
  plataforma em todo lugar.
- Estado global só para o que é realmente cross-tela; o resto fica local.

---

## Performance (engenharia)

A JS thread é única e o dispositivo é mais lento que o do dev. Meça em build de
release, nunca em dev (dev é lento por definição).

- **Lista longa ou de tamanho não limitado = lista virtualizada** (`FlatList` /
  `SectionList` com `keyExtractor` estável, ou a lista que o projeto adota). `ScrollView`
  + `.map` sobre dado remoto é bug de performance.
- **Imagens via `expo-image`** (cache, placeholder, dimensão definida).
- **Animação e gesto na UI thread** (Reanimated + Gesture Handler / worklets). Nunca
  animar com `setState` por frame.
- Nada de trabalho síncrono pesado no render ou durante interação; adie com
  `requestIdleCallback` (`InteractionManager` foi removido do RN). Memoização onde o
  profiler mostra custo, ou React Compiler quando o projeto o habilita.
- **Startup:** splash controlada (`expo-splash-screen`) só até fontes/estado crítico;
  nunca segure a splash esperando rede.
- Profiling com React Native DevTools; afirmar ganho de performance sem medida é
  inválido.

---

## TypeScript

- **Strict mode** é a primeira linha de defesa — typecheck trava o gate, não só o lint.
- **Strict TypeScript API do React Native:** sem deep import de
  `react-native/Libraries/*`; refs com os tipos de instância do RN. O opt-out
  `react-native-legacy-deep-imports` no `tsconfig` só com ticket de migração.
- **Sem `any`** sem comentário explicando por quê — prefira tipo próprio ou `unknown`
  com narrowing. Params de rota, resposta de rede, payload de push e valor lido do
  storage entram como `unknown` e são validados.
- **Todo `catch` tipa o erro** — `catch (e: unknown)` + narrowing.
- **Sem `@ts-ignore` / `@ts-expect-error`** sem referência a ticket de follow-up.
- **Sem `console.log`** em código de produção — em release ele vai para o log do
  sistema (logcat/syslog), legível por quem tem o aparelho.

---

## Testes

| Camada | Tipo | Ferramenta |
|--------|------|------------|
| Lógica pura / hooks | Unit | Jest (preset `jest-expo`) |
| Componentes / telas | Component | Jest + [React Native Testing Library](https://callstack.github.io/react-native-testing-library/) |
| Cada `/goal` de produto de UI | E2E em build instalado (simulador/emulador) | [Maestro](https://docs.maestro.dev) |

- **Teste comportamento visível, não implementação.**
- **Queries por acessibilidade primeiro:** `ByRole` / `ByLabelText` / `ByText` — o que
  exige `accessibilityRole` / `accessibilityLabel` corretos, os mesmos que o leitor de
  tela usa. `testID` (RNTL `ByTestId`, Maestro `id:`) é último recurso.
- **Sem `react-test-renderer`** (deprecado, não suporta React 19+). Snapshot não prova
  `/goal`.
- **Mock no boundary:** rede (MSW ou equivalente do projeto) e módulos nativos (mocks
  do `jest-expo`). Nunca mockar o componente por dentro.
- **Maestro é obrigatório** para fluxo de UI novo. Flows no diretório do Profile
  (padrão `.maestro/`), comando em `commands.<stack>.e2e`. Não abra Detox/Appium em
  feature nova. Sem Maestro no repo: esta task o adiciona.
- O E2E roda contra **app instalado** (development build, perfil de build de E2E ou
  release local — o Profile diz qual), em **iOS e Android** quando o app publica nos
  dois. Plataforma não exercitada exige linha no `/plan` dizendo por quê.
- Cada `/goal` de UI tem um flow que o prova. Skip, flow fora da suíte ou passo com
  `optional: true` no caminho do `/goal` = `/goal` vermelho. Edge cases ficam no
  unit/component.
- Primeira ação de impl: `## /plan` (workflow-dev `plan-before-impl.md`).
- Comandos concretos vêm do Profile.

---

## Segurança em princípio

Regras de **engenharia transferíveis**; domínios, canais de update, provedores de auth
e chaves públicas concretas vêm do Project Profile.

- **O bundle é público.** Todo `EXPO_PUBLIC_*`, todo `extra` do app config e toda
  string no JS são extraíveis do app instalado. Nenhuma API key privada, token ou
  segredo no client — o que exige segredo passa pelo backend.
- **Credencial só em armazenamento seguro** (Keychain/Keystore via `expo-secure-store`
  ou o equivalente do projeto). Nunca token em AsyncStorage, MMKV sem criptografia ou
  arquivo. Logout apaga o que foi guardado.
- **Deep link, universal/App Link, param de rota e payload de push são input não
  confiável:** validar, e nunca disparar ação sensível (pagamento, troca de e-mail,
  login) só porque um link chegou. Scheme custom pode ser registrado por outro app —
  fluxo de auth usa universal/App Links verificados e OAuth/OIDC com PKCE.
- **Transporte:** HTTPS sempre. Sem exceção de ATS (`NSAllowsArbitraryLoads`) nem
  `usesCleartextTraffic` fora de build de desenvolvimento.
- **WebView** só carrega origem allowlisted; ponte `postMessage` valida origem e
  schema da mensagem; nunca injeta dado do usuário em `injectedJavaScript`.
- **Permissões mínimas:** só a que a feature usa, com texto de uso fiel no app config.
- **OTA (EAS Update ou equivalente):** update só chega a binário com `runtimeVersion`
  compatível (policy do Profile, ex. `fingerprint`); mudança nativa nunca vai por OTA.
  Publicar update em canal de produção, `eas submit` para loja, ou criar/rotacionar
  credencial de assinatura = deploy em produção → **só com OK humano explícito**.
- **Nunca logar token de autenticação ou PII** (console, analytics, crash report).
- **Backend é a autoridade de authz** — checagem de `role` no app é **só UX**. App
  instalado é ambiente hostil: qualquer gate só no client é contornável.

---

## Checklist de PR (App nativo — engenharia)

```
- [ ] Dependência nativa nova via `expo install`; `expo install --check` + `expo-doctor` limpos
- [ ] Nenhuma edição manual em `ios/`/`android/` gerados (CNG) — mudança nativa via app config/config plugin
- [ ] Mudança nativa sinalizada como "exige build novo" (não sai por OTA)
- [ ] Sem segredo em código, `EXPO_PUBLIC_*` ou app config; token em armazenamento seguro
- [ ] Params de rota / deep link / push validados antes de uso
- [ ] Gating de UI por role tem checagem de autorização correspondente na API
- [ ] Sem `any` / `@ts-ignore` sem justificativa; sem deep import `react-native/Libraries/*`
- [ ] Testes unit/component passam (comando do Project Profile)
- [ ] Maestro de cada `/goal` de UI passa em iOS e Android (ou plataforma ausente justificada no /plan), sem skip
- [ ] Lint limpo (comando do Project Profile)
- [ ] Typecheck limpo (comando do Project Profile)
- [ ] Build sucede (comando `build` do Project Profile)
```

---

## Red Flags

- Pacote nativo instalado fora de `expo install`, ou `expo-doctor` com erro commitado.
- Edição manual em `ios/`/`android/` num projeto CNG.
- Mudança nativa entregue (ou planejada) via update OTA.
- Segredo/API key privada em código, `EXPO_PUBLIC_*` ou `extra` do app config.
- Token de auth em AsyncStorage / storage sem criptografia.
- Param de rota ou deep link usado sem validação, ou disparando ação sensível direto.
- Exceção de ATS / cleartext habilitada em build de produção.
- `ScrollView` + `.map` sobre lista remota; animação via `setState` por frame.
- Deep import de `react-native/Libraries/*`; cast `any` ou `@ts-ignore` sem justificativa.
- `console.log` esquecido em código de produção; token ou PII em log.
- Checagem de role só no app, sem autorização correspondente no backend.
- Teste com `react-test-renderer`, snapshot como prova de `/goal`, ou acoplado a
  implementação interna.
- Fluxo de UI novo sem flow Maestro, ou `/goal` de UI fechado com skip / `optional`.
- `eas update` em canal de produção, `eas submit` ou mexer em credencial de assinatura
  sem OK humano.
- Upgrade de SDK escondido dentro de uma feature.

---

## Fora de escopo desta skill

Convenções iOS/Android, navegação e gestos, safe areas, teclado, alvos de toque,
acessibilidade de leitor de tela, Dynamic Type, modo escuro, permissões do ponto de vista
do usuário, estados offline — tudo isso é **UX/interação**, coberto por
`expert-frontend-native`, despachada pelo `workflow-dev` conforme a área do Project
Profile.

Publicação em loja, metadados, credenciais de assinatura e perfis/canais concretos vivem
no Project Profile e nas skills locais do projeto — e passam por OK humano.
