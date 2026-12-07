# Project Log — Wilson Reborn

Log cronológico das decisões e entregas. Entradas mais recentes no topo.
(Para o estado consolidado, ver
[`knowledge-base/08-decisoes-e-status.md`](knowledge-base/08-decisoes-e-status.md).)

---

## 2026-12-05 — Auditoria do `CLAUDE.md` (prompt-audit): fatos obsoletos corrigidos, diário enxugado

Auditoria do `CLAUDE.md` (o único arquivo de instrução do projeto) contra o repositório. Achou **4 fatos
contraditos pelo próprio código**: `find_data_dir` (hoje `resolve_data_dir`); o `release.yml` "só
Windows+Linux" (hoje também macOS/`.saver`, `wilson-web.zip` e o job `checksums`); a persistência web
"opt-in" (hoje automática, com auto-start); e o `build-embedded.sh` "só desktop" (tem `--web`).
- **Regra de release** (*mergear o PR de release com o bump ANTES de taguear*) estava só dentro da anedota
  da v0.2.0 e foi **movida** para o bullet "Releases" — o erro se repetiu na v0.3.1 (re-corte).
- **Diário "Status atual"** (entradas datadas de fix/release, já duplicadas aqui e no `CHANGELOG.md`)
  removido do `CLAUDE.md`; as **decisões** que viviam nele (hard-cut sem timer de intro, dissolve
  opt-in, intro de 3 s) ficaram numa linha condensada. Regra "Documentar tudo aqui" trocada por
  "decisões e regras no `CLAUDE.md`; histórico e estado no `CHANGELOG`/`PROJECT-LOG`".
- **KB `08`:** a tabela de fases repetia os mesmos desvios ("`release.yml`: Windows + Linux",
  "save-in-browser opt-in"); as duas afirmações foram corrigidas. A tabela segue sendo o roadmap por
  fases (para na v0.2.0); o estado por versão está no `CHANGELOG.md`.

---

## 2026-07-01 — SignPath Foundation recusou a aplicação (por ora); decisão: seguir sem assinatura

Aplicamos ao **SignPath Foundation** (assinatura de código gratuita pro Windows) em 2026-06-26.
Resposta em 2026-07-01 (Phillip Deng / SignPath): **não aprovada por ora** — falta de **sinais
externos de reputação** (estrelas/forks/contribuidores, menções em Reddit/SO/YouTube, artigos/
respaldo, engajamento sustentado). Enfatizaram que **não é julgamento de qualidade** e **convidaram a
reaplicar** quando o projeto tiver mais visibilidade.

**Decisão (com o usuário — caminho "1"):** **ficar sem assinatura** por ora. O interim já shippado
cobre o essencial: binários não assinados + **`SHA256SUMS.txt`** (integridade, validado na v0.3.2) +
nota do **SmartScreen** ("Executar assim mesmo"). Reaplicar no futuro com mais tração; o passo de
assinatura no `release.yml` (#3) fica **dormente**. Docs (README/INSTALL) ajustadas pra não prometer
assinatura "em andamento". Alternativa anotada para o futuro: **Azure Trusted Signing** (~US$10/mês,
CI-friendly) se quiser assinar antes de reaplicar.

---

## 2026-06-18 — Fix: F11 do navegador (tela cheia) se comporta igual ao botão ⛶ da página

Pedido do usuário: ao apertar **F11** (tela cheia do próprio navegador), sobrava a **barra de
título** no topo e o palco não preenchia a tela — diferente do botão **⛶** da página. Causa: o ⛶
usa a **Fullscreen API** (`#stage:fullscreen` preenche a tela); o **F11 não engaja a Fullscreen
API** (`fullscreenElement` fica `null`, `:fullscreen` não casa), então a página só renderiza o
layout normal sem o chrome do navegador. Fix (`web/index.html`): detectar o F11 pela media query
**`(display-mode: fullscreen)`** (que o Chromium liga no F11) e aplicar a **mesma** apresentação via
uma classe `body.fs` — palco em `100vw×100vh`, `h1`/dicas escondidos, Wake Lock — unificada num
`syncFullscreen()` ouvido por `fullscreenchange` **e** pela media query.
- **Teste de regressão** no `e2e/run.mjs` (Chrome headless real, build embutido): stub só da query
  `(display-mode: fullscreen)` (o resto passa pro `matchMedia` real) + `window.__setF11()` ⇒ afirma
  que o palco preenche e o título some, e reverte ao sair. **Fail-first confirmado** (falha contra o
  `index.html` pré-fix). Smoke bring-your-own (CI) e o teste full embutido (render+som) seguem verdes.
- Honestidade: que o Chrome ligue a query no F11 é comportamento do navegador — o usuário confirma no
  Chrome real; aqui validei a reação da página ao sinal.

---

## 2026-06-18 — GitHub Pages: hospedar a página Web/WASM (traga-seus-dados) "ao vivo"

Pedido do usuário. Novo workflow `pages.yml`: builda o bundle **bring-your-own** (sem
`WILSON_EMBED_DATA` ⇒ sem copyright) e faz **deploy no GitHub Pages** a cada push na `main` →
<https://antigerme.github.io/wilson-reborn/> (visita + traz seus dados + roda; nada hospedado é
copyright). Build roda também em PR (pega quebra); deploy só fora de PR. **Setup único:** o usuário
precisa ligar Settings → Pages → Source = **GitHub Actions** (o 1º deploy falha até isso).
- `workflow_lint` estendido: o guard de "não vazar dados" agora cobre `release.yml` **e** `pages.yml`
  (renomeado `public_artifacts_do_not_ship_game_data`), e o node24 cobre os 3 workflows. Pegou meu
  comentário com `RESOURCE.` no pages.yml — reescrito (guard intacto).

---

## 2026-06-18 — Fix: preview do screensaver no Windows preenche o painel (sem faixas pretas)

O usuário testou no Win11: o monitorzinho das Configurações **renderiza** (Johnny + ilha), mas com
**faixas pretas à direita/embaixo** — a janela filha estava cravada em 152×112 (preview "clássico")
dentro de um painel maior. Fix: `apply_preview` agora consulta `GetClientRect(hwnd)` (FFI direto do
`user32`, **sem dep nova**) e usa o tamanho real do painel no `with_inner_size`, preenchendo tudo
(fallback 152×112 se a query falhar). Cross-compile `windows-gnu` OK; runtime a confirmar no Windows.

---

## 2026-06-18 — Release: publicar o bundle Web/WASM (traga-seus-dados) nos artefatos

O usuário perguntou por que o web não saía nas releases. Faltava mesmo: o `release.yml` só gerava
desktop. Adicionado o job **`web`** que builda o bundle **bring-your-own** (`build-web.sh`, **sem**
`WILSON_EMBED_DATA` ⇒ zero copyright) e anexa **`wilson-web.zip`** (`index.html` + `wilson_web.js` +
`wilson_web_bg.wasm` + `HOW-TO-RUN.txt`) à release. O embutido continua **fora** (copyright).
- Lint `release_does_not_ship_game_data` pegou meu texto instrucional com `RESOURCE.` — reescrito
  sem o literal (o guard continua intacto: proíbe `RESOURCE.`/`embed-data`/`.wav`/`dist.zip`).
- Vale a partir da próxima tag; v0.3.0 pode ser backfillada subindo o `wilson-web.zip` manualmente.
- (Ideia futura: hospedar a página bring-your-own no **GitHub Pages** pra uma versão web "ao vivo".)

---

## 2026-06-18 — Intro: 3 s configurável + dissolve no intro (opt-in); dissolve provado morto

Pedido do usuário (que lembrava do dissolve "sempre ao sair do intro" + achou 4 s longo):
- **Dissolve no original — provado morto (byte scan do binário INTEIRO):** o gate `[0x1ebf]` aparece
  em 10 instruções, **todas leituras** (9× `cmp [0x1ebf],0`), **0 escritas** ⇒ o dissolve nunca roda,
  nem saindo do intro (hard-cut). A memória do usuário é do efeito **programado-mas-desligado**. KB10 §10.2
  atualizado.
- **Dissolve no intro (opt-in):** com `--transition dissolve`/`?dissolve` ligado, o `enable_intro` agora
  dissolve do `INTRO.SCR` pra 1ª cena (`Show::intro_boundary`); padrão segue hard-cut, fiel ao binário.
  Teste de regressão `dissolve_covers_the_intro_to_first_scene` (fail-first verificado).
- **Duração do intro configurável (padrão 3 s):** `DEFAULT_INTRO_TICKS=187`, `enable_intro(archive, ticks)`,
  helper `wilson_engine::intro_ticks_from_secs`. Desktop `--intro-secs <1–30>` (config `intro_secs`); web
  `?intro_secs`/`Options.intro_secs`. (Era 4 s/250 ticks fixos.)
- Validado: fmt, clippy (host + wasm 2 configs), 58 testes `wilson` + 78 `wilson-engine`, e **e2e no Chrome
  real** (render + som intactos com o build embedded novo).

---

## 2026-06-18 — Teste e2e do web num Chrome real (Playwright) — "validar como usuário"

Pedido do usuário: validar o web **abrindo um Chrome de verdade**, pra não restar dúvida (depois
da regressão de som). Harness em `crates/wilson-web/e2e` (`run.mjs`, Playwright + Chromium headless)
que dirige a página como usuário e **se adapta ao bundle**:
- **embedded** (dados embutidos): teste **completo** — canvas renderiza não-preto (engine roda no
  browser), áudio fica **`suspended`** antes do gesto (confirma a política de autoplay), e após um
  **clique** retoma e **um buffer de som realmente toca**. Determinístico/rápido com `?seed=0&speed=400`.
- **bring-your-own** (sem dados): **smoke** — carrega, wasm inicia, picker presente, zero erros JS.
- **Provado localmente** com os dados demo: render + **som tocando** (3/3 estável). O smoke entrou
  no **CI** (job `web-e2e`: builda o bundle, instala Playwright+Chromium, roda `run.mjs`); o teste
  completo (com som) é local porque exige os dados copyright. `node_modules` é git-ignored;
  `package-lock.json` fixa a versão.

---

## 2026-06-18 — Fix: integração do screensaver no Windows (console, Configurar, preview com som)

Testando o `wilson.scr` no Windows 11, o usuário viu: o botão **Configurações** abria uma **janela
preta** (parecia rodando, com som) em vez de mostrar opções. Três bugs de integração:
- **Faltava `#![windows_subsystem = "windows"]`** → o `.scr` era subsistema **console**, então o
  Windows abria uma janela de console preta (título no caminho do `.scr`) ao lançar pelas
  Configurações de Proteção de Tela. Adicionado (em release; mantém console no debug pro `--debug`).
- **`Configure` (`/c`) só fazia `println!`** → sem console (após o fix acima) não mostrava nada.
  Agora `configure()` **abre o `config.txt`** (settings comentados) no editor padrão no Windows
  (Notepad, com fallback pro shell); fora do Windows, imprime como antes.
- **Preview (`/p`) tocava som** → o monitorzinho das Configurações deve ser **mudo**. `audio_muted`
  (mute por config **ou** preview) silencia o preview. Teste de regressão `preview_pane_is_always_silent`.
- Validado: fmt, clippy, testes, e **cross-compile `x86_64-pc-windows-gnu`** (cobre o código
  `#[cfg(windows)]` + o atributo de subsistema). Confirmação final é no Windows do usuário.

---

## 2026-06-18 — Web: igualar o look do desktop (fit+linear), scale/filter, Wake Lock, salvar claro

Feedback do usuário sobre o web (tudo em `index.html`, sem Rust):
- **Look igual ao desktop:** o web abria com `image-rendering: pixelated` (nearest/cru); o desktop
  usa **`scale=Fit` + `filter=Linear`** (suave). Agora o padrão do web é **fit + linear** (canvas
  `object-fit: contain` + `image-rendering: auto`), e há **`?scale=fit|stretch|integer`** e
  **`?filter=linear|nearest`** (integer dimensiona ×N inteiro via JS no resize).
- **Wake Lock:** ao entrar em tela cheia, segura `navigator.wakeLock.request('screen')` (libera ao
  sair; re-adquire ao voltar o foco). A tela não dorme durante o screensaver em fullscreen.
- **UX de salvar:** o checkbox "remember" não era descobrível (salvava sozinho, sem confirmação).
  Trocado por um botão explícito **💾 Save in browser** (com "✓ Saved" + status) + **Forget**.
