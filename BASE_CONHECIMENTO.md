# Base de conhecimento — Avinox × Packbooster

> Documento mestre consolidando a engenharia reversa do sistema DJI Avinox e a análise do
> extensor de autonomia (Packbooster / WF Baterias de Lítio). Interoperabilidade e reparo.
> Índice dos documentos irmãos: `PROTOCOLO_AVINOX.md` (protocolo/BLE/segurança),
> `TABELA_ERROS_HMS.md` (154 códigos de erro), `CAPTURA_BARRAMENTO.md` (roteiro de bancada).
>
> **Legenda de confiança:** ✅ confirmado · 🟡 forte evidência · 🔴 hipótese a validar na bancada.

---

## 1. O sistema Avinox (fatos)
- ✅ **Avinox é hardware DJI.** Componentes: motores M1/M2/M2S; baterias FS600/FS800/FP700/RS600/RS800; display DP100.
- ✅ **Pack: 10S** — **36V nominal, 42V máximo** (10 × 4,2V). Faixa operacional ~30–42V.
- ✅ App **Avinox Ride 1.4.3** (`com.avinox.ride`): Flutter/Dart AOT (`libapp.so`) + DJI Mobile SDK (`libDJISDK_ffi`, `libDJIProtobuf`, `libDJIUpgradeCore`, `libdjibase`).
- ✅ Tipos de componente: `DevicePartType` = **Battery, ExternalBattery, Motor, Screen, WirelessLeftShift, WirelessRightShift**.
- ✅ **Bateria dupla OFICIAL existe** a partir do firmware **`01.03.01.10`** (abr/2026).

## 2. Protocolo e segurança (da descompilação)
- ✅ **BLE GATT**: serviço `0000FFF0`, características `FFF3/FFF4/FFF5`, CCCD `2902`; nome do device contém "Avinox". Também LTE + nuvem (`api.avinox-ebike.com`).
- ✅ **Framing DUML** (DJI) + payloads **Protobuf** (`Ebike*`).
- ✅ **Camada de segurança forte**: ECDH NIST P-256 + AES/CBC/PKCS7, nonce/assinatura (`X-Wk-Nonce`, `buildSignature`), chave de pareamento `BIKE_BLE_KEY`, handshake `EbikeSecurityCtrl*`, firmware assinado, armazenamento anti-adulteração RPMB, DRM pairip/Play Integrity.
- 🟡 **Handshake interno bateria↔tração** (fios de comunicação do cabo‑Y) é **separado do BLE** e ainda **não capturado**. Vocabulário no pool: `challenge` (6), `nonce` (6), `HMAC` (4), `Signature`, `AES`, `Certificate`, `verifyDevice`/`verifyComponents`, chaves por módulo (`EbikeModuleKeyV1`, `EbikeKeyList`), `EbikeSecurityCtrlVerifyRequest/ResponseMsg`.
- 🟡 **A bateria externa é componente que VINCULA**: `DevicePartTypeExternalBattery` fica no mesmo bloco do `EbikeComponentBindBloc` (pool linhas 45713–45778), junto dos shifters → provável caminho **bind/verify (desafio-resposta)**.

## 3. Erros relevantes (ver `TABELA_ERROS_HMS.md`)
- ✅ 154 códigos em 4 famílias: `1609` bateria/BMS (47), `2701` motor (63), `2703` sistema/segurança (42), `2705` periférico (2).
- ✅ **`0x160900a4`** — "remova as ligações externas e tente reiniciar para recuperar" → **o erro do display do Wesley**. Família bateria. Reason dinâmico (runtime).
- ✅ **`0x160900ac`** — troubleshooting do **cabo de força tipo‑Y**: firmware, carregador, conectores das 2 pontas / porta de alimentação da bateria / lado da unidade de assistência (poeira/água/corrosão), trocar cabo‑Y, tração, bateria. Reason dinâmico.
- ✅ **`0x160900ab`** — "Main battery communication error" (Crítico). **Confirmado em campo**: extensor de terceiros em paralelo, dispara a **70–80%**, motor desliga, some ao desconectar.
- ✅ **`0x27030021`** — "Non-official battery / illegal component" — **binding anti-furto**; fix = "Mark devices as lost" / re-bind no app.
- ✅ **`0x2701007a`** — erro de motor, reportado **junto com `27030021`**; o motor falha **em resposta** ao fault de bateria.
- ✅ **`0x27010083`** — bateria secundária/extensor ("dual battery"); sugestão oficial manda desconectar o cabo da secundária e voltar à principal.

