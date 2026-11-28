---
name: expert-frontend-native
description: Disciplina de UI/UX/interação de APP NATIVO iOS/Android (agnóstica de produto; Design System e paleta concretos vêm do Project Profile). Convenções de plataforma (HIG no iOS, Material no Android, voltar do sistema sempre funcional), safe areas e telas de largura variável (tablet, dobrável, janela redimensionável), alvos ≥44pt/48dp, feedback e háptica, gesto nunca como único caminho, teclado que não cobre campo nem CTA, autofill, VoiceOver/TalkBack e Dynamic Type, modo claro/escuro, permissões pedidas no momento de uso, estados offline/loading/erro. Carregue (junto com expert-react-native) ao tocar áreas de app nativo no Project Profile (ux_default/ux_overrides). NÃO cobre arquitetura/TS/testes — isso é o eixo de engenharia (expert-react-native).
---

# Expert Frontend Native — UX de App Nativo (iOS + Android)

## Escopo desta skill

Esta skill cobre **só o eixo de UX/UI/interação de app nativo**. Ela **compõe** com a
skill de engenharia da stack (`expert-react-native`) — nunca a substitui.

- **Cobre:** convenções de plataforma, navegação e gestos, layout com safe areas,
  toque, teclado, acessibilidade de leitor de tela, aparência, performance percebida,
  offline, permissões e notificações do ponto de vista do usuário.
- **NÃO cobre:** arquitetura, TypeScript, testes, build, OTA ou segurança — isso é
  `expert-react-native`, carregada junto.
- **NÃO define** paleta, tokens, tipografia, nomes de componentes ou paths concretos —
  esses fatos vêm do Project Profile e das skills locais do projeto.

Mobile **web** (PWA) é `expert-frontend-pwa`: hover, `inputmode` e service worker não
se aplicam aqui; Keychain, voltar do sistema e prompt de permissão do SO não se aplicam
lá.

---

## 1. Convenção de plataforma primeiro

- **iOS segue as Human Interface Guidelines; Android segue Material.** O usuário espera
  o comportamento do sistema dele: stack nativa com swipe-back no iOS, tab bar nativa,
  sheets/modais nativos, action sheets, menus e date pickers do sistema. Controle custom
  imitando o do sistema só com decisão registrada no 2b.
- **Voltar do Android sempre funciona:** fecha sheet/modal/teclado antes de sair da
  tela; nunca é bloqueado sem motivo, e em fluxo com dado não salvo pede confirmação de
  descarte em vez de perder o dado.
- **iOS e Android podem divergir** onde a convenção diverge (posição de ação primária
  no header, estilo de diálogo, ícones). Uniformizar à força para "ficar igual" é
  decisão explícita, não default.
- Ícones e cores semânticas do sistema (SF Symbols / Material Symbols, cores que
  respondem a claro/escuro) quando o Design System permitir.

## 2. Layout, safe areas e largura variável

- **Safe areas em todas as bordas:** notch, Dynamic Island, home indicator, barra de
  gestos, recorte de câmera e insets horizontais (paisagem, dobráveis). Nunca padding
  fixo "para compensar a status bar".
- **Android edge-to-edge:** conteúdo desenha sob as barras do sistema com os insets
  aplicados; nada interativo fica atrás da barra de navegação.
- **Largura não é constante:** tablet, split view, dobráveis e janelas redimensionáveis
  existem — e trava de orientação pode não ter efeito. Layout reage à largura
  disponível (não ao modelo do aparelho) e não quebra ao redimensionar com a tela
  aberta.
- **Essencial acima da dobra:** ação primária visível sem scroll e ao alcance do
  polegar (metade inferior ou fixa) em telefone.

## 3. Toque, gestos e feedback

- **Alvo mínimo 44×44pt (iOS) / 48×48dp (Android)**, mesmo com visual menor — compense
  com `hitSlop`/padding.
- **Feedback imediato a todo toque:** estado pressionado visível; ripple no Android.
- **Háptica com parcimônia** (confirmação, seleção, erro) — nunca em todo toque, e
  sempre acompanhada de feedback visual.
