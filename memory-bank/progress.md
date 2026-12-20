# Progresso

## O que funciona (M0)

- App, janela Win32/AppKit, loop, shutdown
- Backends Metal e D3D11 completos atrás de `Rhi.h`
- Test pattern GPU (`pattern` 0–2, `speed`, `markers`)
- EffectChain ping-pong, registry, ShaderEffect
- Efeitos: passthrough, rgb_split, pixelate, fm_raster, subpixel, shutter,
  frame_delay, vhs, crt, mirror (HLSL+MSL) (`auto_frame` veio depois, na
  extensão de tracking)
- UI: Source, Presets, Overlays, Effects (add/remove/reorder), Preview, Stats, hot reload;
  seções SOURCE / OUTPUT / PRESETS / OVERLAYS / EFFECTS dobram ao clicar o título; a coluna
  esquerda recolhe a um rail de títulos (header chevron) para os monitores
  crescerem
- CLI headless / frames / dump PPM / enable / no-vsync
- Timing CPU (ring 240) e GPU (queries D3D / completion Metal)
- Resolução de shaders + cópia no build

Issues FX-001 … FX-006: done. Mirror saiu no M0 sem issue própria.
`subpixel` entrou depois, como efeito Distort no mesmo contrato do
ShaderEffect, sem issue de milestone. No M4, `--enable subpixel` mediu
~2,9 ms de GPU em 1920×1080, dentro do orçamento de 16,68 ms. Gather
3×3/9×9 ficou de fora: 16 ms e 82 ms respectivamente.
`fm_raster` e `crt` fecham a cadeia visual: um pass cada, CRT sem bloom.
No M4: FM ~1,1 ms, CRT ~1,9 ms, FM+Subpixel+CRT ~2,7 ms.
`shutter` usa history persistente + t1; sozinho ~0,5 ms. Não é FX-008.
`frame_delay` é o outro lado do par: `shutter` borra o movimento num rastro
só, este deixa a imagem de `spacing` quadros atrás parada atrás da imagem
viva, várias vezes. Dois alvos persistentes em ping-pong, dois passes por
quadro, ~0,3 ms de GPU sobre o passthrough no M4. Também não é FX-008.

## Extensão solicitada: loops por parâmetro

Implementação tecnicamente validada, sem abrir novo milestone:

- Cada parâmetro de cada nó tem loop independente: Sine, Triangle, Ramp Up,
  Ramp Down ou Square; limites, ciclo 0,05–600 s e offset de fase 0–1.
- Pause/Resume e Restart; configuração e curva na UI genérica dos efeitos.
- Valor manual preservado; valor efetivo limitado ao intervalo declarado,
  Int arredondado e Bool convertido por limiar 0,5.
- Avanço uma vez por processamento da chain usando `deltaTime`, mesmo em
  bypass. Selecionar/reordenar não muda os relógios. Sem timers extras.
- Desativar Loop retorna ao manual e suspende seu relógio; reativar retoma.
  Restart preserva offset; reset volta ao default e remove loop.
- Fonte continua com controles manuais; nada é salvo ao encerrar a sessão.
- CTest portátil em `tests/parameter_automation_test.cpp`, sem Catch2.

Não é editor de nós/DAG (M2), presets (M3) ou modulação MIDI/áudio (M5).
Build Release, CTest e gate headless passaram em 2026-09-09; a conferência
manual dos controles na UI ainda está pendente.

## Extensão solicitada: tracking e enquadramento automático

Implementação em validação, sem abrir novo milestone. FX-022.

- `src/tracking/`: `Tracker.h` (interface: lock/unlock/candidates),
  `mac/VisionTracker.mm` (Vision, corpo com fallback de rosto, object
  tracker após Pick, ~12 Hz, thread própria), `tracker_stub.cpp`
  (Windows: nullptr), `framing.h/.cpp` (controlador portátil),
  `source_mapping.h/.cpp` (canvas↔captura, hit-test, caixa padrão).