## 4. O mecanismo de detecção (o achado central)
- ✅ **NÃO é fingerprint de marca.** O firmware não sabe se é WF/Volabike/genérico. Ele reage ao **comportamento implausível da própria bateria principal**.
- ✅ O shunt da principal é **interno**; tudo injetado na porta de carga está **a jusante** dele → a corrente medida pela principal deixa de bater com a carga do motor → "erro de comunicação".
- ✅ A linha divisória é **"contabilizado vs. invisível"**, não marca: a dupla oficial reporta pela comunicação → o sistema contabiliza sua corrente → não dispara. Qualquer extensor power-only é invisível ao shunt → dispara ao passar do limiar.
- ✅ Consequência: **todos os extensores power-only compartilham o mesmo mecanismo de erro**; o *se/quando* dispara varia com casamento elétrico e **versão de firmware** (firmwares antigos não disparavam — "funcionava até o update").
- ✅ **Boa notícia estratégica:** é um **limiar sobre o comportamento da principal**, não uma corrida armamentista contra detecção de dispositivo → uma solução **elétrica** que mantenha a leitura da principal plausível evita o erro sem vencer nenhuma detecção.

## 5. Diagnóstico do disparo a 70–80% (hipótese de trabalho)
Setup atual: **diodo ideal no extensor, sem DC-DC, paralelo desde 100%.** Bateria de teste pequena (**280Wh**).
- ✅ Capacidade (Wh) **não é a variável** — a bateria pequena trava igual. O que importa é **tensão relativa** e **sentido da corrente**.
- 🔴 **Cenário (A) — o extensor carrega a principal** (hipótese favorita): o extensor pequeno fica quase cheio (mal conduz enquanto a principal está mais alta); aos 70–80% a tensão da principal cai **abaixo** da do extensor → o diodo abre → corrente flui **extensor→principal** → o shunt vê **carga durante a descarga** → fault. Explica o timing (cruzamento de tensão) **e** por que a pequena faz isso (ficou ociosa/cheia).
- 🔴 **Cenário (B) — o extensor deixa a principal faminta** (corrente da principal → ~0 sob carga). Menos provável porque uma 280Wh não sustenta a carga do motor por muito tempo, e o disparo segue o SoC (não a carga).
- 🟡 **Mecanismo 2 (deslocamento de terra pelo retorno V−)** não descartado, mas o disparo seguir o **SoC** (e não carga/subida) joga contra ele ser o gatilho principal.
- ✅ **A limitação do hardware atual:** o diodo ideal bloqueia corrente voltando **pro extensor**, mas **não** bloqueia corrente indo **pra principal** — e é esse o sentido que dispara. Diodo no lado errado do problema.

### Teste que decide (bancada)
No instante do disparo, medir a **corrente da principal**: **negativa/entrando** → cenário (A) → **droop** resolve barato · **~zero** → cenário (B) → precisa de **controle ativo de corrente**.

## 6. O erro de SOBRETENSÃO (2 diodos ideais)
- ✅ Com 2 diodos ideais → **erro de alta tensão**.
- 🟡 Causa provável: **hunting/oscilação** entre dois diodos ideais com tensões quase iguais (brigam → micro-spikes repetidos) e/ou **spike indutivo de turn-off** (L·di/dt ao cortar corrente).
- ✅ **Janela de grampo apertada:** pack máx 42V e limiar de OV logo acima (~44–46V?) → só ~3V de janela → **não dá pra confiar em TVS pra grampear**. Estratégia certa: **não gerar o pico** (matar hunting + suavizar turn-off), TVS só como backstop.
- 🔴 Falta medir: **o limiar exato de OV do sistema** e a forma do pico (spike isolado vs. oscilação).

## 7. Espaço de soluções de hardware
Objetivo: extensor que **nunca sobe acima da principal** (não a carrega) e **garante a principal sempre entregando sua fração** (leitura plausível), sem gerar sobretensão.