- **Gesto nunca é o único caminho:** swipe-to-delete, long-press e pull têm alternativa
  visível (botão, menu) — leitor de tela e usuário que não descobre o gesto precisam
  chegar à mesma ação.
- **Gesto custom não disputa com gesto do sistema** (borda de voltar, home indicator,
  puxar notificações).

## 4. Teclado e formulários

- **Teclado nunca cobre o campo ativo nem o CTA**; tocar fora ou rolar dispensa o
  teclado.
- **Teclado e autofill corretos:** tipo de teclado por campo (e-mail, número, telefone),
  `textContentType` (iOS) / `autoComplete` (Android) para senha, e-mail, código de uso
  único (OTP) e endereço; senha com entrada segura.
- **Return avança para o próximo campo** e o último submete.
- Erro inline junto ao campo; botão de envio indica progresso e não aceita toque duplo.

## 5. Acessibilidade (VoiceOver / TalkBack)

- **Todo elemento interativo tem papel e rótulo** (ícone sem texto sempre); estado
  anunciado (selecionado, desabilitado, marcado, expandido).
- **Dynamic Type / escala de fonte:** texto escala com a preferência do sistema e o
  layout não corta no maior tamanho. Desligar escala em texto de conteúdo é proibido.
- **Contraste** suficiente em claro **e** escuro.
- **Reduce Motion respeitado:** animação não essencial desliga ou vira fade.
- Ordem de foco lógica; mudança assíncrona relevante (erro, sucesso) é anunciada.

## 6. Aparência

- Claro/escuro segue o sistema, salvo decisão do produto; troca sem flash e com status
  bar legível nos dois.
- Splash e primeira tela no mesmo tema — sem piscar branco no modo escuro.

## 7. Performance percebida e ciclo de vida

- **Primeira tela útil rápido:** dado em cache aparece primeiro e atualiza em seguida;
  skeleton com a forma do conteúdo em vez de spinner de tela cheia.
- **Atualização otimista** em ação de baixo risco e alta frequência, com rollback
  visível em falha.
- **Pull-to-refresh** em lista de conteúdo remoto.
- **Background e retorno preservam contexto:** voltar ao app mantém a tela e o rascunho;
  app encerrado pelo sistema restaura o que é razoável (formulário longo não se perde).

## 8. Offline e rede instável

- **Toda tela remota tem loading, vazio, erro e offline** desenhados — não só o caminho
  feliz.
- Ação crítica sem rede: enfileira e sincroniza depois **ou** avisa que precisa de
  conexão. Nunca falha silenciosa.
- Conectividade sinalizada antes de ação que depende de rede.

## 9. Permissões e notificações

- **Permissão pedida no momento de uso**, com contexto antes do prompt do sistema — o
  prompt do SO costuma aparecer uma vez só.
- **Negada não é beco sem saída:** explique o impacto, ofereça abrir Ajustes, e o app
  segue utilizável no que não depende dela.
- **Push:** opt-in depois de o usuário ver valor, não no primeiro launch; tocar na
  notificação leva à tela certa, já autenticada ou passando pelo login e voltando.

## 10. Modelos de decisão (Fase 2b do workflow-dev)

Quando o orquestrador pedir brainstorm de UI — **sem escrever código de produto** —
devolva `decisions[]` no formato de `workflow-dev/references/brainstorm.md`: pergunta,
≥2 opções com tradeoff, recomendação, porquê, a11y (VoiceOver/TalkBack, Dynamic Type),
alvo ≥44pt/48dp, alternativa visível a gesto, convenção iOS vs Android (divergem? qual
cada um segue), safe area e teclado, estado vazio/erro/loading/offline. O expert de
engenharia não substitui isto.

---

## O que esta skill assume que já está resolvido

- Arquitetura, tipagem, testes, build e segurança: cobertos por `expert-react-native`,
  carregada em conjunto.
- Design System, paleta, tokens, tipografia e componentes concretos: vêm do Project
  Profile / skills locais do projeto.
- Qual área é app nativo: resolvido pelo `workflow-dev` via `ux_default`/`ux_overrides`
  no Project Profile — esta skill só aplica a disciplina depois da classificação.