- Efeito `auto_frame` + `shaders/{hlsl,metal}/auto_frame` — um recorte só.
- `VideoSource` ganhou `setFrameObserver()` e `mapping()`, ambos opcionais e
  identidade por padrão. `CameraSource` implementa os dois; DeckLink usará o
  mesmo seam no M1, com mapeamento 1:1.
- `EffectContext::tracking` é o snapshot por frame; `App` faz o mapeamento de
  coordenadas da câmera para a canvas com o mesmo helper do clique.
- CTest `framing` em `tests/framing_test.cpp` (359 verificações): dead zone,
  acquire no assunto, sliders de Size/Headroom depois do lock, smoothing,
  headroom, limite de velocidade, clamp no quadro, hold/return, manual,
  entradas não finitas, recorte 9:16.
- CTest `source_mapping` em `tests/source_mapping_test.cpp`: round-trip,
  mirror, hit-test, clique vs drag, clamp da caixa padrão.
- Auto Frame entra **ligado** e primeiro na chain. Na primeira captura o
  recorte vai até o assunto (não espera a dead zone do quadro inteiro).
- Preview dividido SOURCE (câmera + caixa do assunto e do recorte) / PROGRAM
  (saída; em 9:16 a faixa central em aspecto retrato).
- Pick subject no painel SOURCE: lista de pessoas, clique/drag no monitor
  **sem auto-lock**. Até o operador escolher, PROGRAM fica no plano aberto.
  Depois do lock, `VNTrackObjectRequest`; lost-lock não troca de pessoa.
- `EffectContext::framing` / `framingActive` / `outputAspect` para o overlay.
  Canvas permanece 1920×1080.

Verificado: build limpo, `ctest` 3/3 (incluindo `source_mapping`), `--check-shaders` 11/11, gate headless
200 frames (Apple M4, 1,980 ms GPU). Test pattern continua `no frames from this input`.
**Não verificado:** Pick com câmera ao vivo (duas pessoas, drag, lock perdido)
e qualquer coisa no Windows.

## Extensão solicitada: Face Mosaic (fase 1)

Pedido 2026-09-19. Rostos do público viram tiles independentes espalhados
pelo quadro. Sem abrir milestone: feedback é FX-008 (M2), presets são M3.

- `SpritePass` em `src/gpu/Rhi.h` + Metal + D3D11: até 64 quads num draw,
  instâncias inline (sem buffer que o próximo frame sobrescreva).
- `FaceSensor` (Vision, 15 Hz, thread própria, ocioso sem efeito pedindo) e
  `FaceTrackManager` (IoU + distância, 2 hits para publicar, expira em 0,5 s).
- `face_mosaic`: fundo (nível ajustável) + tiles com borda suave e cantos
  arredondados; posição aleatória estável por seed; sliders retargetam tiles
  já no ar; 9:16 posiciona só dentro da janela retrato.
- CTest `face_tracks` e `face_tiles`.

Verificado headless no M4. **Pendente:** câmera ao vivo com público e
qualquer coisa no Windows.

## Extensão solicitada: segurança da imagem

Implementação em validação, sem abrir novo milestone.

- `src/video/program_output.h/.cpp`: `ProgramMode` (FX / Clean / Freeze /
  Black) e `ProgramOutput`, com alvos persistentes próprios
  (`program.live.a/.b`, `program.black`, `program.mix`, `program.composite`,
  `program.pixel` 1×1). É política de saída, não efeito — preto e hold têm de
  funcionar sem entrada nenhuma.
- `src/video/source_health.h/.cpp`: `SourceCaptureMonitor` (thread de
  captura) e `SourceHealthMonitor` (thread de render). `Stale` = 0,5 s sem
  quadro novo. Repeats contam ticks de render que reusaram o mesmo quadro —
  não são capturas falhas nem prova de apresentação.
- `EffectChain::process(ctx, in, mix)` com `mix == 0` pula `EffectRole::Visual`
  e mantém `EffectRole::Framing`: Clean tira o look e preserva enquadramento
  e 9:16.