| Abordagem | O que resolve | Limite |
|---|---|---|
| **Resistor série (droop passivo)** | teste rápido; desloca o disparo | lossy (I²R), não acompanha SoC, resolve só metade |
| **LTC4370** (balanceador de corrente + diodo ideal) | conceito ideal (sharing + reverso + anti-hunting) | **❌ 18V (máx abs 24V) — inutilizável a 42V** |
| **LTC4359** (diodo ideal HV ~100V) ×2 + droop | reverso + OR-ing a 42V | não balanceia sozinho (precisa do droop pra não brigar) |
| **LTC4364** (diodo ideal + **proteção OV** 80V) ×2 | reverso + OR-ing **+ resolve a sobretensão** | ⭐ bom combo pros dois problemas |
| **Servo com MCU** (INA240/293 high-side + gate drive) | controle total da razão de share e da curva ao longo do SoC; anti-reverso | precisa de firmware (mas é o perfil do Wesley) |
| **DC-DC em corrente constante** | controle total | volta ruído de chaveamento (filtrar); v1.5 |

**Números pra 10S/42V:** FET Vds ≥ **60V** (ideal 80–100V, margem de regen/transiente). Rsense dimensionado ao pico de corrente do motor (**falta esse número**). TVS standoff ~45V só como backstop.

**Recomendação consolidada:** curto prazo = diodo ideal + droop passivo + TVS/snubber (provar conceito na bancada); produto = **LTC4364 + droop** ou **servo com MCU** (controle total). A razão de share vem do limiar que a bancada medir.

## 8. Caminho v2 — ser reconhecido como bateria legítima
- ✅ É a única rota **verdadeiramente transparente** (o sistema passa a contabilizar a corrente do extensor) e **imune a updates**.
- 🟡 **Go/no-go preliminar = provavelmente cripto-gated** (desafio-resposta com chave), pela presença de bind/verify + nonce/HMAC/assinatura/chaves por módulo e pela ext battery ser componente que vincula.
- 🔴 **O que só a bancada decide:** o handshake interno é cripto **a cada boot** (runtime) ou só **uma vez no bind**? → capturar o boot da principal 3× (se o nonce muda = cripto).
- ❌ **Firmware binário inacessível sem a bike:** a URL é servida por API autenticada (`api.avinox-ebike.com/app/upgrade/check`, não liberada na sessão); `dl.` é bucket S3 (só manuais, listagem negada); `fm.` é API JSON. Só dá pra pegar capturando a chamada autenticada da app.

## 9. O que a comunidade tem (e onde estamos à frente)
- ✅ Decodificaram o **formato dos arquivos de ride** (.proto: header 251B, magic 0xA5A5A5A5, frames 0x02EB, campos protobuf mapeados).
- ✅ AvinoxLab tem só `0x160900ab`, `27030021`, `2701006f/7a`. **Ninguém decodificou `a4`/`ac`** (achados nossos).
- ❌ **Ninguém capturou pacotes do barramento interno nem sondou CAN/comunicação** — todos param na leitura do código no app. Aqui lideramos.

## 10. Lacunas abertas (só a bancada preenche)
- [ ] Pinout físico do conector + CAN vs UART + baud.
- [ ] **I_principal no disparo dos 70–80%: negativa vs. zero** → droop vs. controle ativo.
- [ ] **Limiar de OV do sistema** + forma do pico de sobretensão.
- [ ] Pico de corrente do motor (dimensiona FET/Rsense).
- [ ] Boot handshake da principal (3×) → **go/no-go cripto do v2**.
- [ ] (Se possível) captura da dupla oficial → como a 2ª fonte se anuncia e é contabilizada.

## 11. Dados técnicos úteis
- Firmwares (AvinoxLab): `01.03.03.50` (Nov/26) · `01.03.02.29` · `01.03.02.21` · `01.03.02.16` · **`01.03.01.10` (dupla oficial)** · `00.14.01.03` (Dez/25) · … · `00.07.04.04` (Set/24).
- Hosts: `api.avinox-ebike.com` (API, autenticada), `dl.avinox-ebike.com` (S3, manuais), `fm.avinox-ebike.com` (API firmware), `account.`, `account`.
- Ferramentas usadas: blutter (Dart 3.5.4 AOT), apktool/unzip, scope/sniffer (planejado).