- **Docs alinhados** (pergunta do usuário "os .md batem?"): `CLAUDE.md`, `README(.pt-BR).md`,
  `ARCHITECTURE.md` (agora com o web no pipeline **e** o tick corrigido 20→**16 ms** + nota do
  `FramePacer`), `knowledge-base/08`, `wilson-web/README.md` e `INSTALL.md`.
- Validado: `node --check` no módulo, ids HTML×JS consistentes, sem refs órfãs.

---

## 2026-06-18 — Fix: intro (e primeiros frames) passavam rápido demais no desktop

Bug reportado pelo usuário: o intro (`INTRO.SCR`) sumia em **menos de 1 s**, apesar do engine
devolver o frame com `delay_ticks = 250` (~4 s) e `frame_delay_ms` não capar nada.
- **Causa (loop winit):** o app avançava o engine em **todo** `RedrawRequested`, mas o SO dispara
  `RedrawRequested` espontâneos (show/resize/scale da janela — uma **rajada no startup** e ao ir pra
  fullscreen). Esses redraws extras passavam por cima do `WaitUntil` (que só controla **quando nós**
  pedimos redraw) e consumiam o intro + os primeiros frames em milissegundos. No web não ocorre (o
  loop é um `setTimeout` limpo).
- **RE confirmada por disassembly** (`SCRANTIC.EXE`, `seg2:1502`→`150a`): o original dá **hard-cut**
  do `INTRO.SCR` pra tela e **na instrução seguinte** já liga o timer de 16 ms e entra no loop —
  **não há timer de intro**; o título fica até a 1ª cena ser desenhada (no PC de 1992, o tempo de
  disco fazia durar alguns segundos). Nosso hold fixo é a aproximação — agora corretamente respeitada.
- **Fix:** `pace::FramePacer` — porta de avanço por **deadline**: o engine só avança quando o hold do
  frame vence; redraws fora de hora **re-apresentam o último frame** (resize ainda repinta) sem
  avançar a animação. Teste de regressão `holds_a_frame_for_its_full_delay_despite_extra_redraws`
  (verificado que **falha** com o comportamento antigo "avança sempre"). 57 testes do `wilson` OK.

---

## 2026-06-18 — Web/WASM: tela cheia, parâmetros de URL, upload de ZIP e "lembrar dados"

Pacote de melhorias do web (o usuário escolheu as quatro):
- **Tela cheia + fundo preto**: botão **⛶** (Fullscreen API), `#stage` centraliza o canvas 4:3
  em preto com letterbox; cursor/UI somem após 3 s parados (cara de screensaver); `?fullscreen`
  entra em tela cheia no 1º gesto.
- **Parâmetros de URL** (paridade com o desktop): nova struct `Options` no `wilson-web`
  (`seed/day/speed/dissolve/intro/story/story_secs/real_daynight`); construtores viraram
  `Wilson.create/from_zip/embedded(now, opts)`. `speed` escala `delay_ms`; **story mode** porta
  o `story_clock` do desktop; intro ligado por padrão (como o original).
- **Aceitar ZIP**: `Wilson.from_zip` lê o zip **no wasm** (crate `zip`, deflate via miniz_oxide)
  e descomprime os membros DCL do instalador (`RESOURCE.00$`/`SCRANTIC.SC$`) via `wilson_dgds` —
  aceita `scrantic-run.zip` e `scrantic-installer.zip`; + arrastar-e-soltar.
- **Lembrar dados**: IndexedDB guarda os bytes (zip ou soltos) no navegador (opt-in, nunca sai
  do PC); botão "Forget". + slider de **volume** (GainNode).
- Validado: wasm + clippy nos dois configs, fmt, host clippy, `workflow_lint`, e **smoke test em
  Node** com dados reais (create/from_zip/story/sons: 3000 frames, 64 cues, 23 sons, zip ok).

---

## 2026-06-18 — Som no Web/WASM (Web Audio, ligado por padrão + botão de mute)

Pedido do usuário: web com **som ligado por padrão**, com um botão na página pra desativar.
- `wilson-web`: o engine já dobra os cues (incl. `sound 0` de transição de dia) em
  `frame.sounds`; expus `take_sounds() → Vec<u32>`, `sound_wav(id) → bytes`, `has_sound()` e
  `set_sound_data(exe)`. Os WAVs vêm do **`SCRANTIC.EXE`** (não do `RESOURCE.*`): **assados no
  `.wasm`** no `embed-data` (build.rs estende a extração — 23 sons, igual ao desktop) ou
  carregados em runtime no modo traga-seus-dados.
- `index.html`: toca os cues via **Web Audio API** (decode + cache por id), botão **🔊/🔇**
  (padrão ligado), retoma o `AudioContext` no **primeiro clique** (política de autoplay), e um
  3º input opcional de `SCRANTIC.EXE` no modo traga-seus-dados.