- **Nenhum dos quatro botões corta.** Rampa compartilhada `Dissolve` (0,35 s,
  suavizada nas duas pontas, sem overshoot em quadro atrasado, reversível sem
  mexer na imagem no ar). São dois níveis porque são dois tipos de mudança:
  - FX↔Clean *mudam* a imagem → `ProgramTransition` dá o `effectMix` e cada nó
    visual renderiza em `chain.wet` para o `crossfade` devolver por cima da
    imagem que aquele nó recebeu. Framing nunca entra na mistura.
  - Freeze/Black *substituem* a imagem → `ProgramOutput` dissolve entre quadros
    inteiros, com fontes **vivas**, não snapshots: sair de FX para Freeze
    dissolve a imagem em movimento dentro do congelado do instante do aperto.
    Effects e Clean são um só `ProgramSource`, então nada dissolve duas vezes.
  O still fica preso só enquanto um dissolve o lê (mesma invariante de sempre:
  não escrever a textura que o passe está lendo); fora disso acompanha a
  cadeia. Reaimar no meio inverte a rampa, ou dissolve a partir de
  `program.composite`. Modos assentados não pagam passe nenhum. Queda de
  entrada **corta** (segurança não é gesto). Start-up dá `snapTo`. Sem o
  shader `crossfade` tudo cai para corte: perde-se a transição, nunca o
  quadro.
- Painel OUTPUT: quatro botões, desenhados **antes** do `if (!expanded)` —
  recuperação não pode depender de painel aberto. Continuam disponíveis com
  Operation lock ligado.
- Queda de entrada trava Freeze; câmera que volta exige seleção + FX/Clean;
  Black do operador não é sobreposto. Sem entrada rodando, o rescan mantém
  "nada selecionado" em vez de reapontar para o Test Pattern.
- CLI `--program fx|clean|freeze|black`; modo inválido é erro de uso (exit 2).
- CTests novos: `source_health` e `program_output` (latch dos dois modos ao
  vivo, Black não sobreposto, framing do quadro segurado, Clean com
  automações andando, rampa da dissolução, mistura por nó visual, e o
  dissolve de saída: os quatro botões, FX↔Clean *não* dissolvendo no nível da
  saída, reversão e reaimar no meio, corte na queda, corte sem shader).

Verificado: build limpo, `ctest` 6/6, gate headless 200 frames (Apple M4,
0,761 ms GPU). Dumps PPM por modo com `rgb_split` ligado: FX traz a franja
de cor, Clean sai igual a rodar só `auto_frame` (look fora, recorte de pé),
Black é zero em todo o quadro e Freeze sem quadro anterior também é preto.
Dissolução verificada no Metal de verdade (não só no RHI falso do teste):
dumps com `mirror` em mix 0 / 0,5 / 1, mascarando o marcador em movimento por
duas rodadas de cada ponta — 2,06 M pixels estáveis, metade deles alterada
pelo efeito, e o mix 0,5 bate o ponto médio com erro máximo de 0,5 (só
arredondamento de 8 bits). O dissolve de **saída** também: `deltaTime` fixo em
1/4 da rampa por sonda temporária e a troca para Black disparada em quadros
diferentes, medindo os quatro pontos da curva — 0,15625 / 0,5 / 0,84375 / 1,0
(`smoothstep`), todos os 2,07 M pixels estáveis dentro de 1/255 em cada ponto,
e o último chega em preto exato. `--check-shaders`: 14 shaders, 0 falhas.
**Não verificado:** a mistura *específica* do Freeze no Metal — os dois lados
só diferem no marcador em movimento, que é justamente o que a máscara de duas
rodadas descarta; o que a GPU precisava provar (as duas texturas certas
ligadas e a mistura linear) está provado pelo caminho do Black, e o resto está
no teste com RHI falso, onde dá para controlar cada pixel. Também não
verificado: derrubar a câmera de verdade (FX30 no USB) — este binário não tem
permissão de câmera aqui; e qualquer coisa no Windows.

