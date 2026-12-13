# Rotary's TrueForce Mixer
### Rotary Haptic Studio — Linux sim-racing haptics

![Platform](https://img.shields.io/badge/Linux-Bazzite%20KDE-5369bd)
![Backend](https://img.shields.io/badge/backend-Rust-orange)
![Status](https://img.shields.io/badge/status-experimental-yellow)

> Projeto independente de pesquisa e desenvolvimento para gerenciamento de Force Feedback, TrueForce sintetizado por telemetria e efeitos táteis em simuladores. O foco atual é o Logitech G923 PlayStation/PC no Linux, inicialmente com Assetto Corsa.

**Atualização documental:** 13 de dezembro de 2026. Histórico original de 6/12 preservado abaixo.  
**Historical English summary (06 Dec):** A native Linux haptics project building on the LogiWheel ecosystem, with per-effect gain and FFB linkage, safe output coordination, automatic car profiles, future KDE and in-game interfaces, and optional cockpit haptics expansion. The existing experimental in-game master intensity control was tested; RH01 passed 200 local Rust tests and the release build; it has not been installed or physically validated.

> [!IMPORTANT]
> Este repositório ainda não contém uma distribuição instalável do mixer. Não é um driver oficial Logitech. Não substitua seu driver funcional nem teste amplitudes elevadas com base apenas nesta documentação.

## Estado atual e roadmap prioritário — 13/12/2026

> Este registro atual substitui as avaliações de progresso do snapshot histórico de 06/12 abaixo. Não constitui release instalável. Os experimentos locais ainda precisam ser consolidados e publicados com licenciamento compatível.

**Baseline:** Bazzite KDE, GE-Proton11-16, CSP 0.3.2-preview2 build 4305, Pure 3.59 LCS, Logitech G923 PS/PC (046d:c266, 900°), FreeJoy JACK-SQ. Carro de referência: Alfa Romeo Giulia QV manual (`ks_alfa_giulia_qv`).

| Prioridade | Trabalho | Estado e critério |
|---|---|---|
| P0 | LEDs físicos G923 PS/PC | P0 aberto. RH04LED02/03.1: HID++ 0x807A detectado no c266 (índice 0x11, interface 01, cinco indicadores lógicos); modo 2 confirmado, retorno RPM zerado, máscara direta 0x1F confirmada por leitura de retorno, mas acendimento normal não validado. Usuário relata LEDs acendendo em giros bruscos e, no Dual Clutch nativo, iluminação instável de várias cores que estabiliza ao pressionar X. Investigar estado do firmware e possível intermitência elétrica/mecânica sem desmontagem; não repetir comandos às cegas. Validar iluminação física e coexistência com TrueForce antes de integrar RPM. Windows não é pré-requisito. |
| P0 | Base reproduzível e GitHub | Consolidar RH04D6b + mudanças LAB efetivamente instaladas, registrar hashes e versões, manter backup e rollback. Código derivado ainda não publicado. |
| P1 | Curvas rápidas | Usuário relata perda tátil a partir de ~19° sob aceleração. LAB04: RMS motor 4,430% (0–10°) vs 4,431% (19–25°); pico FFB mediano 8,487% vs 49,226%. Não comprova perda digital antes do hardware. Investigar carga/saída e validar compensação seletiva LAB05 (não testada). Preservar chicanes, desaceleração e torque direcional. |
| P1 | Marchas | Suavização e separação experimental confirmadas pelo usuário. Reforço opcional LAB05 não testado. |
| P1 | Corte e demais efeitos | Limitador em neutro/primeira insatisfatório; flag de corte AC disponível. LAB05 não testado. ABS, tração, textura e outros canais sem sinal na captura; auditar relay antes de ajustar ganhos. |
| P1 | Captura e UI | LAB04 registrou 9.723 linhas e 7.532 janelas únicas; monitor de camadas funcional. Interface Python insatisfatória; CSP Lua piloto, manifesto corrigido, renderização final não validada. Figma: [design editável](https://www.figma.com/design/yb70LvL7PxdvAAU8rjRzxx). Ângulo físico persistente, explicações e captura independente obrigatórios. |
| P2 | Embreagem e ignição | CL02 ativou STALLING no INI do usuário; controle de marcha lenta/acoplamento insatisfatório. Comparar nativo OFF/ON; avaliar APIs do CSP instalado e física avançada em modo offline. Separar atrito, acoplamento, arrancada, partida, ignição, stall e desligamento. Não misturar correções de física e haptics. |
| P2 | Dual Clutch / Launch Assist | Função específica do G923; validar suporte PS/PC e protocolo, separado da arrancada simulada. |
| P2 | Mixer por fonte | Nativo / TrueForce / ambos / OFF por efeito quando fontes isoláveis; FFB fundamental sempre preservado. |
| P3 | Desktop Linux/Windows | Backend único por sistema; perfis completos por jogo/carro/dispositivo, sincronização bidirecional com in-game, salvamento em tempo real, remapeamento posterior, sem escritores HID concorrentes. |
| P4 | Expansões | EQ, VR, RS50, SimJack, gamepads e transdutores auxiliares; manter fora do caminho crítico. |

### Regras de validação

- Congelar o comportamento já aprovado antes de testar outra hipótese; um experimento por vez, desligado por padrão, rollback.
- Não declarar LED funcional sem confirmação física, nem intensidade digital como vibração mecânica medida.
- Capturas de diagnóstico em memória/armazenamento temporário, exportação explícita, relatórios com cópia automática para clipboard KDE; evitar gravações desnecessárias.
- Não modificar a instalação Windows nem a base imutável do Bazzite. Preservar os limites de saída e o FFB fundamental.
- Sincronizar o registro documental ao concluir cada etapa. Publicar código somente após conferir origem e licenciamento; não relicenciar GPL-2.0-only como Apache-2.0.

### Referências para LEDs

- [Driver Linux e histórico de G923](https://github.com/mescon/logitech-trueforce-linux-driver/blob/master/CHANGELOG.md): suporte clássico, confirmação anterior do par interno em c266, não equivale a validação no equipamento atual.
- [ForzaG29Leds](https://github.com/mathewpalmer17/ForzaG29Leds): alternativa Windows via HID direto; documenta framing e limitações do SDK. Modelo PS listado como c267, portanto não prova funcionamento em c266.
- [Logitech Developer Alliance](https://www.logitechg.com/en-us/programs/developer-alliance.html): SDK de volante, interface pública, não especificação completa de transporte.

---

## Sumário

- [Objetivos](#objetivos)
- [Estado de desenvolvimento](#estado-de-desenvolvimento)
- [Ambiente e baseline](#ambiente-e-baseline)
- [Arquitetura](#arquitetura)
- [Mixer e vinculação por efeito](#mixer-e-vinculação-por-efeito)
- [Pesquisa TF4ALL](#pesquisa-tf4all)
- [Diagnóstico e resultados](#diagnóstico-e-resultados)
- [Interfaces e perfis](#interfaces-e-perfis)
- [Segurança e desempenho](#segurança-e-desempenho)
- [Expansão futura](#expansão-futura)
- [Histórico e roadmap](#histórico-e-roadmap)
- [Licenças e créditos](#licenças-e-créditos)

## Objetivos

- Preservar a força de alinhamento original do jogo e a precisão da direção.
- Distinguir FFB convencional, vibrações adicionais do simulador, síntese TrueForce e LEDs.
- Permitir ganhos, ativação, vinculação FFB e presets individuais por efeito.
- Aprimorar motor, desaceleração, rev limiter, marchas e feedback de superfície.
- Manter um único backend com interface externa KDE e app dentro do Assetto Corsa.
- Aproveitar as melhores ideias de LogiWheel e TF4ALL sem executar dois escritores concorrentes no hardware.
- Maximizar a informação tátil útil, não simplesmente a potência ou o ruído.
- Evitar alterações desnecessárias na base imutável, processos residentes e overhead em VR.

## Estado de desenvolvimento

| Componente | Estado |
|---|---|
| Driver Linux hid-logitech-dd v0.43.1, G923 PS | ✅ Presente no ambiente testado |
| FFB convencional no Assetto Corsa | ✅ Funcional |
| LogiWheel com relay de telemetria | ✅ Integrado ao launcher Steam |
| TrueForce In-Game ON/OFF e intensidade | ✅ Testado em corrida |
| Presets global e por carro (AC11M) | ✅ Salvamento e restauração observados |
| Ganhos individuais no upstream | ✅ Configuração existente no código; aplicação dinâmica pendente |
| RH01: ganho/vínculo individual e recarga dinâmica | ✅ 200 testes Rust e build release aprovados; instalação e validação física pendentes |
| LEDs de RPM | ⚠️ Não acompanham corretamente RPM |
| Fidelidade de centralização com stream ativo | ⚠️ Investigação aberta |
| Motor, rev limiter, desaceleração e marchas | ⚠️ Efeitos existentes, distinção/intensidade insatisfatórias |
| Mixer convencional/TrueForce completo | ⏳ Planejado; depende de isolamento real das fontes |
| CSP Bridge inspirado em TF4ALL | ⏳ Pesquisa; não integrado |
| Interfaces KDE e Lua/ImGui | ⏳ Planejadas |
| EQ e calibração tátil do cockpit | ⏳ Adiado |
| Gamepads como atuadores | 🧪 Vibração física validada; integração adiada |
| VR / RS50 / SimJack | ⏳ Não validados |

## Ambiente e baseline

| Item | Referência |
|---|---|
| OS | Bazzite KDE, Fedora 45, Wayland |
| Kernel | 7.3.4-ogc8.1.fc45.x86_64 |
| Volante | Logitech G923 PS/PC, USB 046d:c266 |
| Câmbio | FreeJoy JACK-SQ, USB 8587:5757 |
| Cockpit | Extreme SimRacing SXT V2 modular |
| Simulador | Assetto Corsa original, Steam 244210 |
| Runtime | GE-Proton11-16-x86_64 |
| CSP / Pure | 0.3.2-preview2 build 4305 / Pure 3.59 |
| Driver | hid-logitech-dd v0.43.1 |
| Revisão userspace upstream | `972274bdce293419c058eb10b796feb232bfd9ef` |
| Daemon experimental AC11L | logi-tf-sim 0.42.5 (v0.42.5-2-g972274b-dirty) |

O jogo base, launcher original, CSP e Pure estão documentados separadamente em [Assetto Corsa Installation Linux Bazzite KDE](https://github.com/RotaryMaster/Assetto-Corsa-Installation-Linux-Bazzite-KDE).

## Arquitetura

### Caminho existente

```mermaid
flowchart LR
    AC[Assetto Corsa / Proton] --> R[Relay de telemetria]
    AC --> F[FFB convencional / driver]
    R --> D[logi-tf-sim]
    F --> M[Espelhamento FFB]
    D --> H[Síntese háptica]
    H --> S[Saída coordenada TrueForce]
    M --> S
    S --> W[G923]
    D --> L[LEDs RPM]
    L --> W
```

Durante o stream TrueForce, o G923 necessita de coordenação entre a saída háptica e as forças convencionais. Separação lógica não significa dois motores ou dois caminhos físicos independentes. O espelhamento necessário para manter FFB deve ser preservado até que um método alternativo seja validado.

O projeto não pretende confundir LEDs com TrueForce. A iluminação utiliza telemetria compartilhada, mas é uma função independente da síntese de vibração.

### Arquitetura pretendida (não implementada por completo)

```mermaid
flowchart TD
    A[Telemetria do simulador] --> B[Backend Rust único]
    F[FFB original e fontes convencionais disponíveis] --> B
    K[GUI KDE / Qt-QML] <--> C[Estado e perfis compartilhados]
    I[App In-Game / Lua-ImGui] <--> C
    C <--> B
    B --> M[Mixer: ganhos, roteamento, proteção]
    M --> W[Saída G923]
    B --> L[LEDs independentes]
    M -. expansão futura .-> H[Rumble / transdutores externos]
```

O backend é responsável pelo estado aplicado, identificação de sessão, validação, transições e proteção da saída. Interfaces não devem sintetizar sinais nem competir pelo dispositivo.

## Mixer e vinculação por efeito

| Família | Exemplos | Tratamento |
|---|---|---|
| FFB fundamental | Alinhamento, direção, amortecimento | Prioridade; preservar força original |
| Vibração convencional do jogo | Zebras, estrada, deslizamento, ABS | Expor somente fontes realmente controláveis |
| TrueForce sintetizado | Motor, limitador, marchas e camadas de telemetria | Ganhos e ativação por efeito |
| LEDs | RPM, limiar e modo | Independente da vibração |
| Rumble externo (futuro) | Gamepads e transdutores | Saída distinta, não FFB de direção |

Um evento pode existir em mais de uma fonte. O mixer não deve duplicar automaticamente zebras, ABS ou perdas de aderência. Roteamento pretendido: convencional, TrueForce, combinado ou desativado, somente quando os canais correspondentes puderem ser isolados. FFB fundamental não deve ser silenciado ao desligar uma camada háptica.

### Vinculação individual

Cada camada deverá oferecer três modos: **independente**, **vinculado ao ganho FFB** ou **herdar configuração global**. O upstream utiliza `follow_game_gain`; no baseline o multiplicador atua no mixer inteiro. RH01 pretende aplicar essa política por efeito antes da mistura final, com suavização de mudanças e recarga dinâmica.

A configuração upstream possui ganho principal, intensidade por jogo, `pitch`, `cylinders`, `effects` e chaves `effect_<name>`. A camada airborne é uma atenuação, não um atuador separado. Não criar controles para efeitos indisponíveis nem prometer independência quando o jogo já entrega forças agregadas.

No protótipo AC11M, o limite da intensidade do jogo era 10%. Com ganho global de 70%, isso corresponde a 7% nominal combinado antes de outros multiplicadores. Trata-se de limite experimental, não limitação do G923. Uma escala mais ampla só deve ser liberada com proteção e validação física.

## Pesquisa TF4ALL

Referências principais:

- [mescon/logitech-trueforce-linux-driver](https://github.com/mescon/logitech-trueforce-linux-driver) — fundação Linux, driver e userspace LogiWheel.
- [Mhytee/Trueforce-For-All](https://github.com/Mhytee/Trueforce-For-All) — referência de síntese por telemetria, EQ, presets, LEDs e integração CSP.
- [CSP Lua SDK](https://github.com/ac-custom-shaders-patch/acc-lua-sdk) — interfaces nativas do simulador.

A estratégia é conservar o backend Rust e driver Linux, avaliar as funcionalidades do TF4ALL e implementar ou adaptar apenas componentes comprovadamente compatíveis, sem depender de SimHub/Wine para o processamento principal. A ponte de pós-processamento FFB do CSP é uma hipótese para obter a força original e melhorar coordenação da saída. Os resultados descritos pelo TF4ALL não comprovam a mesma causa no G923 Linux.

| Recurso avaliado | Direção do projeto |
|---|---|
| EQ paramétrico e ajuste de frequência | Planejar calibração e limites por dispositivo |
| Perfil por carro e motor | Unificar seleção e parâmetros |
| FFB via CSP Bridge | Comparar com espelhamento atual; fallback obrigatório |
| LED RPM | Investigar telemetria, driver e conflito de comandos |
| Detalhes de pneus e suspensão por eixo | Depende de disponibilidade de dados |
| Áudio como fonte de vibração | Opcional e posterior, com custo medido |

Nenhuma fusão integral nem importação de código TF4ALL foi confirmada até este snapshot. A análise de licenças é pré-requisito da publicação de código derivado.

## Diagnóstico e resultados

### RH01 — compilação isolada (06/12/2026)

- Revisão base: `972274bdce293419c058eb10b796feb232bfd9ef`.
- 200 testes Rust aprovados, zero falhas (incluindo `rh01_parse`, `rh01_independent` e `rh01_render_isolated`). Build release: 6,18 s.
- SHA-256 do candidato: `9cc57b30d197906e82a64f9e564046800b427240ce80e34a0ec6490daf3b90a7`.
- SHA-256 do daemon AC11L instalado e preservado: `3e5a7fc58ea96639d64500e3d8824e146303457b7974af277de56f981f6813b7`.
- `wheel_ffb_game_gain` ausente nas três interfaces do G923 PS. A [documentação upstream](https://github.com/mescon/logitech-trueforce-linux-driver/blob/master/docs/SYSFS_API.md) confirma que o modelo utiliza atributos clássicos; `gain` é o ganho master do volante, não o ganho por aplicação. `ffb_output` é força instantânea, não percentual.
- A vinculação por efeito foi validada matematicamente nos testes, mas a fonte do ganho real do jogo ainda não foi validada. Investigar `ac.getCarFFB()` e a API CSP; não interpretar o fallback em 100% como leitura real.
- Resultado: `RH01_CANDIDATO_COMPILADO_NAO_INSTALADO`. Kernel, daemon instalado, configuração e GUI permaneceram inalterados.


### AC11L — controle em tempo real

O daemon experimental adicionou leitura periódica do ganho individual do jogo (intervalo de 500 ms), transições positivas suavizadas, desligamento imediato e retorno do modo somente RPM para stream ativo. Dois testes específicos de parsing e rampa passaram; não houve confirmação de execução da suíte completa nessa etapa.

O aplicativo Python `LogiWheelInGame` foi exibido no jogo, com aumento/redução de intensidade e OFF funcionando sem reiniciar. O FFB permaneceu funcional. AC11M adicionou presets globais e por carro; o usuário confirmou salvamento e restauração da intensidade.

### Efeitos existentes no código auditado

| Efeito | Implementação registrada |
|---|---|
| Rev limiter | 98% da rotação máxima, dwell 150 ms, pulso 25 Hz |
| GearShift | Detecta alteração de marcha; burst de 55 Hz; entrada/saída de neutro mais leve |
| ABS | Camada pulsada a 15 Hz |
| Motor | Síntese de frequência relacionada a RPM, cilindros e pitch |
| Deceleração | Sensação insuficiente nos testes; precisa melhorar sua distinção |

A telemetria AC inclui RPM, marcha, acelerador, freio e velocidade. A confirmação de máxima rotação correta e da ativação real de cada camada precisa preceder ajustes de intensidade. A auditoria não confirmou que os efeitos de textura de superfície possuam dados reais suficientes no baseline.

### Problemas abertos

- LEDs não acompanham RPM e parecem piscar em mudanças bruscas de direção.
- Usuário percebe maior força de centralização com TrueForce ativo, mesmo reduzindo ganho.
- Rev limiter e desaceleração são pouco distintos; trocas de marcha não foram percebidas.
- Bipes/ruídos audíveis podem ser inerentes à atuação háptica, mas ruído anormal, movimentos bruscos e saturação exigem diagnóstico.
- O app atual não expõe as camadas individuais; os controles propostos ainda não são uma interface funcional.
- O encerramento de corrida deve parar o relay sem fechar indevidamente o launcher original; supervisor de sessão já teve encerramento limpo confirmado.

Não confundir sensação subjetiva com medida de torque. Comparar OFF/ON mantendo carro, pista, ganho, modo e cenário constantes. Registrar RPM, maxRPM, marcha, estado de efeito, contribuição de cada camada e dados de saída disponíveis. Não criar outro coletor pesado durante a corrida.

## Interfaces e perfis

A interface KDE será dedicada a configuração detalhada, perfis, calibração e diagnóstico. O app In-Game será compacto, sem interromper a corrida para alterações suportadas. Ambos terão o mesmo backend.

| Aba prevista | Função |
|---|---|
| TrueForce | Motor e camadas sintetizadas; ganho e ativação reais |
| FFB | Forças convencionais e ajustes suportados pelo jogo/driver |
| Mixer | Roteamento, composição e vinculação individual |
| Presets | Global, jogo e carro; fallback e seleção automática |
| LEDs | Diagnóstico e ajustes independentes |
| Diagnóstico | Dados indisponíveis versus valores reais; estado salvo versus aplicado |
| Calibração | EQ e zonas de cockpit, fase posterior |

A evolução deve preservar os presets AC11M, validar chaves antes de gravar e não marcar uma alteração como aplicada sem confirmação do backend. Configuração em disco e estado efetivo são conceitos diferentes.

Estrutura de desenvolvimento local de referência (não representa arquivos publicados neste repositório):

```text
~/Projetos/TrueForce/
├── src/             # upstream preservado
├── Experimentos/    # worktrees candidatas
└── Backups/         # versões recuperáveis

~/.config/logi-wheel/tf-sim.conf
~/.local/bin/logi-tf-sim
~/.local/bin/logi-launch
~/.local/share/Steam/steamapps/common/assettocorsa/apps/python/LogiWheelInGame/
```

## Segurança e desempenho

> [!WARNING]
> Force Feedback controla atuadores físicos. Vibrações de baixa frequência podem produzir movimentos amplos do aro. O código upstream alerta especificamente sobre o pulso de 25 Hz do limitador e relata comportamento severo em uma base Direct Drive. Não extrapole ganhos do G923 para RS50 ou aumente amplitude/frequência sem teste controlado.

- Preservar FFB e espelhamento de segurança; não desativar limites ou proteção de saída.
- Evitar competição entre escritores HID, duplicação de efeitos e reforço indiscriminado de ressonâncias.
- Rampa de alterações, fallback em perda de telemetria, encerramento seguro e validação de estado.
- Manter builds experimentais em worktrees separadas e backup do executável funcional.
- Fechar apenas processos afetados antes de instalar; rollback verificável.
- Avaliar impacto com Performance Lab, sem alegar custo desprezível sem medir CPU, frame times e VR.
- Preferir coleta compartilhada e processamento por evento; nenhum serviço novo obrigatório para o candidato RH01.

## Expansão futura

O SXT V2 permite investigar a propagação mecânica entre plataforma do volante, pedaleira, suporte do câmbio e banco. O G923 possui dois motores acoplados mecanicamente à direção; não foi demonstrado controle independente de zonas esquerda/direita/superior/inferior do aro. A localização virtual por roda do carro não é localização física garantida.

Foram identificados dois dispositivos sem fio com `FF_RUMBLE`:

| Dispositivo | Conexão | Resultado RH02B |
|---|---|---|
| Machenike G3 V2 | 2,4 GHz, xpad, 045e:028e | Motor pesado/ambos/pulsos: médio; leve: fraco |
| Xbox One S | Bluetooth, 045e:0b20 | Todos os padrões testados: fraco |

Testes curtos com intensidades de 30–50%; classificação subjetiva, sem medição de aceleração da estrutura. O primeiro inventário/teste falhou por interpretação incorreta do bitmap sysfs; RH02B consultou diretamente as capacidades evdev e os dois controles responderam fisicamente. Nenhum driver adicional foi instalado. A montagem no cockpit e o roteamento estão **adiados por decisão do projeto**. Não são prioridade do RH01.

Planeja-se suporte futuro a Logitech RS50, pedais SimJack e bass shakers, com capacidades, limites, calibração e roteamento específicos. Não há alegação de compatibilidade física atual. Motores de rumble não são transdutores com frequência livremente controlável.

## Histórico e roadmap

| Etapa | Registro |
|---|---|
| AC11A–I | Integração do LogiWheel e supervisor de encerramento do relay; controles preservados |
| AC11G | Teste intensidade zero; stream háptico desligado mantendo possibilidade de modo RPM |
| AC11J–K | Auditoria upstream: configuração carregada no início, multiplicador geral |
| AC11L | Recarga de intensidade do jogo e controle In-Game Alpha 0.1 testados |
| AC11M | Presets por carro/global Alpha 0.2a; testes de salvamento e ON/OFF |
| AC11N | Auditoria de efeitos, ganhos e problemas percebidos |
| Experimento gamepads RH02B | FF_RUMBLE validado; expansão adiada |
| RH01 (núcleo do mixer) | Candidato isolado compilado: 200 testes aprovados, zero falhas; build release 6,18 s; ainda não instalado |
| RH02 (roadmap núcleo) | Motor, desaceleração, rev limiter e marcha |
| RH03 (roadmap núcleo) | Pesquisa CSP Bridge, LEDs e fidelidade FFB |
| RH04 (roadmap núcleo) | Interfaces KDE e In-Game sincronizadas |
| Posterior | EQ, calibração, Performance Lab, VR e atuadores adicionais |

Os identificadores RH02B do teste de rumble e RH02 do roadmap do núcleo pertencem a sequências experimentais diferentes. O foco atual é o núcleo RH01, não os controles auxiliares.

**Critério de aceitação RH01:** revisão upstream correta, candidato isolado, testes Rust executados com resultado registrado, nenhuma alteração involuntária do daemon instalado, confirmação da fonte de ganho FFB e validação física posterior. O script local preparado chama-se `RH01-mixer-core.sh`; não está incluído neste snapshot documental.

## Licenças e créditos

O projeto reconhece o trabalho de mescon e colaboradores do driver Linux/LogiWheel, Mhytee e colaboradores do TF4ALL e desenvolvedores do CSP. Logitech, TRUEFORCE, Assetto Corsa e demais marcas pertencem aos respectivos titulares. Não há afiliação oficial.

> [!IMPORTANT]
> O repositório foi criado com [Apache License 2.0](LICENSE). Os projetos upstream incluem código GPL-2.0 e TF4ALL declara GPL-2.0-only. Apache-2.0 e GPL-2.0-only não são automaticamente compatíveis para distribuição de uma obra combinada. Antes de publicar patches, forks ou código derivado, verificar os avisos e licenças de cada arquivo, manter atribuições e termos exigidos e definir uma estrutura de licenciamento compatível. Não relicenciar código de terceiros como Apache-2.0. Nesta publicação, a licença existente não foi alterada e nenhum código upstream foi importado.

**Escopo:** README técnico, registro de evidências, decisões e roadmap. Os binários locais, patches e instaladores não foram sincronizados. Não há release instalável nem declaração de que os recursos planejados já funcionem.