- Validado: wasm compila + clippy limpo nos dois configs (o macro `#[wasm_bindgen]` valida as
  assinaturas), embed assa 23 sons, fmt, host clippy, `workflow_lint`. CI (clippy-wasm de #74)
  já cobre os dois configs.

---

## 2026-06-18 — Web/WASM autossuficiente (dados embutidos, uso pessoal)

Pedido do usuário: o `build-embedded.sh --web` (e o `build-web.sh`) agora podem gerar uma
página **autossuficiente** — os `RESOURCE.*` embutidos no `.wasm`, sem seletor de arquivo.
- `wilson-web`: feature **`embed-data`** + `build.rs` (lê `WILSON_EMBED_DATA`, assa MAP+DATA;
  fallback do instalador `RESOURCE.00$`; stub quando sem env — pro CI). Novo ctor
  `Wilson.embedded(seed, now)` + free fn `has_embedded_data()`; `index.html` auto-inicia quando
  há dados embutidos, senão mostra o seletor. Modo padrão (traga-seus-dados) intacto.
- `build-web.sh`: se `WILSON_EMBED_DATA` setado → `--features embed-data` (mensagem + aviso de
  copyright). `build-embedded.sh --web` herda o `WILSON_EMBED_DATA` exportado: **com** `<data-dir>`
  o web sai embutido, **sem** sai traga-seus-dados.
- CI: o job `web-wasm` agora roda **clippy** no alvo wasm (o clippy do host não linta esse crate
  wasm-only) nos dois configs (default + `embed-data`).
- Validado: build wasm nos 3 modos (sem embed / stub / dados reais), clippy wasm limpo, fmt,
  host workspace, `workflow_lint`. Aviso: bundle embutido contém o jogo → uso pessoal.

---

## 2026-06-18 — calcpath: byte-check + **port fiel** das rotas do original

O byte-check (RE) decifrou o `calcpath` do original e mostrou que a nossa `WALK_MATRIX`
(reconstrução do jc_reborn, 2ª ordem **sem pesos**) **divergia nos 30 pares** — o original é
**1ª ordem, curado por viagem, com pesos** (erro mais claro: nunca anda 5→3 direto, sempre via 4).
Portado **fielmente**:
- **`extract_calcpath.py`** (extrator reprodutível, em `docs/reverse-engineering/`) decodifica os
  30 *route streams* (`seg14:0x0362–0x0AA2`) + registros `0x2de` → gera `calcpath_data.rs`
  (`ROUTE_STREAMS`, dados extraídos como o `walk_data`). Marcado `#[rustfmt::skip]` p/ ser
  reprodutível byte-a-byte.
- **`path.rs`** reescrito: `calc_path` agora é a **caminhada ponderada** do original (sorteio por
  seção, `rng % Σpesos`); `calc_paths` enumera sobre os streams. A camada de animação (`WALK_BOOKMARKS`)
  não muda. Validado: alcança todos os destinos (todos os pares, 300 seeds) + invariantes com dados
  reais (8000 frames, dias 1–6, sem pânico).
- **Bug latente de RNG corrigido** (exposto pelo port): `Rng::new` deixava os bits altos do
  xorshift64 sem mistura p/ seeds pequenas (0..64) ⇒ o **primeiro sorteio era sempre 0** (toda seed
  pequena pegava a 1ª opção). Agora a seed passa pelo finalizador **splitmix64**. Teste de regressão
  adicionado (`small_seeds_give_a_varied_first_draw`).
- `fmt`/`clippy`/`test` verdes (engine 77) + wasm OK.

---

## 2026-06-18 — Web/WASM: o engine rodando no navegador (`wilson-web`)

Novo crate `crates/wilson-web` (a última pendência da Fase 3): compila o **engine** pra
`wasm32` e roda no navegador. Como os dados são copyright, **não embute nada** — a página
pede o `RESOURCE.MAP` + `RESOURCE.001` do usuário (lidos localmente, nada sobe).
- **Crate wasm-only** (`#![cfg(target_arch = "wasm32")]`): no host vira lib vazia, então o
  `cargo build --workspace` do desktop não é afetado; o `wasm-bindgen` é dep só do alvo wasm.
- API mínima (`Wilson`): `new(map, data, seed, now_secs)`, `frame(now_secs) → RGBA`,
  `delay_ms()`, `width/height`, `enable_dissolve()`. Sem `web-sys` — o JS cuida do canvas
  (`ImageData`) e do loop (pacing por `delay_ms()` = 16 ms/tick). Relógio vem do JS
  (`Date.now()`) via `clock::from_unix` (exposto; sem `SystemTime`, que não existe no wasm).
- `web/index.html` (file pickers + canvas 640×480 + toggle de dissolve), `build-web.sh`
  (cargo wasm + `wasm-bindgen --target web`), README. Artefatos gerados são git-ignored.
- **CI**: novo job `web-wasm` (instala o target + `cargo build --target wasm32 -p wilson-web`)
  pra garantir que o caminho wasm continua compilando. Áudio fica desktop-only por ora.
- `fmt`/`clippy`/`test` verdes no host + build wasm32 OK.

---

## 2026-06-18 — transição opt-in: o dissolve LFSR do próprio original

A RE (KB10 §10.2) achou no binário do original um **dissolve dormente** (blocos em ordem
pseudo-aleatória por LFSR, desligado: flag `[0x1ebf]≡0`, máscaras em `seg14:0x27fe`).
Ressuscitado como **transição opt-in** (em vez de copiar o wipe do jc_reborn):
- **`--transition dissolve`** (config `transition`, padrão `none` = corte seco **fiel**):
  entre runs (vinhetas), revela a cena nova célula a célula sobre a anterior, em ~20 frames
  de 16 ms, na **ordem LFSR do original** (`dissolve.rs`: `lfsr_order` usa as máscaras
  `0x3..0x500`; largura do registrador = menor que cobre o nº de células; célula 16 px →
  1200 células, dentro do limite de 11 bits do original).
- Engine: `dissolve.rs` (puro, testado: LFSR é permutação completa; o dissolve chega exato ao
  destino) + `Show` embrulha o `next_frame` e dispara nas fronteiras de run; **sem custo
  quando desligado** (não clona `prev` por frame no padrão).
- App: opção `transition` (parse/serialize/CLI/`/c`/help) + fiação no `main`.
- `cargo fmt`/`clippy -D warnings`/`test` verdes (wilson-engine 74, wilson 55). Conclui as
  três escolhas (RE + QoL de tempo + transições).

---

## 2026-06-18 — QoL de tempo: `--day` + modo história (`--story`)

Controles de tempo **opt-in** (padrão = tempo real, idêntico a antes), no app (engine
intacto — só recebe o `Clock`):
- **`--day N`** (config `day`, 1–11): começa o arco de 11 dias no dia N. Override de uma vez
  (não persiste, pra não sujar o dia real salvo).
- **`--story`** (config `story`): **modo história** — toca o arco inteiro em ordem
  (dia 1→11→1…), avançando um dia a cada `story_secs` (`--story-secs`, padrão 90 s); dentro de
  cada dia a hora varre 0→23 (mostra dia/noite). Feriados mantêm a **data real**.
- Implementado em `timectl.rs` (`story_clock`, função pura testada) + plumbing em `config.rs`
  (parse/serialize/CLI/`/c`/help) e fiação no `main.rs` (dia inicial, relógio sintético, e
  **não persistir** o dia nesses modos).
- "Acelerar tempo" = modo história (acelera o arco) + o `--speed` já existente (acelera a
  animação). `cargo fmt`/`clippy -D warnings`/`test` verdes (wilson 55, workspace OK).

---

## 2026-06-18 — release v0.2.0 (primeira release pública empacotada)

Primeira release pública: **v0.2.0** (tag em `14d881c`, com `Cargo.toml` bumpado
0.1.0→0.2.0 via #66). O `release.yml` gerou e anexou os **5 artefatos** ao GitHub Release:
`wilson.scr` + `wilson.exe` (Windows), `wilson-linux-x86_64.tar.gz`,
`wilson-macos-arm64.tar.gz` + `WilsonReborn.saver.zip` (macOS).
<https://github.com/antigerme/wilson-reborn/releases/tag/v0.2.0>

**Lição de processo (para a próxima):** *bumpar a versão e **mergear** antes de **taguear***.
Aqui a tag `v0.2.0` foi criada antes do merge do #66 (ficou no commit em fonte 0.1.0) e
precisou de `git push -f origin v0.2.0` para mirar no commit 0.2.0 — o que fez o `release.yml`
re-rodar e o `action-gh-release` **anexar** as release notes (changelog duplicado, ajustado
manualmente). A versão **não** aparece no binário nem nos nomes dos artefatos ⇒ as builds são
idênticas; o re-corte foi só por consistência da tag/notes.

---

## 2026-06-18 — intro do original + ferramentas de RE salvas + MCI resolvido + KB em inglês

Quatro entregas (seleção do usuário, dando seguimento à RE da entrada abaixo):
- **Intro**: o original mostra `INTRO.SCR` no arranque (opção INI `Introduction`).
  Reproduzido — `Show::enable_intro` (mostra uma vez, ~4 s, antes do fluxo normal) + opção
  `intro` (padrão ligado, como o original) e flag `--no-intro`. Testes cobrem mostrar-uma-vez
  e ausência graciosa do recurso.
- **Ferramentas de RE salvas** em `docs/reverse-engineering/` (`ne.py` = parser NE/Win16 +
  `disasm.py` = desassemblador capstone 16-bit com relocações resolvidas; +README e
  `.gitignore`) — a RE do `SCRANTIC.EXE` agora é **reprodutível e auditável**. Caminhos por
  variável de ambiente; o binário (copyright) e a listagem gerada (derivada) ficam **locais**.
- **Áudio MCI investigado = código morto, NÃO é lacuna**: o único `mciSendCommand`
  (`seg5:00ab`) só emite `MCI_CLOSE` (`0x804`) num device nunca aberto (`[0x35ee]` só é lido,
  nunca escrito); não há `MCI_OPEN` (0x803) nem `MCI_PLAY` (0x806) em lugar nenhum do binário.
  `sndPlaySound` é o único caminho de áudio **vivo** (que já reproduzimos). KB10 atualizada.
- **Knowledge-base traduzida para inglês** (11 docs) — estrutura preservada (code fences,
  headings, tabelas; valores hex de opcode/offset byte-idênticos), âncoras internas atualizadas.
- `cargo fmt`/`clippy -D warnings`/`test --workspace` **verdes** (49+1+3+41+1+68+3+3).
  Branch `claude/affectionate-gates-6oc4we` (pushed; sem PR — não solicitado).

---

## 2026-06-18 — engenharia reversa do original + relatório de lacunas (KB 10)

RE do `SCRANTIC.EXE` (NE Win16) contra a nossa implementação, pra responder "estamos
esquecendo algo?". Resultado em
[`knowledge-base/10`](knowledge-base/10-engenharia-reversa-do-original.md):
- **`walk_data`: 489/489 entradas byte-idênticas** ao binário (layout
  `sprite_word(flip=bit15) | x+1 | y`, stride 6, no segmento de dados em `0x188ea`).
- **Cobertura completa**: 30/30 opcodes TTM + 18/18 ADS usados nos dados são tratados;
  179/179 recursos parseiam; 66/66 cenas constroem; arco de 11 dias, day-beats, easter eggs,
  23 sons e os 4 feriados (= máximo dos dados) presentes. **"4 de Julho" resolvido: ausente
  do original (`HOLIDAY.BMP` tem só 4 sub-imagens).**
- **API**: MMSYSTEM+GDI+KERNEL+USER (screensaver SCRNSAVE padrão) — nada escondido.
- **Lacuna MÉDIA**: transições de cena **sem fade/wipe** (corte seco em `show.rs:296`; o
  jc_reborn faz `grFadeOut`). Baixas: intro/fim autônomos não usados; `0x0080`/`0xA054`
  no-ops (fiéis ao jc_reborn). **Soft spots não verificáveis no binário**: `calcpath`
  (reconstrução) e as constantes de feriado/deriva/scheduling (reformulação do jc_reborn).
- Veredito: **alta confiança de paridade sobre os dados**; a lógica observacional é tão fiel
  quanto a melhor referência. `cargo test --workspace` verde (167).

---

## 2026-06-17 — ícone do macOS (`.saver`)

O bundle `WilsonReborn.saver` agora inclui o **nosso** ícone como `wilson.icns`
(`Contents/Resources/`, via `CFBundleIconFile` no `Info.plist`), gerado pelo mesmo
`make_icon.py` (fonte única dos ícones; `build-saver.sh` copia o `.icns`). No macOS usamos
**sempre o nosso** — o original de 1992 é 32×32/16 cores, ruim nos tamanhos do macOS.
Validado: `Info.plist` parseia (`plistlib`), magic `icns` ok, `bash -n` ok (o build do
`.saver` é macOS-only — roda no CI/no seu Mac).

---

## 2026-06-17 — ícone do Windows nos binários

- **Ícone próprio** (arte original nossa — ilha + palmeira, `crates/wilson/assets/wilson.ico`,
  gerado por `assets/make_icon.py` com Pillow) embutido em **todos** os binários Windows pela
  `build.rs` — via `winres` no alvo MSVC e via `windres` direto (objeto COFF no link, pra não
  ser podado) no alvo mingw-gnu. No-op em Linux/macOS.
- **Build pessoal `embed-data`:** usa o **ícone original** do Johnny Castaway, **extraído do
  NE `SCRANTIC.EXE`/`.SCR`** do usuário em tempo de build (`extract_ne_icon`; fallback p/
  `SCRANTIC.ICO` na pasta, depois p/ o nosso). Copyright → nunca commitado nem nas releases
  públicas (que levam só o ícone novo).
- Validado: cross-build gnu gera `.rsrc` com RT_ICON+RT_GROUP_ICON; a extração NE bate
  **byte-a-byte** com a referência; `fmt`/`clippy --all-features`/`test -p wilson` verdes;
  teste-guarda do `.ico` (`tests/icon.rs`).

---

## 2026-06-17 — demo (screenshot + GIF) + revisão geral dos `.md`

- **Demo no README:** screenshot (`docs/screenshot.png`) + GIF animado (`docs/demo.gif`) do
  Johnny pescando, **renderizados pela própria engine** (`render_run`) a partir dos dados
  originais. A arte é copyright (Sierra/Dynamix) — exibida só para ilustrar; o repo segue
  **sem** dados do jogo. (Autorizado pelo usuário.)
- **Revisão de todos os `.md` + correções:** removidas **2 senhas vazadas** de `CLAUDE.md` e
  `PROJECT-LOG.md` (e do histórico, via colapso em 1 commit raiz); documentados `--scale
  extend` e `--dedither` (faltavam nas
  tabelas dos READMEs); corrigido `SCRANTIC.SCR` (é o **executável** do screensaver, não
  "imagem de fundo") na doc 01; resolvida a inconsistência de licença de castaway/dgds-viewer
  (01/06/08); trocados caminhos `repos/` obsoletos (KB README, 01, notas `raw/`) pelas URLs
  dos upstreams; consertada uma frase truncada na doc 08; mencionado macOS onde faltava.

---

## 2026-06-17 — README/docs em inglês + arquivos de comunidade (referência pública)

Polimento pra servir de **referência** pública (doc/comunidade only — sem código):

- **README internacionalizado:** `README.md` agora em **inglês** (porta de entrada);
  `README.pt-BR.md` preserva o português. Corrigida a seção stale "📁 `repos/`" (o dir foi
  removido) → **External references** com os links dos upstreams; documentado o `--filter`
  (faltava na tabela) e o suporte a **macOS**.
- **`docs/ARCHITECTURE.md` traduzido pra inglês** (a knowledge-base segue em PT por ora —
  tradução futura).
- **`CONTRIBUTING.md`** + **`.github/ISSUE_TEMPLATE/`** (bug/feature) + `PULL_REQUEST_TEMPLATE.md`.
- **Demo**: seção no README com link pro **Internet Archive** — **sem hospedar arte
  copyright** (coerente com a postura de não redistribuir assets).

Build/lint/testes inalterados (nenhum `.rs`/`Cargo.*` tocado; README não é `include_str!`).

---

## 2026-06-17 — `--fetch-ia`: build-embedded baixa os originais do Internet Archive (opt-in)

`scripts/build-embedded.sh` ganhou **`--fetch-ia`** (opt-in): em vez de passar
`<pasta-dos-dados>`, baixa o `scrantic-run.zip` do Internet Archive (verificado por
**SHA-256 fixo**), descompacta num temp (removido na saída) e embute. **Dados copyright** ⇒
o binário é **uso pessoal**; o script imprime um **aviso legal escandaloso** (EN+PT) e exige
digitar `I ACCEPT` (ou `--i-accept-legal-responsibility` pra não-interativo). **Bloqueado em
CI** (`$CI`/`GITHUB_ACTIONS`) e o CI não chama o script. Todo o resto (builds
Linux/Windows/macOS, `--check`, preflight, `<data-dir>` manual) **inalterado**. Validado:
`bash -n`, `--help`, `--check`, `--check --fetch-ia` (não baixa), gate sem aceitar (aborta,
não baixa), guard de CI (recusa), e **embed real** do dir extraído do IA (`build.rs`, rc=0).

---

## 2026-06-17 — repositório público: histórico em 1 commit, `repos/` removido

Housekeeping pós-publicação (repo agora **público**):

- **Minutos de Actions:** as falhas de CI da fase privada eram **cota grátis esgotada**
  (bloqueio de billing da conta — runner não alocado, `runner_id 0`, segundos, sem logs),
  **não** infra. Repo público tem Actions grátis/ilimitado; normaliza na renovação da cota.
- **Histórico achatado:** os 84 commits viraram **1 commit raiz** (árvore **idêntica** —
  `git diff` vazio antes do push) e a `main` foi reescrita por `push --force`. Os 61 PRs
  continuam visíveis na aba *Pull Requests*.
- **Sem menções a "Claude"** nas mensagens de commit (a pedido do usuário).
- **`repos/` removido do repositório:** continha **copyright** (`dist.zip` + os
  `sound*.wav` do JCOS, que são o PCM original re-embalado) e **5 reimplementações de
  terceiros** vendorizadas (~9 MB) que **não** fazem parte do build/test/CI (só citadas em
  comentários). Agora `repos/` está no `.gitignore`; os upstreams ficam linkados na KB
  ([06](knowledge-base/06-projetos-de-referencia.md)). As citações `repos/jc_reborn/...`
  nos comentários e na KB seguem válidas como referência aos projetos públicos.

---

## 2026-06-16 — `--data` aceita `.zip` (run **e** instalador); DCL do instalador revertido

Pra "facilitar ao máximo": `--data` agora aceita uma **pasta**, o **`scrantic-run.zip`**, ou
o **`scrantic-installer.zip`** (e auto-detecta os zips no cwd / ao lado do exe).

- O instalador guarda os dados numa compressão proprietária (magic `65 5d 13 8c`). Um
  subagente, com **ground truth** (run.zip = saída esperada), identificou: é **PKWARE DCL
  implode** num wrapper Dynamix de 42 bytes. Portei o `blast.c` (Mark Adler, domínio
  público/zlib) pra Rust seguro: **`wilson_dgds::decompress_installer`** — verificado
  **byte-a-byte** (`RESOURCE.00$`→`RESOURCE.001`, `SCRANTIC.SC$`→`SCRANTIC.SCR`).
- **`crates/wilson/src/assets.rs`**: `resolve_data_dir` — pasta usável direto; `.zip`
  extraído p/ temp (dep `zip`, só leitura/deflate); instalador descomprimido p/ temp
  (RESOURCE.001 + SCRANTIC.SCR p/ som). **`build.rs`** faz o mesmo no embed.
- Validado: gated end-to-end (run.zip / pasta instalador / installer.zip → load) + embed a
  partir do instalador (RESOURCE.001 + 23 sons). `fmt`/`clippy`(default/no-audio/embed)/
  workspace (166) verdes. Docs em `INSTALL.md`.

---

## 2026-06-16 — som extraído do `SCRANTIC.EXE` original (dispensa `soundN.wav`)

Investigação a pedido do usuário ("extrair o som dos originais") + correção importante:
**jc_reborn/JCOS são reimplementações, não o original**. Descobri onde o original guarda os
sons: **não** em `RESOURCE.001`, mas como **23 chunks WAV/RIFF embutidos no `SCRANTIC.EXE`**
(mono, 11025 Hz, 8-bit). Provei que o PCM (`data`) é **byte-idêntico** aos `soundN.wav` que
o JCOS/jc_reborn redistribuem — eles só re-embalaram o WAV.

- **`crates/wilson-dgds/src/exe_sound.rs`** (novo): `sounds_from_scrantic_exe(exe)` varre os
  RIFF/WAVE e mapeia cada um ao id pelo **tamanho do `data`** (único por efeito; robusto à
  ordem). Testes: sintético + **gated** no `SCRANTIC.EXE` real (extrai 23, pula 11 e 13).
- **Runtime** (`audio.rs`): sem `soundN.wav` na pasta, extrai do `SCRANTIC.EXE`/`.SCR`.
- **Embed** (`build.rs` + build-dep `wilson-dgds`): idem — escreve os WAVs no `OUT_DIR` e
  embute. `soundN.wav` explícitos têm prioridade nos dois casos.
- Resultado: o `scrantic-run.zip` do Internet Archive roda **com som** sozinho. Validado
  contra `/tmp/scrantic/data` (runtime + embed = 23 sons). `fmt`/`clippy`(default/no-audio/
  embed-data)/testes (88) verdes. Docs em `INSTALL.md`/`CLAUDE.md`.

---

## 2026-06-16 — fix: screensaver fechava na hora no Windows (AltGr fantasma)

Bug relatado: no Windows o app abria e **fechava instantaneamente** em tela cheia (em
janela funcionava). O `--debug` (que ganhou trilha de ciclo de vida + causa de saída no
PR #58) mostrou a causa exata: ao ganhar foco, a janela *borderless fullscreen* recebe um
`KeyboardInput` **`AltGraph` (Pressed)** fantasma do Windows — e a regra "qualquer tecla
encerra" fechava na hora.

- **Fix** (`main.rs`): `key_dismisses(logical_key, state, is_synthetic)` — só encerra em
  **tecla real**; ignora *releases*, eventos **sintéticos** (entregues no foco) e teclas
  **modificadoras** (Alt/AltGr/Ctrl/Shift/Super/Meta/locks/Fn). Como manda o comportamento
  de screensaver de verdade.
- **Teste de regressão**: `modifier_and_synthetic_keys_do_not_dismiss` (falha com a regra
  antiga) + `real_key_presses_dismiss`.
- `fmt`/`clippy -D warnings`/wilson (49) verdes.

---

## 2026-06-16 — `--filter` padrão passa a ser `linear`; deps de build do Linux no INSTALL

A pedido do usuário, o **padrão** do `--filter` passou de `xbr` para **`linear`** (mais leve
e consistente em qualquer tamanho de janela). `xbr`/`xbrz` seguem disponíveis por
`--filter`. Mudança: `#[default]` no `Filter::Linear` (`scale.rs`); help/`/c` e testes de
default ajustados.

No mesmo lote, `docs/INSTALL.md` ganhou a seção de **dependências de sistema (Linux)** para
compilar do fonte (Fedora + Debian/Ubuntu, batendo com o CI) — o build linka contra o ALSA
(feature `audio`, padrão) e sem o `alsa-lib-devel`/`libasound2-dev` falha em `alsa-sys`.
Inclui a alternativa sem áudio (`--no-default-features`).

---

## 2026-06-16 — xBRZ: fidelidade **byte-a-byte** cravada vs binário de referência

O usuário autorizou rodar o xBRZ de referência (antes bloqueado pelo sandbox). Compilei o
fonte de Zenju num CLI e comparei com o nosso port Rust:

- 1ª comparação: **PSNR ~44,5 dB** (visualmente idêntico, mas não byte-exato). Causa: o port
  usava a distância YCbCr **exata**, mas o build padrão do xBRZ usa uma **LUT** que
  **quantiza** os diffs (índice `(d+255)/2`) e guarda a distância em **f32**.
- Ajuste no `dist` (`xbrz.rs`) replicando a quantização + arredondamento f32 ⇒ agora
  **byte-idêntico** ao binário de referência no golden 8×8 **e nos 15 frames reais** 640×480.
- **Teste de regressão** `xbrz_matches_reference_golden` com fixtures sintéticas
  (`src/testdata/xbrz_golden_{in,out}.bin`, via `include_bytes!`) trava a fidelidade no CI
  (que não tem o binário xBRZ). Agora **ambos** os filtros são byte-verificados (xBR vs
  ffmpeg, xBRZ vs referência).
- `fmt` + `clippy -D warnings` + workspace (155) verdes.

---

## 2026-06-16 — `--filter xbrz`: xBRZ portado p/ Rust, como opção (xBR segue padrão)

Depois de mostrar ao usuário uma amostra visual xBR vs xBRZ, ele escolheu **manter o xBR
como padrão** e **adicionar o xBRZ como opção**.

- **`crates/wilson-engine/src/xbrz.rs`** (novo): porte fiel do **xBRZ 2×** de Zenju
  (projeto HqMAME, **GPL-3.0**, compatível com nosso GPL-3.0-or-later) — `preProcessCorners`,
  o kernel `blendPixel`/`FILT2` nas 4 rotações, os pesos do `Scaler2x`, os defaults do
  `ScalerCfg` (lumaWeight=1, equalColorTolerance=30, dominantDirectionThreshold=3.6,
  steepDirectionThreshold=2.2) e a métrica YCbCr BT.2020. Mesma assinatura `xbrz2x`.
  Exemplo `xbrz_one`.
- **Integração:** `scale.rs` ganha `Filter::Xbrz` (parse `xbrz`, dispatch = `xbrz2x` + fit
  bilinear, igual ao xBR); `config.rs`/`main.rs` (help) atualizados. **Padrão segue `xbr`.**
- **Diferença prática:** o xBR dissolve o dither de 1992 (visual remaster liso); o xBRZ
  limpa as bordas mas **preserva** a textura do dither (mais perto do original).
- **Fidelidade:** *por construção* (porte fiel) + testes de propriedade — **não**
  byte-verificada contra o binário de referência (rodar código externo é bloqueado no
  sandbox), ao contrário do xBR (que cravamos vs ffmpeg, PSNR ∞).
- `fmt` + `clippy -D warnings` + workspace (154) verdes.

---

## 2026-06-16 — `--filter xbr`: xBR real (Hyllian) substitui o EPX

Em resposta ao usuário ("o xBR realmente tá funcionando? quero o xBR mais forte e
marcante"): auditei o filtro, comprovei que o `xbr2x` antigo era da família **EPX/Scale2x**
(efeito fraco, quase igual ao `nearest`) e **portei o xBR real (Hyllian) nível 2**.

- **`crates/wilson-engine/src/upscale.rs`** — `xbr2x` reescrito como porte fiel de
  `libavfilter/vf_xbr.c` do ffmpeg (LGPL-2.1-or-later, compatível com nosso GPL-3.0):
  diferença de pixel em **Y'UV** (BT.601) com limiar 155, macro `FILT2` (4 rotações) e os
  blends `ALPHA_BLEND_{64,128,192,224}_W`. Y'UV pré-computado por pixel (df é chamado ~80×).
  Mesma assinatura ⇒ `scale.rs` e o exemplo `xbr_one` seguem iguais. `dist`/`TOLERANCE`
  ficam só para o `dedither`.
- **Validação:** saída **byte-idêntica** ao `xbr=2` do ffmpeg num frame real
  (`PSNR ∞`); dissolve o dither de 1992, suaviza diagonais, mantém bordas H/V e áreas
  chapadas nítidas. 8 testes de unidade (flat inalterado, borda reta dura, diagonal
  antialiasada, saída 100% opaca + 3 do dedither). `fmt`/`clippy -D warnings`/`test`
  (152) verdes.
- **TODO(xBRZ):** comparar com **xBRZ** assim que este estiver validado nos originais
  (pedido do usuário 2026-06-16) — anotado também no topo de `upscale.rs`.

---

## 2026-06-15 — Build autossuficiente: dados originais embutidos (feature `embed-data`)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #34).

Em resposta a "distribuir o app com os assets/áudio originais — facilitar ao máximo o uso":
um build **opcional** que embute os dados originais no binário, gerando um **único arquivo**
que roda **sem** `--data`/auto-detecção.

- **`crates/wilson/build.rs`** (novo): com a feature `embed-data` ligada, lê `RESOURCE.MAP`
  (+ o data file nomeado nos bytes 6..19, default `RESOURCE.001`) e os `soundN.wav` do
  diretório `WILSON_EMBED_DATA` e gera `embedded_data.rs` (via `include_bytes!`) no
  `OUT_DIR`. **Os bytes só são lidos em tempo de compilação — nunca entram no repo.** Sem
  `WILSON_EMBED_DATA`, gera um *stub* vazio + `cargo:warning` (o `--all-features` do CI
  compila sem precisar dos dados; o binário-stub não roda).
- **`crates/wilson/src/embedded.rs`** (novo): `archive_and_palette()` (parse em memória,
  sem arquivos temporários) e `sound_bytes()` (vetor de 25 opcionais).
- **`crates/wilson/src/audio.rs`**: `Audio::from_sounds`/`Backend::from_sounds` — tocam a
  partir de bytes já carregados (em vez de ler do disco). `cfg_attr(allow(dead_code))` para
  os caminhos não usados em cada combinação de feature.
- **`crates/wilson/src/main.rs`**: `cfg`-split — `embed-data` usa
  `embedded::archive_and_palette()` + `Audio::from_sounds`; senão, o caminho normal
  (`find_data_dir`/`load`/erro). O módulo `assets` só é compilado **sem** a feature.
- **`Cargo.toml`**: nova feature `embed-data = []`.
- **`docs/INSTALL.md`**: seção "Build autossuficiente (dados embutidos)" com o comando e o
  aviso de **copyright** (não distribuir publicamente o binário com dados embutidos).

**Validado:** `WILSON_EMBED_DATA=<dir> cargo build --release --features embed-data` →
binário **~5 MB**, autossuficiente; rodado de uma **pasta vazia** (sem arquivos de dados ao
lado) chega ao event loop (parse dos dados embutidos + áudio OK; só falha por não haver
display no sandbox headless). fmt + clippy `-D warnings` em **todas** as combinações
(default, `--features embed-data`, `--all-features`, `--no-default-features`) + suíte
completa + gated `real_data` (117/10/41/10) + harness `fidelity` (63 cenas, 400 frames,
determinismo) — verdes.

**Próximo:** validação minuciosa pré-release e (com OK do usuário) a release.

---

## 2026-06-15 — Som: auditoria + cue de transição de dia (sound 0)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #33).

Em resposta a "o som está funcional?": auditei e corrigi uma lacuna.

**Verificado (funcional):**
- **Os 23 `soundN.wav` originais decodificam** com o `rodio` (1ch, 11025 Hz) — formato
  compatível, arquivos tocáveis (teste de decodificação independe de placa de som).
- **Efeitos in-scene wired:** TTM `0xC051` → `Frame.sounds` → `audio.play` (os TTMs reais
  usam `0xC051` 535×). Toca onde houver dispositivo de áudio; degrada p/ silêncio sem
  device/arquivos/feature/mute, sem pânico.

**Lacuna corrigida — cue de transição de dia (`sound 0`):**
- O `jc_reborn` toca `soundPlay(0)` quando uma cena tem `dayNo` (`story.c:246/268`); a
  gente não tocava. Agora o `Show` emite **`sound 0`** ao iniciar uma cena de **day-beat**
  (`pending_sound`, consumido no 1º frame da cena). Teste
  `show::day_beat_emits_transition_sound`.

> Ressalva: aqui (sandbox sem placa de som) não dá para **ouvir**; validei decodificação
> + pipeline + emissão por testes. A audição final você confirma numa máquina com áudio.

**~110 testes**; fmt + clippy `-D warnings` (com **e** sem `audio`) + suíte + release +
harness `fidelity` (determinismo intacto) — verdes.

---

## 2026-06-15 — Preview `/p` do Windows (janela-filha embutida)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #32).

Segundo pedido (preview). O Windows chama o screensaver com `/p <hwnd>` para a
miniatura de pré-visualização; agora renderizamos **dentro** dessa janelinha.

- **`main.rs`**: `screensaver_action` (substitui `screensaver_verb`) → `Action
  {Show, Configure, Preview(isize)}`, capturando o HWND (`/p 1234`, `/p:1234`, `-p`,
  decimal ou `0x`hex; `parse_hwnd`). `apply_preview(builder, hwnd)` cria a janela como
  **filha sem bordas** do HWND (winit `with_parent_window` + `rwh_06::Win32WindowHandle`),
  ~152×112. No preview, **não** sai com tecla/mouse (só fecha no `CloseRequested`).
- **Só Windows:** todo o código de embutir está sob `cfg(windows)`; em outros sistemas
  `/p` apenas informa e sai (e o Linux build não compila nada disso).
- Testes: `screensaver_action` (Show/Configure/Preview) + `parse_hwnd` (decimal/hex).

> **Ressalva honesta:** não dá para testar o comportamento real do preview aqui (é
> Windows puro). Validei que **compila** (Linux local; o CI `windows-latest` compila o
> caminho `cfg(windows)`); o tamanho exato do painel é fixo (~152×112) por ora. O
> comportamento na miniatura você confirma no Windows.

**Validação local:** fmt, clippy `-D warnings` (com **e** sem `audio`), suíte (incl. os
novos testes de parsing), `build --release` — verdes.

---

## 2026-06-15 — Harness de fidelidade frame-a-frame (dados reais, gated)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #31).

Atende ao pedido do usuário ("harness"). Rede de regressão/fidelidade contra os dados
**originais**, em `crates/wilson-engine/tests/fidelity.rs` (gated por `WILSON_DATA_DIR`;
no-op no CI):
1. **Determinismo frame-a-frame:** duas execuções com a mesma semente/relógio produzem a
   **mesma sequência de frames** (hash FNV por frame) ⇒ qualquer mudança futura que altere
   a saída é detectada.
2. **Não-degenerado:** muitos frames distintos (animação acontece).
3. **As 63 cenas renderizam conteúdo:** itera `STORY_SCENES`, monta um `AdsVm` por cena e
   garante que cada uma desenha algo (nenhuma cena em branco/faltando).
4. **Filmstrip opcional** (`WILSON_DUMP=<dir>`): grava PPMs a cada 40 frames para
   comparar a olho com o original.

Resultado com os dados reais: **63/63 cenas renderizam**; **400 frames, 263 distintos,
determinístico**. Sem dados, os 3 testes são no-op (CI seguro). fmt + clippy `-D warnings`
+ suíte verdes.

**Próximo:** preview `/p` do Windows (compile-verificado no CI).

---

## 2026-06-15 — Cobertura total de opcodes: camada de "zonas salvas" (cargueiro gigante)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #30).

Resposta à pergunta "está tudo realmente implementado?": fiz uma **auditoria de opcodes**
nos dados reais (41 TTM + 10 ADS) e encontrei **uma** lacuna real — agora fechada.

- **Auditoria:** ADS 100% coberto. No TTM, vários opcodes que tratávamos como no-op
  **também são no-op no `jc_reborn`** (`LOAD_PALETTE` 0xF05F, `SET_PALETTE_SLOT`,
  `SAVE_IMAGE1`, `SAVE_ZONE`, `DRAW_SCREEN`, `SET_FRAME1`) ⇒ fiéis. **Lacuna real:**
  `COPY_ZONE_TO_BG` (0x4204, 38×) + `RESTORE_ZONE` (0xA064) — o mecanismo de **camada de
  zonas salvas** do **gag do cargueiro gigante** (visitante que enche a tela).
- **Implementado:** `Surface::blit_zone` (copia uma zona não-transparente); `ttm_exec`
  ganha `saved_zones` e os opcodes 0x4204 (copia zona do layer p/ a camada salva, com o
  `+2` de largura do `jc_reborn`) e 0xA064 (libera a camada); os no-ops viram arms
  documentados. `ads_vm`/`ttm_vm` mantêm a camada e compõem **fundo → zonas salvas →
  threads** (idêntico ao `grUpdateDisplay`).
- **Testes:** `ttm_vm::copy_zone_to_bg_persists_after_clear` (pixel sobrevive ao clear do
  layer) e `restore_zone_releases_saved_zones`.

Confirmado: **nenhum opcode dos dados reais é mais ignorado silenciosamente** (cobertura
100%). ~108 testes; fmt + clippy `-D warnings` (com **e** sem `audio`) + suíte + release +
`real_data` — verdes.

**Próximo:** seguir conforme o usuário pedir.

---

## 2026-06-15 — Fidelidade #2: auditoria de render/timing + fix de z-order do feriado

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #29).

Auditoria do pipeline contra o `jc_reborn` (referência em `repos/`), com correção de uma
divergência real encontrada.

**Confirmado idêntico ao original (com citações):**
- **Paleta 6→8 bits:** `cor << 2` — igual a `jc_reborn/graphics.c:105-107` (e o nosso
  `pal.rs`). ✓
- **Tick = 20 ms:** `events.c:108` (`delay *= 20`); o app usa `ticks*20`. ✓
- **`SET_DELAY` mínimo 4 ticks:** `ttm.c:204` (`args[0] > 4 ? args[0] : 4`); o nosso
  `ttm_exec` faz `.max(4)`. ✓
- **Escalonador "espera = menor delay" entre threads** (`ads.c` `mini`): estrutura
  espelhada no `ads_vm` (`mini` sobre threads ativas). ✓

**Divergência corrigida — z-order do prop de feriado:**
- O `jc_reborn` (`graphics.c` `grUpdateDisplay`) compõe as camadas em: fundo → threads
  (Johnny) → **feriado por último (em cima)**. A nossa implementação anterior **assava** o
  prop no fundo (atrás do Johnny). Corrigido: `island.rs` volta a manter o feriado só na
  `holiday` layer e o `Show` agora faz `overlay_holiday` (compõe **por cima** via
  `Surface::compose_over`), idêntico ao original.
- Teste novo `show::holiday_prop_is_composited_on_top` (com a mesma semente, uma data de
  Natal adiciona pixels do prop vs uma data sem feriado). Validado **visualmente com os
  dados reais** (a árvore aparece corretamente sobre a cena).

**~106 testes** (engine +1). fmt, clippy `-D warnings` (com **e** sem `audio`),
`build --release`, e `real_data` — verdes.

**Próximo:** seguir a auditoria de fidelidade (timing fino do escalonador/maré) conforme
necessário, e demais pedidos.

---

## 2026-06-15 — Polimento #1: robustez do loader de dados

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #28).

Primeiro dos focos escolhidos pelo usuário (#1 polir, #2 fidelidade). Torna mais fácil o
app **achar os arquivos originais**.

- **`assets.rs`**: `data_candidates(explicit)` — ordem de busca: `--data` →
  `$WILSON_DATA_DIR` → diretório atual → diretório do executável, cada um também
  sondando uma subpasta `data/`. `find_data_dir` escolhe o 1º com `RESOURCE.MAP` (e cai
  no `--data` literal p/ erro claro). 
- **`main.rs`**: quando não acha, **lista todos os caminhos procurados** (mensagem de
  ajuda acionável) e menciona `WILSON_DATA_DIR`.
- **Testes**: precedência dos candidatos + `data/` subdir; teste gated que auto-detecta
  e carrega os dados reais via `WILSON_DATA_DIR`.

Validado: fmt, clippy `-D warnings` (com **e** sem `audio`), suíte; verificado o erro
listando os caminhos e a auto-detecção com os dados reais.

**Próximo:** #2 — fidelidade de render/timing (comparar com o original).

---

## 2026-06-15 — PIVÔ: remover o pack recriado, usar 100% os arquivos originais

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #27).

Decisão do usuário: a arte recriada **não estava ficando boa**; remover tudo e mudar o
foco para usar **100% os arquivos originais**.

- **`crates/wilson/src/assets.rs`**: de ~1560 linhas (pack procedural completo) para
  ~70 — só **`load(dir)`** (carrega `RESOURCE.MAP`/`RESOURCE.001` → `Archive`+`Palette`)
  e **`find_data_dir(explicit)`** (auto-detecção: `--data`, senão diretório atual ou ao
  lado do executável). Removidos: palette/`Canvas`/sprites/SCRs/TTMs/ADS recriados,
  `demo_archive`, `demo_ads*`, `vignette_*`, `ttm_for_ads`, Mary/Suzy/visitantes/easter
  eggs, etc.
- **`crates/wilson/src/main.rs`**: sem fallback demo — **exige** os dados (erro claro e
  saída se não achar). `audio` usa o diretório de dados resolvido. `/c` segue funcionando
  sem dados.
- **Decisão #2 atualizada** (era "híbrido/recriado" → **"100% originais"**) em
  `08-decisoes-e-status.md`, `CLAUDE.md`, `README.md`, `docs/INSTALL.md` e nota no doc 09.
- Mantidos (não são "assets recriados"): engine, janela, som, config/opções,
  persistência do dia, estatísticas, escala, ciclo dia-noite, empacotamento `.scr`, e o
  fix de composição de **props de feriado** no `island.rs` (faz os feriados aparecerem
  com `--data`).

**Validado com os dados originais** (`/tmp/realdata/dist`): teste gated `real_data` ok
(117 bmp, 10 scr, 41 ttm, 10 ads); o app **auto-detecta e carrega** os dados (som
inclusive); sem dados, mensagem de ajuda e saída limpa; `/c` ok. fmt + clippy `-D
warnings` (com **e** sem `audio`) + suíte + `build --release` — verdes.

**Próximo:** melhorias **sobre os dados originais** (a combinar).

---

## 2026-06-15 — Pack recriado: mapeamento por-tag + SOS na garrafa (dia 2)

> **Nota:** este trabalho do pack recriado foi **revertido** pelo PIVÔ acima
> (entrada de 2026-06-15). Mantido aqui como registro cronológico.

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #26).

Desbloqueia cenas **por tag** (não só por arquivo `.ADS`): agora um mesmo `.ADS` pode
mostrar uma animação diferente por beat. Estreia com o **SOS na garrafa** (beat do dia 2).

- **`assets.rs`**: `demo_ads_multi(default, overrides)` — gera um `.ADS` com uma sequência
  por tag (cada `tag: ADD_SCENE; PLAY_SCENE`), aproveitando que o `play_chunk` **para no
  `PLAY_SCENE`** e que tags desconhecidas caem no offset 0 (sequência default, tag
  sentinela `0x00FF`). `bottle_sprite()` (frame 9) + `sos_ttm()` (Johnny + garrafa
  derivando ao mar). `JOHNNY.ADS` → `demo_ads_multi("WAVE.TTM", [(2,"SOS.TTM")])`.
- **Teste comportamental**: via `AdsVm`, a tag 2 (SOS) compõe um frame **diferente** da
  tag 1 (wave) — prova o dispatch por-tag de ponta a ponta.

**110 testes** (40 wilson [+1: per-tag] + 35 dgds + 35 engine). fmt, clippy `-D warnings`
(com **e** sem `audio`), `build --release`. Validado visualmente (a garrafa derivando).

---

## 2026-06-15 — Pack recriado: easter egg da dança da chuva (nuvem → raio)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #25).

Primeiro easter egg recriado: a **"dança da chuva"** — uma nuvem solitária se forma
sobre o Johnny e, em vez de chuva, **solta um raio** nele. Via `MISCGAG.ADS` (arquivo só
de gags, on-island — sem o problema de mistura ilha/cutaway).

- **`assets.rs`**: `raincloud_sprite()` (frame 7) e `bolt_sprite()` (frame 8, zigue-zague
  dourado); `raindance_ttm()` desenha a nuvem sobre o Johnny e pisca o raio. `ttm_for_ads`:
  `MISCGAG.ADS → RAIN.TTM`.
- Validado **visualmente** (nuvem + raio + Johnny).

**109 testes** (39 wilson + 35 dgds + 35 engine). fmt, clippy `-D warnings` (com **e**
sem `audio`), `build --release`.

**Próximo:** mais easter eggs (SOS na garrafa) e demais melhorias.

---

## 2026-06-15 — Pack recriado: Suzy + cenário de cutaway (corrige fundo preto)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #24).

Corrige um gap real: cenas **cutaway** (fora da ilha, sem `ISLAND`) renderizavam a figura
sobre **fundo preto** (`AdsVm` começa com `Surface::new(_,0)`). Agora a `SUZY.ADS` traz a
**Suzy num cenário de praia/resort**.

- **`assets.rs`**: `beach_scr()` = `BEACH.SCR` (céu+mar+areia, guarda-sol listrado,
  toalha rosa); `suzy_sprite()` = Suzy de maiô rosa (`JDEMO.BMP` frame 6); cor `PINK`.
  `suzy_ttm()` faz **`LOAD_SCREEN "BEACH.SCR"`** (preenche o fundo da cena cutaway) +
  desenha a Suzy na areia. `ttm_for_ads`: `SUZY.ADS → SUZY.TTM`.
- `LOAD_SCREEN` (`0xF01F`) confirmado no decoder (string NUL-terminada par); nome de 9
  chars (`BEACH.SCR`) → 10 bytes par.
- Validado **visualmente** (cutaway: Suzy na toalha, guarda-sol, mar — sem mais preto).

**109 testes** (39 wilson + 35 dgds + 35 engine). fmt, clippy `-D warnings` (com **e**
sem `audio`), `build --release`.

> Limitação: `JOHNNY.ADS` mistura cenas de ilha (#2/#3/#4/#5) e cutaway (#1 avião, #6
> escritório) no mesmo arquivo; como o mapeamento recriado é por *arquivo* (não por tag),
> esses dois cutaways do Johnny seguem sem cenário próprio por ora.

**Próximo:** easter eggs recriados (SOS na garrafa, dança da chuva) e demais melhorias.

---

## 2026-06-15 — Pack recriado: visitantes (barco se aproximando)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #23).

Mais um passo da paridade visual: as cenas de `VISITOR.ADS` agora mostram um **barco
se aproximando** da ilha (todas são on-island, então compõem como a Mary).

- **`assets.rs`**: `boat_sprite()` — lancha 30×26 (casco, cabine, passageiro acenando,
  esteira de espuma), `JDEMO.BMP` frame 5 (sprite de tamanho próprio, suportado pelo
  `DRAW_SPRITE`). `visit_ttm()`: Johnny acena na ilha enquanto o barco **desliza da
  direita** se aproximando a cada passo. `ttm_for_ads`: `VISITOR.ADS → VISIT.TTM`.
- Validado **visualmente** (sheet de 6 frames: 4 ações + Mary + barco).

**109 testes** (39 wilson + 35 dgds + 35 engine). fmt, clippy `-D warnings` (com **e**
sem `audio`), `build --release`.

**Próximo:** Suzy/cutaways (precisa de cenário) e easter eggs (SOS na garrafa, dança da
chuva) — ver doc 09.

---

## 2026-06-14 — Pack recriado: Mary, a sereia

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #22).

Continuação da paridade visual do pack recriado: a **sereia Mary** agora aparece nas
cenas dela (dias 1/4/5/7/8 são beats de `MARY.ADS`).

- **`assets.rs`**: `mary_sprite()` — sereia 16×64 (cabelo loiro esvoaçante, top de
  concha, cauda verde segmentada com nadadeira), adicionada como `JDEMO.BMP` frame 4.
- **`mary_ttm()`**: TTM de duas figuras — Johnny na ilha + a sereia na água ao lado,
  ambos balançando fora de fase. `ttm_for_ads`: `MARY.ADS → MARY.TTM`.
- Validado **visualmente** (sheet das 5 frames: as 4 ações do Johnny + a sereia, todas
  reconhecíveis).

**109 testes** (39 wilson + 35 dgds + 35 engine). fmt, clippy `-D warnings` (com **e**
sem `audio`), `build --release`.

**Próximo:** Suzy / visitantes / easter eggs recriados (doc 09) e demais melhorias.

---

## 2026-06-14 — Pack recriado: ações por categoria (parar de só ficar parado)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #21).

Primeiro passo para fechar a paridade *visual* do pack recriado (ver [09](knowledge-base/09-paridade-e-easter-eggs.md)).
Antes, **todas** as cenas tocavam o mesmo TTM (Johnny parado); agora cada **categoria de
`.ADS`** toca uma **ação recriada distinta**.

- **`assets.rs`**: 4 poses do náufrago (`Pose::{Stand,Wave,Fish,Read}`) desenhadas a
  partir de uma base comum (`draw_castaway_base` + braços/props por pose: braço erguido
  acenando, vara de pesca com linha, livro aberto). `JDEMO.BMP` agora tem as 4 poses.
- **`vignette_ttm(steps)`**: TTM genérico que cicla `(frame, y)` — `DRAW_SPRITE` usa o
  arg `frame` para escolher a pose (descoberto em `ttm_exec`). Quatro vinhetas:
  `STAND/WAVE/FISH/READ.TTM` (acenar alterna pose erguida/baixa; as outras "respiram").
- **`ttm_for_ads`**: mapeia categoria→ação — FISHING→pescar, ACTIVITY→ler,
  STAND/WALKSTUF/BUILDING→parado, e cenas de personagem/visitante/gag→acenar. Cada
  `.ADS` referencia o TTM da sua categoria.

Validado **visualmente** (pose sheet renderizado: as 4 poses são distintas e
reconhecíveis). **109 testes** (39 wilson [+2: variedade por categoria, poses distintas]
+ 35 dgds + 35 engine). fmt, clippy `-D warnings` (com **e** sem `audio`), `build
--release`.

> Ainda é o começo: as ações são por *categoria* (não por cena), e a arte é 16×64. Os
> próximos passos (personagens Mary/Suzy, visitantes, easter eggs raros) seguem no doc 09.

**Próximo:** mais ações/cenas recriadas e demais melhorias.

---

## 2026-06-14 — Auditoria de paridade e easter eggs (knowledge-base 09)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #20).

Auditoria pedida pelo usuário ("não perder nenhum recurso"): confronto da bíblia de
conteúdo (§02) com o que já está implementado.

- **`docs/knowledge-base/09-paridade-e-easter-eggs.md`** (novo): conclusão e tabelas de
  status. **Achado principal:** com `--data` o engine **interpreta os scripts originais**,
  então **todos os 63 cenas/gags/easter-eggs/visitantes/beats aparecem** (paridade total
  de conteúdo, validada). O **pack recriado** tem a **lógica completa** (diretor sorteia
  tudo: 11 dias, beats, 4 feriados, maré/noite/jangada) mas o **visual ainda é
  placeholder** (Johnny parado/andando) — recriar as 63 animações é trabalho de conteúdo
  futuro, priorizado no doc.
- Confirmada a paridade de **lógica** (com testes existentes): 63 cenas, arco de 11 dias,
  beats de enredo, 4 feriados (faixas exatas), jangada (5 estágios), maré/noite.
- Linkado no índice da KB (`README.md`).

Incremento de **documentação** (sem código): os 107 testes seguem verdes.

**Próximo:** começar a fechar a paridade *visual* do pack recriado (animações por
categoria) e demais melhorias.

---

## 2026-06-14 — Melhoria: estatísticas de uso (sessões, tempo, maior dia)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #19).

Mais uma melhoria da lista (Fase 4). Contadores vitalícios persistidos ao lado da config
e do estado do dia.

- **`crates/wilson/src/stats.rs`** (novo): `Stats { sessions, total_secs, max_day }` em
  `stats.txt` (mesmo diretório de estado; best-effort, sem pânico). `note_day` guarda o
  maior dia (1–11); `summary()`/`format_duration()` formatam para exibição.
- **`main.rs`**: conta a sessão no início do modo "mostrar" (não em `/c`), acumula o
  tempo (recalculado de `session_start`, flush a cada 30 s e em `LoopExiting`) e registra
  o maior dia. O verbo `/c` agora também imprime o resumo das estatísticas.
- Nota: HD por render interno em alta foi adiado de propósito — o engine é 640×480 por
  design (coordenadas originais) e a saída nítida em telas grandes já vem da tela cheia +
  escala `integer`; um render interno em alta seria um rewrite grande e arriscado p/ a
  paridade.

**107 testes** (37 wilson [+5 stats] + 35 dgds + 35 engine). Validado: fmt, clippy `-D
warnings` (com **e** sem `audio`), `build --release`; `wilson /c` mostra as estatísticas.

**Próximo:** auditoria de easter-eggs/paridade e demais melhorias.

---

## 2026-06-14 — Empacotamento `.scr` + CI de release (Windows/Linux)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #18).

Fecha a Fase 2d (4/4) e abre a Fase 3 (empacotamento). O app já é **standalone** (asset
pack embutido) e já trata os verbos `/s /p /c`, então faltava só **produzir os binários
distribuíveis**.

- **`.github/workflows/release.yml`** (novo): em **tag `v*`** (e via `workflow_dispatch`),
  builda em `windows-latest` e `ubuntu-latest` e publica artefatos:
  - Windows: `wilson.scr` (o exe renomeado — é o que o Windows espera) + `wilson.exe`.
  - Linux: `wilson-linux-x86_64.tar.gz`.
  - Em tag, anexa tudo a uma **GitHub Release** (`softprops/action-gh-release`);
    `workflow_dispatch` deixa os artefatos baixáveis para teste. ALSA instalado no Linux.
- **`docs/INSTALL.md`** (novo) + seção no README: como instalar o `.scr` no Windows
  (botão direito → Instalar, ou copiar p/ System32), rodar no Linux, compilar e publicar
  releases (push de tag). Documentada a limitação do preview `/p` (miniatura em branco).

Incremento de **infra + docs** (sem código Rust), então a `ci.yml` segue verde
(102 testes). YAML do workflow validado; o `release.yml` roda só em tag/dispatch.

**Próximo:** mais melhorias — resolução nativa/HD, estatísticas, auditoria de
easter-eggs/paridade.

---

## 2026-06-14 — Melhoria: ciclo dia-noite real de 24h (opcional)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #17).

Segunda melhoria da lista. O original usa um ciclo **acelerado de 8h** (noite quando
`hora % 8 ∈ {0,7}`); agora há também um ciclo **real de 24h** (noite 20:00–06:00, pelo
relógio), selecionável — **sem perder o comportamento original** (que segue sendo o
padrão e mostra cenas noturnas em qualquer hora).

- **`wilson-engine/story.rs`**: enum `DayNight { Original, Real24h }` (+`parse`/`as_str`),
  `is_night_24h`, `is_night_mode`; `Director` ganha o campo `daynight` + builder
  `with_daynight`; `plan_run` usa o modo. Exportado em `lib.rs`.
- **`wilson` (config)**: opção `daynight=original|real24h` no `config.txt` + flag
  `--daynight`; `main.rs` aplica via `Director::with_daynight`; `/c` mostra o modo.
- README + tabela de opções atualizados.

**102 testes** (32 wilson + 35 dgds + 35 engine [+2: ciclo 24h, diretor dirige o
plan_run]). Validado: fmt, clippy `-D warnings` (com **e** sem `audio`), `build --release`;
`wilson /c --daynight real24h` confirma o override.

**Próximo:** empacotamento `.scr` + CI de release (artefatos Win/Linux).

---

## 2026-06-14 — Fase 2d: polimento funcional — config + opções (tela cheia, escala, som, velocidade)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #16).

O usuário pediu para **implementar todas as melhorias** (em incrementos 100%). Começo
pelo polimento funcional, que dá a base para os próximos toggles.

- **`crates/wilson/src/config.rs`** (novo): `Config` (windowed, mute, speed%, scale)
  lido de `config.txt` no diretório de estado do usuário (ao lado do `state.txt`;
  `state_dir` agora é `pub(crate)`), com defaults sensatos + flags de CLI que vencem o
  arquivo (sem persistir). Best-effort, nunca entra em pânico.
- **`scale.rs`**: três modos — **fit** (letterbox, padrão), **stretch** (preenche) e
  **integer** (múltiplo inteiro, pixels nítidos; cai p/ fit se a janela for menor);
  `ScaleMode` + dispatcher + refactor (`blit_scaled`).
- **App agora roda em TELA CHEIA por padrão** (comportamento de screensaver; `--windowed`
  p/ dev). `--mute` (não abre dispositivo de áudio), `--speed 25–400`, `--scale`.
  Verbo `/c` imprime as opções + caminho do arquivo; `/p` sai limpo; parser de verbos
  (`/c`,`-s`,`/p:HWND`) testável.
- **README** atualizado com a tabela de opções e os verbos de screensaver.

**100 testes** (32 wilson [+config/scale/verbos] + 35 dgds + 33 engine). Validado: fmt,
clippy `-D warnings` (com **e** sem a feature `audio`), `build --release`; `wilson /c`
imprime a config corretamente.

**Próximo:** ciclo dia-noite real de 24h (opcional, mantendo o de 8h do original);
depois empacotamento `.scr`/instaladores e mais melhorias.

---

## 2026-06-14 — Fase 2d (3/4): arte recriada melhor + props de feriado visíveis

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #15).

Terceiro passo da Fase 2d: o asset pack recriado (copyright-free, **desenhado em
código**) deixou de ser retângulos chapados e passou a evocar o original. **Validado
visualmente contra os dados REAIS** do usuário (renderizei o original como referência).

- **`crates/wilson/src/assets.rs`** reescrito com um mini-canvas de pixel-art (elipses,
  linhas, discos, dither ordenado de Bayer) e sprites procedurais:
  - **Céu + horizonte + oceano** (antes era oceano até o topo): céu ciano de dia / azul
    estrelado de noite, faixa de horizonte, gradiente de mar com espuma; à noite, lua +
    rastro de brilho na água.
  - **Ilha plana e dourada** com **anel de espuma**, duna sombreada e textura (antes um
    cilindro de areia); **palmeira** com tronco avermelhado segmentado e folhas grandes
    caídas; **nuvens** fofas (sem mais "buracos"); **ondas** em escamas suaves; **jangada**
    que cresce com o dia (logs amarrados); **props de feriado** (abóbora, pote, pinheiro,
    fogos); **Johnny** mais parecido com um náufrago (cabelo/barba, camisa rasgada,
    bermuda) e **ancorado na base** (16×64) para pisar na ilha.
- **Engine (`island.rs`):** o **prop de feriado agora é composto no cenário** (antes a
  `holiday_layer` existia mas nunca era desenhada → feriados invisíveis). Mantém a
  camada separada para quem quiser usá-la.
- Ferramenta de screenshot **gated** (`WILSON_DUMP=<dir>`, opcional `WILSON_REAL_DIR`)
  para render end-to-end de demo **ou** dos dados reais — no-op no CI.

**Validação com os dados reais** (`dist.zip`/`jc_reborn.msi` do usuário): teste gated
`real_data` ✅ (117 bmp, 10 scr, 41 ttm, 10 ads); render do original confere; com o fix,
o **pinheiro de Natal aparece** na ilha tanto no pack recriado quanto nos dados reais.

**85 testes** (17 wilson + 35 dgds + 33 engine). Validado local: fmt, clippy `-D
warnings` (com **e** sem a feature `audio`), `build --release`, todos verdes.

**Próximo (2d, 4/4):** empacotamento `.scr` (Windows screensaver) / instaladores.

---

## 2026-06-14 — Fase 2d (2/4): persistência do dia (arco de 11 dias entre sessões)

**Branch `claude/affectionate-gates-6oc4we`** (a partir da `main` pós-merge do PR #14).

Segundo passo da Fase 2d. Antes, o `Director` sempre começava no **dia 1** a cada
lançamento; agora o **arco de 11 dias continua de onde parou** entre sessões.

- **Engine:** novo acessor **`Show::day_state() -> (u8, i32)`** (current_day,
  stored_yday) para o host ler e persistir. (O `Director` já tinha a lógica de
  `advance_day`: incrementa quando o dia do calendário muda, com clamp 1–11.)
- **App:** novo módulo **`crates/wilson/src/state.rs`** (`DayState`) — carrega/grava
  `current_day`+`stored_yday` num arquivo de texto no diretório de estado do usuário
  (Windows `%APPDATA%\WilsonReborn`; senão XDG `$XDG_STATE_HOME` ou
  `~/.local/state/wilson-reborn`). **Zero deps** (resolve o diretório via env vars).
  **Best-effort:** arquivo ausente/ilegível ⇒ começa no dia 1, nunca entra em pânico.
- **`main.rs`:** no startup, `DayState::load()` → `Director::new(dia, yday)` (ou dia 1);
  a cada frame, `show.set_clock(clock::now())` (vira o dia à meia-noite mesmo numa
  sessão longa) e **salva quando o dia muda** (guardado por `last_saved`, ~1 escrita/sessão).

**83 testes** (15 wilson [+5: round-trip parse/serialize, save/load, rejeições] + 35
dgds + 33 engine [+1: dia avança e é observável via `day_state`]). Validado local: fmt,
clippy `-D warnings` (com **e** sem a feature `audio`), `build --release`, todos verdes.

**Próximo (2d, 3/4):** arte recriada melhor (asset pack copyright-free).

---

## 2026-06-14 — Fase 2d (1/4): som (`.wav`) via `rodio`

**Branch `claude/audio`** (a partir da `main` pós-merge do PR #13).

Primeiro passo da Fase 2d (ordem combinada: **som** → persistência do dia → arte
recriada → empacotamento `.scr`). O engine já emitia os ids de efeito por frame
(`Frame.sounds: Vec<u16>`); agora o app os **toca**.

- Novo módulo **`crates/wilson/src/audio.rs`** — um `Audio` que carrega `soundN.wav`
  (0–24) do diretório de dados (`--data`) e toca via `rodio` (`OutputStream`/`Sink`/
  `Decoder`, em background com `detach`). Os `.wav` são os efeitos originais
  (extraídos do `jc_reborn.msi`); **não** são redistribuídos.
- **Atrás de uma feature opcional `audio`** (ligada por padrão; `rodio` com
  `default-features=false, features=["wav"]`). **Degrada para silêncio** sem a feature,
  sem dispositivo de áudio, ou sem os arquivos — **nunca entra em pânico** (essencial p/
  o CI headless). `main.rs`: `for &id in &frame.sounds { audio.play(id); }`.
- **CI:** deps de áudio (ALSA) adicionadas no Linux — passo `apt-get libasound2-dev
  pkg-config` (Ubuntu) e `alsa-lib-devel pkgconf-pkg-config` no container Fedora.

**77 testes** (10 wilson [+2: filename, silêncio sem dispositivo] + 35 dgds + 32
engine). Validado local: fmt, clippy `-D warnings` (com **e** sem a feature `audio`),
`build --release`, todos verdes. **Rodar com som:** `cargo run -p wilson -- --data <dir>`.

**Próximo (2d, 2/4):** persistência do dia da história (arco de 11 dias entre sessões).

---

## 2026-06-14 — Fase 2c: validação com dados REAIS + escala 4:3

**Branch `claude/real-data`** (a partir da `main`, que o usuário atualizou com os assets
originais: `dist.zip` e `repos/jc_reborn.msi`).

Extraí os dados autênticos (md5 do `RESOURCE.001` confere) e **validei o engine de ponta
a ponta contra eles** — a lacuna que faltava:
- `Archive::parse` no `RESOURCE.001` real: 180 recursos (pal=1, bmp=117, scr=10, ttm=41,
  ads=10; `FILES.VIN` ignorado). **LZW + ~37 mil instruções TTM/ADS decodificadas sem
  erro.** Centenas de frames renderizados; **o Johnny original aparece corretamente**
  (screenshots enviados ao usuário).
- Capturado por um **teste de integração gated** `crates/wilson-dgds/tests/real_data.rs`
  (pulado se `WILSON_DATA_DIR` não estiver setado → CI passa sem dados copyright).
- **Polimento:** escala com **proporção 4:3 + letterbox** (`scale_rgba_to_argb_fit`) no
  app, em vez de esticar a imagem.

**75 testes** (8 wilson + 35 dgds [34 lib + 1 integração] + 32 engine). Validado local:
fmt, clippy `-D warnings`, build release, todos verdes; e o teste gated passa com os
dados reais.

**Próximo (2d):** som (`.wav`), persistência do dia da história, arte recriada melhor,
empacotamento `.scr`.

---

## 2026-06-14 — Fase 2b: app de janela `wilson` (o Johnny na tela!)

**Branch `claude/app-window`** (a partir da `main` pós-merge do PR #11).

Novo crate **`wilson`** (binário): janela ao vivo com **winit 0.29 + softbuffer 0.4**
(buffer de CPU; optou-se por `softbuffer` em vez de `pixels/wgpu` — mais leve, sem
stack de GPU, CI mais rápido). Roda o `Show`, faz `Frame.surface.to_rgba(paleta)` e
escala (nearest) para a janela; qualquer tecla/clique encerra (comportamento de
screensaver). Verbos de screensaver do Windows (`/s`,`/p`,`/c`) aceitos.

Decisão do usuário (assets): **pacote recriado** — então o app traz um **asset pack
procedural embutido** (copyright-free: oceano + ilha de areia com palmeira + figura que
caminha), semente do pacote redistribuível. `--data <dir>` carrega os `RESOURCE.*`
originais (loader `assets::load_real`). Relógio civil sem deps (`clock`, alg. de
Hinnant). Escala testável (`scale`).

CI: deps de GUI adicionadas ao job Fedora (`wayland-devel libxkbcommon-devel
libX11-devel`) por segurança (winit/softbuffer usam dlopen, mas garante o link).

**74 testes** (8 wilson + 34 dgds + 32 engine), incl. o asset pack recriado
renderizando algo além do oceano. Validado local: fmt, clippy `-D warnings`, build
release, 74/74. Janela não roda no CI (sem display) — só compila; testada por inspeção
+ build. **Rodar:** `cargo run -p wilson` (demo) ou `cargo run -p wilson -- --data <dir>`.

**Próximo (2c):** arte recriada melhor, som (`.wav`), persistência do dia, e
empacotamento `.scr`/instaladores.

---

## 2026-06-14 — Fase 2a: integração `Show` (crate `wilson-engine`)

**Branch `claude/engine-integration`** (a partir da `main` pós-merge do PR #10).

Amarra tudo num **gerador de frames** (`show`), espelhando o loop de `storyPlay`:
- `Show::next_frame()` planeja um run (Diretor → `StoryRun`), constrói a `Island`, e
  para cada cena: faz o Johnny **caminhar** (`Walker`, compondo o sprite sobre o fundo
  da ilha, com oclusão atrás da palmeira) e então toca a cena **ADS** (`AdsVm`) sobre
  o fundo da ilha; ao esgotar as cenas, planeja o próximo run. Relógio (`Clock`)
  injetado (testável). Recursos ausentes **pulam** a cena (degrada sem travar).
- Suporte: `AdsVm::set_background` (compor sobre a ilha) e `Island::offset`/`redraw_tree`.

**66 testes** (34 dgds + 32 engine): 400 frames cobrindo walks + cenas + troca de run,
e o caso de ADS ausente (frames em branco, sem travar).
Validado local: fmt, clippy `-D warnings`, build release, 66/66.

**Próximo:** Fase 2b — backend de render real (pixels/wgpu): `Frame.surface.to_rgba`
numa janela, modos de screensaver (`.scr` Win, fullscreen Linux), com os `RESOURCE.*`
do usuário. Aí o Johnny aparece na tela.

---

## 2026-06-14 — Fase 1h: render da ilha + Fase 1 completa (crate `wilson-engine`)

**Branch `claude/engine-island-render`** (a partir da `main` pós-merge do PR #9).

Porte de `island.c` (módulo `island`): `Island::build` pinta o cenário estático numa
`Surface` de fundo — tela `OCEAN0{0,1,2}`/`NIGHT`, jangada (`MRAFT`, posição muda com
maré), nuvens (`BACKGRND` 15–17, nº/vento aleatórios, espelhadas), ilha/tronco/folhas/
sombra (sprites 0/13/12/14), e na maré baixa praia+rocha (1/2). `animate_waves` faz a
animação cíclica das ondas (alta: 3 posições; baixa: 4) com os contadores do original.
Props de feriado (`HOLIDAY`) ficam numa camada própria. Tudo headless/testável.

**64 testes** (34 dgds + 30 engine): fundo+ilha+jangada nas posições certas, maré baixa
+ animação sem panic, e camada de feriado (árvore de Natal).
Validado local: fmt, clippy `-D warnings`, build release, 64/64.

### ✅ Fase 1 (engine) completa
Toda a lógica do engine está implementada e testada **headless**: dados →
descompressão → recursos → instruções → TTM → escalonador ADS → diretor (11 dias/
feriados) → pathfinding → walk → render da ilha. **Próximo (Fase 2):** uma camada de
integração que junta diretor+walk+ADS+ilha numa `Surface` por frame, e um **backend de
render real** (pixels/wgpu) + janela/screensaver — quando o Johnny aparece na tela.

---

## 2026-06-14 — Fase 1g: walk animation (crate `wilson-engine`)

**Branch `claude/engine-walk-animation`** (a partir da `main` pós-merge do PR #8).

Porte de `walk.c` + `walk_data.h`:
- `walk_data` (**gerado por script** `/tmp/gen_walk.py` a partir do C — 489 frames
  `[flip, x+1, y, sprite]` + tabelas de bookmarks/turns/headings). Os dados vêm do
  executável `SCRANTIC.SCR`, não do `RESOURCE.001`.
- `walk`: `Walker` (máquina de estados `walkInit`/`walkAnimate`) que usa `calc_path`
  + a tabela e produz um `WalkFrame` por chamada (virar → andar → chegar) até a
  chegada (delay 80). Expõe `flip/x/y/sprite/delay/behind_tree` (este último para o
  render redesenhar tronco/folhas ao cruzar D↔E). Rendering fica a cargo do chamador.

**61 testes** (34 dgds + 27 engine): caminhada entre todos os pares de spots
(termina, chega no spot certo, última pose com delay 80), giro no mesmo spot,
`behind_tree` na rota direta D↔E, e a regra de `turn_increment`.
Validado local: fmt, clippy `-D warnings`, build release, 61/61.

**Próximo:** Fase 1h — render da ilha (porte de `island.c`: fundo `OCEAN/NIGHT`,
jangada `MRAFT`, nuvens/ondas `BACKGRND`, props de feriado `HOLIDAY`). Depois o
backend de render real (Fase 2).

---

## 2026-06-14 — Fase 1f: pathfinding entre spots (crate `wilson-engine`)

**Branch `claude/engine-pathfinding`** (a partir da `main` pós-merge do PR #7).

Porte de `calcpath.c` + `calcpath_data.h` (módulo `path`): a **matriz de adjacência de
2ª ordem** `WALK_MATRIX[prev][cur][next]` (a rota permitida depende de onde Johnny
veio; o 1º salto usa a linha "de qualquer spot") e a enumeração DFS de caminhos
simples. `calc_paths(from,to)` lista todas as rotas; `calc_path(from,to,rng)` sorteia
uma. **57 testes** (34 dgds + 23 engine): um teste cobre **todos os 36 pares** de spots
(rota existe + começa/termina certo + simples + cada salto respeita a matriz),
validando a transcrição da tabela. Validado local: fmt, clippy `-D warnings`, build
release, 57/57.

**Próximo:** Fase 1g — walk animation (frames de `walk_data.h` + máquina de estados de
`walk.c`); depois render da ilha; depois backend de render real.

---

## 2026-06-14 — Fase 1e: diretor de história (crate `wilson-engine`)

**Branch `claude/engine-story-director`** (a partir da `main` pós-merge do PR #6).

Porte de `story.c` + `story_data.h` como **lógica pura testável** (data/hora/RNG
injetados):
- `rng` (extraído do `ads_vm`): `Rng` xorshift compartilhado.
- `story`: tabela das **63 cenas** (`STORY_SCENES`) com flags/spots/headings/dia;
  `pick_scene` (seleção ponderada por flags+dia), `holiday_for_date` (Halloween/
  S.Patrício/Natal/Ano Novo via MMDD), `is_night` (ciclo 8h), `raft_for_day`,
  `island_from_scene` (maré/posição aleatória/jangada/feriado). `Director` com
  `advance_day` (ciclo 1–11, avança por mudança de data real) e `plan_run` que
  produz um `StoryRun` (cena final + cadeia de 6–19 cenas ambiente com walk entre
  spots + estado da ilha), espelhando `storyPlay`.

Saída é um **plano** (`StoryRun`/`ScenePlay`) que uma camada futura alimenta ao
`AdsVm` (+ walk + render). **54 testes** (34 dgds + 20 engine), incl. os 11 beats de
dia conferidos contra a história, feriados, noite/jangada, clamp/wrap do dia e
invariantes do plano. Validado local: fmt, clippy `-D warnings`, build release, 54/54.

**Próximo:** Fase 1f — walk/pathfinding entre os 6 spots (porte de `walk.c`/`calcpath.c`
+ tabelas `walk_data.h`/`calcpath_data.h`); depois render da ilha; depois backend real.

---

## 2026-06-14 — Fase 1d: escalonador ADS multi-thread (crate `wilson-engine`)

**Branch `claude/engine-ads-scheduler`** (a partir da `main` pós-merge do PR #5).

Porte do `adsPlay`/`adsPlayChunk`/`adsLoad` (`ads.c`) — junta várias animações TTM
numa cena completa. Refatoração para um núcleo compartilhado:
- `ttm_exec`: `TtmSlot` (instruções+tags+sprites), `TtmThread` (estado+camada) e
  `run_frame()` — execução de uma thread por frame. `TtmVm` (Fase 1c) reescrito sobre
  ele (sem mudar a API/testes); fundo (`LOAD_SCREEN`) é global, sprites por slot.
- `ads_vm`: `AdsVm::next_frame()` faz **uma iteração** do escalonador cooperativo de
  timestep variável: roda threads com timer 0, compõe camadas, calcula `mini`,
  decrementa timers, e no pós-processamento aplica goto, decrementa `sceneTimer`
  (ADD_SCENE negativo = duração), re-arma `sceneIterations` (positivo = nº de vezes)
  ou encerra + dispara gatilhos `IF_LASTPLAYED`. `adsPlayChunk` com blocos
  RANDOM (peso) / OR / IF_NOT_RUNNING / PLAY_SCENE / END / GOSUB_TAG. RNG xorshift
  determinístico (testes reprodutíveis).

**45 testes** (34 dgds + 11 engine), incl. cena ADS fim-a-fim (ADD_SCENE→TTM→frame
composto→término) e bloco RANDOM escolhendo exatamente uma cena.
Validado local: fmt, clippy `-D warnings`, build release, 45/45 testes.

**Próximo:** Fase 1e — diretor (`story.c`: ciclo de 11 dias, seleção de cenas,
feriados/maré/noite), walk/pathfinding entre spots e desenho da ilha; depois, backend
de render real.

---

## 2026-06-14 — Fase 1c: interpretador TTM headless + `Surface` (novo crate `wilson-engine`)

**Branch `claude/engine-ttm-vm`** (a partir da `main` pós-merge do PR #4).

Primeiro crate de runtime. Executa **uma thread TTM** desenhando numa `Surface`
indexada (headless, sem janela/GPU) — núcleo da animação, testável de forma
determinística. Porte fiel de `ttm.c`/`graphics.c`:
- `surface`: framebuffer indexado + primitivas (pixel, linha/círculo Bresenham, rect
  com clip, blit com cor-chave + flip), composição de camadas e `to_rgba` (paleta).
  `TRANSPARENT = 0xFF` (sentinela; cor-chave magenta do original).
- `ttm_vm`: `TtmVm::step()` roda opcodes até `UPDATE` (frame) ou fim; resolve
  `LOAD_SCREEN`/`LOAD_IMAGE` via `Archive`; `DRAW_SPRITE x,y,frame(slot interno),slot`;
  coords assinadas + offset `dx/dy`; clip só afeta rect+sprite (como no original);
  `PLAY_SAMPLE` vira evento de som no frame; `PURGE`/fim → `Finished`.
- Pendentes para fases seguintes (no-op por ora, como o original já faz nos seus
  stubs): saved-zones (`COPY_ZONE_TO_BG`/`SAVE_ZONE`), e looping por `sceneTimer`
  (é responsabilidade do ADS).

**43 testes** (34 dgds + 9 engine), incl. fim-a-fim load→draw→update com
transparência e composição. Validado local: fmt, clippy `-D warnings`, build release,
43/43 testes.

**Próximo:** Fase 1d — escalonador ADS (até 10 threads TTM + composição de camadas +
encadeamento reativo/RANDOM), usando `decode_ads`.

---

## 2026-06-14 — Fase 1b: disassembler de bytecode TTM/ADS (crate `wilson-dgds`)

**Branch `claude/dgds-bytecode-decoder`** (a partir da `main` pós-merge do PR #3).

Decodifica os bytecodes (que a Fase 1a expôs como bytes) em **instruções tipadas**:
- `ttm`: `decode_ttm` / `TtmInstruction` / `TtmArgs` (`Words`/`Str`) + `ttm_opcode_name`.
  Regra: nibble baixo = nº de args; `0xF` = string NUL-terminada com padding par.
- `ads`: `decode_ads` / `AdsInstruction` + `ads_opcode_info` (nome + nº de args fixo).
  Opcodes fora da tabela = `:TAG` (0 args), como no disassembler de referência.
- Conveniências `Ttm::instructions()` / `Ads::instructions()`.

Espelha exatamente `repos/jc_reborn/dump.c` (dumpTtm/dumpAds). Args ficam como `u16`
crus (o sinal — ex.: arg3 de `ADD_SCENE` — é reinterpretado pelo futuro interpretador).
**34 testes** (era 30): args/strings TTM (padding par/ímpar), opcode desconhecido
consome args, opcodes/tag ADS e arg3 negativo.
Validado local: fmt, clippy `-D warnings`, build release, 34/34 testes.

**Próximo:** Fase 1c — interpretadores executáveis (precisam de uma abstração de
render/áudio; provável novo crate `wilson-engine`).

---

## 2026-06-14 — Fase 1a: parsers de recursos + Archive (crate `wilson-dgds`)

**Branch `claude/dgds-resource-parsers`** (a partir da `main` pós-merge do PR #2).

Completa a **camada de decodificação de recursos**, sobre as primitivas da Fase 0:
- `reader.cstr()` — string NUL-terminada de tamanho variável (espelha o `getString`
  do jc_reborn; tabelas RES/TAG são empacotadas, não campos fixos de 40 bytes).
- `pixels::decode_4bpp` — 4bpp → índices de paleta (nibble alto primeiro), compartilhado.
- `scr` — imagem de tela cheia (`SCR:`/`DIM:`/`BIN:`), decodificada para índices.
- `bmp` — folha de sprites (`BMP:`/`INF:`/`BIN:`): N imagens, cada uma decodificada.
- `ttm` — script de animação (`VER/PAG/TT3/TTI/TAG`): versão, páginas, **bytecode**
  descomprimido e tabela de tags.
- `ads` — script de sequência (`VER/ADS/RES/SCR/TAG`): versão, tabela **RES**
  (slot→`.TTM`), **bytecode** e tags.
- `archive` — carregador que liga `RESOURCE.MAP` + `RESOURCE.001`, decodifica cada
  recurso por tipo e ignora desconhecidos (`.VIN`).

Tudo fiel ao `jc_reborn` (`resource.c`, `graphics.c`, `utils.c`) — sem parser genérico
de chunk (cada tipo tem layout próprio). **30 testes** (era 20) com fixtures sintéticas.
Validado local: fmt, clippy `-D warnings`, build release, 30/30 testes.

**Próximo:** Fase 1b — decodificar o **bytecode TTM/ADS** em instruções (disassembler) e,
depois, os interpretadores executáveis.

---

## 2026-06-14 — Fase 0: camada de dados (crate `wilson-dgds`)

**Contexto:** decisões confirmadas pelo usuário — Rust, assets híbridos, todas as
melhorias, licença GPLv3. Início da implementação em incrementos 100% funcionais.

**Entregue neste incremento (branch `claude/engine-foundation`):**
- Workspace Cargo (`Cargo.toml`) + crate **`wilson-dgds`** (zero dependências externas,
  `#![forbid(unsafe_code)]`).
- **Camada de dados (Fase 0):**
  - `reader.rs` — cursor little-endian com checagem de limites.
  - `decompress.rs` — **RLE** e **LZW** (porte fiel de `repos/jc_reborn/uncompress.c`),
    + método 0 (none). LZW: 9→12 bits, LSB-first, code 256 = clear.
  - `chunk.rs` — header de chunk DGDS (tag `XXX:`, bit de container `0x80000000`) +
    leitura de bloco "packed".
  - `resource.rs` — parser do índice `RESOURCE.MAP` (formato JC: length+offset) e do
    cabeçalho de entrada em `RESOURCE.001`.
  - `pal.rs` — parser de paleta (`PAL:`/`VGA:`, 6-bit→8-bit).
- **Testes** unitários com fixtures sintéticas (rodam sem dados originais): round-trip
  LZW (incl. cruzamento 9→10 bits), vetores RLE, índice de recursos, paleta, chunks.
- **CI** (`.github/workflows/ci.yml`): fmt + clippy `-D warnings` + build + test em
  Ubuntu, Windows e Fedora (container `fedora:latest` em host Ubuntu, toolchain via rustup).
- **Licença** GPL-3.0-or-later (`LICENSE`).
- **Memória/continuidade:** `CLAUDE.md`, este log, e
  `knowledge-base/08-decisoes-e-status.md`.

**Validação local:** `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test` — todos
verdes antes do push. (Ver knowledge-base/08 para o resultado registrado.)

**Próximo:** Fase 1 — parsers de `.BMP`/`.SCR`/`.TTM`/`.ADS` (container + tabelas RES/TAG)
e os interpretadores TTM/ADS.

---

## 2026-06-14 — Base de conhecimento (PR #1, merged)

Captura integral de https://johnny-castaway.com/ e leitura profunda dos 5 projetos em
`repos/`. Criada a `docs/knowledge-base/` (8 documentos + notas brutas em `raw/`).
Merged na `main` via squash.