## Extensão solicitada: PROGRAM como webcam

Implementado no macOS 13+, ponta a ponta ainda por validar:

- Não instala nada. Conecta como cliente comum ao **stream sink** da extensão
  de câmera já instalada (a do OBS), que autoriza qualquer cliente. Publicar
  extensão própria exige conta paga Apple, Developer ID e notarização.
- O dispositivo nos apps de chamada chama-se **OBS Virtual Camera**: a imagem
  é do CamVJ, o nome é de quem publica a extensão.
- Preparação de máquina, uma vez: instalar o OBS, abrir uma vez e habilitar em
  Ajustes do Sistema > Geral > Itens de Início e Extensões > Extensões de
  Câmera. O OBS não precisa ficar aberto depois disso.
- `submit` acontece depois do `ProgramOutput` e antes de `endProcessing`, no
  command buffer do processamento: um pass RGBA16F→BGRA8 num CVPixelBuffer com
  IOSurface. O quadro só vai para o CoreMediaIO no completion handler, fora do
  frame loop.
- Limites: pool com `AllocationThreshold` e fila do sink cheia viram *dropped*
  no painel. Consumidor lento custa quadro perdido, nunca travamento da chain
  nem atraso no telão.
- 1920×1080, um remetente por vez, macOS 13+. Windows é stub.
- Botão no painel OUTPUT, flag `--webcam`, saída 1 quando pedida e não subiu.
- Verificado aqui: build limpo, gate headless 200 frames, caminho de erro com
  mensagem acionável e exit 1. **Falta** confirmar quadros chegando num app de
  chamada — depende de habilitar a extensão nos Ajustes do Sistema.

## Extensão solicitada: presets de cena (FX-009 mínimo)

Aberta cedo para o caminho de evento macOS (M3 parcial):

- `src/presets/scene_preset.*` — captura/aplica cadeia + FX/Clean; JSON próprio.
- `src/presets/preset_store.*` — factory looks + presets do operador em
  Application Support.
- `src/presets/boot_state.*` + `src/core/Paths.*` — venue boot (source,
  display, portrait).
- Painel **PRESETS** na sidebar; Operation lock protege recall/save.
- CTest `scene_preset`. Looks de fábrica: Clean Frame, RGB Pulse, Pixel Stage,
  Shutter Trail, Echo Delay, VHS/CRT.

## Extensão solicitada: overlays próprios (FX-026)

M6 aberto cedo só para gráficos RGBA limitados:

- `src/overlays/`: modelo, playback, biblioteca gerenciada, decoder de PNG por
  plataforma, worker assíncrono, compositor e runtime.
- PNG estático ou sequência de 2–300 frames; raster exato 1920×1080 (16:9) ou
  1080×1920 (9:16), até quatro layers, ordem back-to-front internamente.
- Várias sequências podem ficar configuradas desligadas; apenas uma fica
  ativa/saindo em fade. Loop/one-shot, 1–30 fps, pause/restart e opacidade.
- Import/replace validam a cópia em staging e publicam por rename/manifest
  atômico; cancelamento não publica parcial. Remoção autorizada vai para
  `.trash`. Arquivo original não é dependência depois do import.
- Decoder roda fora do frame; `service()` só drena fila SPSC e usa rings de
  upload fixos. Se a GPU ainda lê todos os slots, segura o último quadro e
  conta underflow — nunca espera.
- Metal rastreia serial de leitura/conclusão apenas para texturas `overlay.*`,
  sem ampliar `Rhi.h` nem mudar upload de câmera.
- D3D11 usa staging CPU-write e map não bloqueante para uploads de overlay;
  ocupação conserva o último quadro. Validação nativa Windows ainda pendente.
- Compositor GPU depois da chain e antes de PROGRAM, alpha premultiplicado.
  Clean usa o mesmo `effectMix`; Freeze/Black mantêm a pilha rodando; padrão
  LED Mapping faz bypass. `chainPreview` inclui overlays. Uma troca ao vivo
  mistura as duas artes em `overlay_mix` antes de aplicar a opacidade da layer
  uma única vez em `overlay_composite`.
- Sidebar OVERLAYS entre PRESETS e EFFECTS; library e layer usam o inspector
  largo. Import não leva ao ar. Operation lock protege biblioteca/estrutura.
- Scene preset schema v2 guarda a pilha; v1 carrega pilha vazia. Factory looks
  limpam overlays por terem stack vazio.
- CTests: `overlay_playback`, `overlay_compositor`, `overlay_library`; shaders
  `overlay_composite` e `overlay_mix` em HLSL/MSL. macOS verificado; Windows
  escrito, não validado.

## Prioridade ativa: macOS primeiro

Decisão de 2026-09-09: priorizar o desenvolvimento/validação macOS antes de
retomar Windows/DeckLink. Plano ativo:
`docs/plans/2026-09-09-macos-first-development.md`.

Próximos gates macOS, em ordem:

1. inspeção manual da UI CamVJ e controles de loop;
2. câmera ao vivo/FX30 via AVFoundation;
3. Vision tracking + Auto Frame com apresentador em movimento;
4. saída para display externo/LED processor;
5. pacote unsigned verificado.

## M1 preservado, mas pausado

- FX-010 implementado: `--list-decklink` enumera e loga nomes de modelo e
  display, capacidades de capture/playback e conexões de vídeo suportadas.
- Comando exclusivo; encerra antes de `App`, GPU ou UI. Flags de render
  combinadas são erro de uso (exit 2).
- SDK externo opcional no Windows; stub no macOS/build sem SDK (exit 1).
- Enumeração sem placas retorna 0; erros COM/driver/enumeração retornam 1.
  Falhas de metadados opcionais geram avisos e preservam os dados restantes.
- Não inicia capture/playback nem hotplug. Capacidade não significa sinal.

**FX-010 ainda não está done:** build com SDK e validação com driver/placa
Windows pendentes.

- FX-011 começou pelo seam seguro: `decklink_capture.h` declara enumeração e
  callback de captura, `decklink_capture_stub.cpp` retorna nenhuma fonte em
  builds sem SDK, e `DeckLinkSource` já adapta frames BGRA ao `VideoSource` sem
  playback, filas ou clock. A implementação Windows (`decklink_capture_win.cpp`)
  ainda não existe; sem ela, `--list-sources` segue sem SDI.

## O que não existe

| Item | Milestone |
| --- | --- |
| Captura DeckLink real/saída DeckLink, filas, clock de vídeo, split de thread | M1 |
| Grafo DAG, efeito de feedback | M2 |
| Presets além do corte FX-009 (slots numerados de mixer, etc.) | M3 |
| `src/atem/`, FX Bus, FX TAKE | M4 |
| MIDI, áudio | M5 |
| Fill/Key, blend modes, layer graph/transformações gerais | M6 (FX-026 cobre só overlays PNG limitados) |
| Catch2, spdlog, JSON library de terceiros | não issueados |
| CI Windows / CD de pacotes | CI macOS self-hosted já existe |
| Detector de pessoa no Windows | FX-022, decisão pendente |
| Linux / terceiro backend | fora |

## Infra que parece M2/M3 e não é

- `TargetPool::persistent()`
- `EffectRegistry` + UI genérica
- `ParameterSet`
- Loops escalares por parâmetro dos nós da chain linear; persistem só em scene preset

Usar isso. Não marcar FX-007/008/009 como feitos.

## Problemas conhecidos / ruído

- 59,94 vs “60 fps” em textos velhos: orçamento é 16,68 ms. Engine não trava taxa.
- `FrameTiming.h` ainda comenta “4 seconds at 60 fps” no tamanho do ring
  (240 amostras) — comentário, não lock.
- Sem GPU no sandbox → headless falha com “No Metal device”. Não é regressão
  do engine. Cloud agent Linux não configura o projeto (só Win/macOS).
- CI macOS: `.github/workflows/ci.yml` (self-hosted ARM64 + GPU). Sem
  runner registrado o job fica em fila. Windows: `.github/workflows/windows.yml`
  (runner hospedado `windows-2022`) compila, roda CTest, `--check-shaders` e
  headless 200 e publica o ZIP como artefato; tag `vX.Y.Z` (igual ao
  CMakeLists) anexa o ZIP no release + `CamVJ-windows-x64.zip` de nome fixo.
  Primeira compilação Windows em 2026-12-19 (PR #8): 3 erros D3D11/MF/ImGui e
  `line` reservado no HLSL do `fm_raster`. Nunca rodou em PC Windows real.
- Identidade CamVJ aplicada na UI ImGui (`src/ui/Theme.*`); SVGs em `assets/files/`.
- Câmera USB (FX30 UVC) plugada com o app aberto não aparecia até o restart;
  hotplug AVFoundation + formato 1080p explícito (2026-09-08).
- **Aceitação de evento macOS ainda aberta:** UI ao vivo, FX30 + Auto Frame,
  display → processador LED, DMG unsigned em Mac limpo, webcam em app de
  chamada. Análise: store `internal/macos-event-readiness.md`.

## Gate

```bash
./build/bin/atem_fx --headless --frames 200
```

Obrigatório em macOS com GPU antes de chamar qualquer mudança de código de
feita. O gate final de FX-026 passou em 2026-09-18 no Apple M4: CTest 10/10,
`--check-shaders` 15/15 e 200 frames com `auto_frame` default ligado e stack
de overlays vazio (0,447 ms de processamento GPU). A janela do build Release
também foi inspecionada com OVERLAYS entre PRESETS e EFFECTS. A etapa FX-010
também tinha passado em 2026-09-08 fora
do sandbox: Apple M4, 200 frames, 1,131 ms de processamento GPU, build Release
e 20 verificações de CLI; CMake rejeitou DeckLink habilitado em plataforma não
suportada. A validação de DeckLink e dos diagnósticos Unicode no Windows
continua pendente.

O gate de regressão de 2026-09-19 no Apple M4 passou: CTest 11/11,
`--check-shaders` 16/16 e `--headless --frames 200` (1,045 ms de processamento
GPU com a pilha vazia). O teste da biblioteca agora cobre nomes Unicode.
A validação nativa do picker e do upload D3D11 no Windows segue pendente.

## 2026-09-15 — polish de operador (macOS event readiness)

Sem Metal neste ambiente: mudanças só de UX/docs/pacote + status de segurança,
com CTest `program_output` compilado/rodado à mão no Linux (378 checks).

- `Parameter::makeChoice` em Fit da câmera, Mirror `mode` e Frame Delay
  `blend` (combos nomeados; packing Int inalterado).
- Painel OUTPUT: tooltip/status da webcam citam **OBS Virtual Camera**.
- `scripts/package_macos.sh` inclui `READ_ME_FIRST.txt` no DMG.
- **Input health visível no SOURCE** (banner NO SIGNAL / DISCONNECTED) e
  `CameraSource::status()` fala Stale em vez de `WxH · frames`.
- **`ProgramOutput::safetyHold()`**: Freeze de perda ≠ Freeze do operador;
  caption `HOLD · INPUT`, header, tooltip, tag HOLD no preview.
- Stats: `CAMERA HOLDING` (EN), sem jargão Stale na faixa.
- **Webcam OUTPUT:** tallies `START`/`LIVE`/`STOP`/`FAIL`/`OFF`; fault sticky
  após Failed→Stopped; sem `"Working"`; CTest `virtual_camera_status`.
- Docs: `EFFECT_SYSTEM.md`, `BUILD.md`, `RUNTIME.md` § Input loss,
  `VIRTUAL_CAMERA.md`. Memory-bank atualizado.
