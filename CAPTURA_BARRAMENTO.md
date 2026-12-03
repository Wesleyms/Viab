# Captura do barramento interno Avinox — roteiro de bancada

> Objetivo: decodificar o **handshake interno bateria↔unidade de tração** (fios de comunicação do cabo‑Y),
> pra avaliar se o Packbooster pode ser reconhecido como 2ª bateria legítima (v2) e, em paralelo,
> medir a parte elétrica que dispara o erro `0x160900a4/ab` no setup atual (diodo ideal, sem DC-DC, paralelo desde 100%).
> Material de interoperabilidade/reparo — WF Baterias de Lítio / Packbooster.

---

## 0. Antes de ligar nada — segurança
- Fusível na linha de potência do extensor; EPI; extintor de lítio por perto.
- Nunca curto-circuitar CAN‑H/CAN‑L nem os pinos de dados ao V+.
- Primeiro só **escutar** (alta impedância). Nada de injetar no barramento nesta fase.

---

## 1. Descobrir o pinout do conector (multímetro, bike desligada)
No conector de carga / cabo‑Y, mapear os pinos:
- **V+** e **V−**: tensão de pack (ex.: ~42–58 V conforme S‑count). Medir com multímetro.
- **Pinos de dados**: continuidade/baixa tensão. Candidatos a CAN‑H/CAN‑L ou UART TX/RX.
- Anotar a posição física de cada pino (foto + diagrama). Registrar aqui:

| Pino | Função (medida) | Tensão repouso | Observação |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

---

## 2. Identificar a camada física (osciloscópio, bike ligando)
Com a bike ligando (momento do boot = handshake acontece):
- **Dois fios ~2.5 V em repouso, sinais diferenciais espelhados** → **CAN**. Medir bit time → baud (125k/250k/500k/1M?).
- **Um fio alternando 0↔3.3/5 V, o outro idem (TX/RX)** → **UART**. Medir largura do bit → baud (115200? 1M?).
- Registrar: tipo = ____, baud = ____, níveis = ____.

> Hipótese de partida (pela descompilação): **DUML sobre CAN ou UART**, mesmo framing do BLE.

---

## 3. Montar o sniffer (conforme a camada)
**Se CAN:**
- Adaptador: CANable/CANtact/Kvaser, ou RPi + MCP2515.
- `sudo ip link set can0 type can bitrate <baud>; sudo ip link set can0 up`
- `candump -L can0 > boot.log` (modo só-escuta / listen-only pra não ACKar).

**Se UART:**
- Analisador lógico (Saleae/genérico) OU FTDI em escuta passiva (só RX, GND comum).
- Capturar nos dois sentidos (bateria→tração e tração→bateria) = 2 canais.

**Tap:** sondas de alta impedância em paralelo; não terminar/ACKar o barramento.

---

## 4. Experimento A — handshake de boot da bateria PRINCIPAL (custo ~zero)
Toda bateria se anuncia no boot. Captura o protocolo **mesmo com uma bateria só**.
1. Sniffer logando.
2. Ligar a bike do zero. Capturar os primeiros ~2 s.
3. Repetir 3× (desliga/liga) pra separar o que é fixo do que varia (→ se varia a cada boot = **nonce/desafio**).
4. Procurar no log:
   - Frames de **identidade** (serial, tipo de componente, capacidade, S‑count).
   - Frames de **desafio-resposta** (bytes aleatórios que mudam a cada boot + resposta de tamanho fixo = assinatura/HMAC).
   - Framing DUML (magic, len, cmd set/id, payload protobuf).

**Decisão go/no-go (sai daqui):**
- Só **anúncio** (identidade estável, sem bytes aleatórios respondidos) → **imitável** → v2 viável.
- **Desafio-resposta** (nonce muda a cada boot, resposta assinada) → precisa de **chave** → v2 depende de extração.

## 5. Experimento B — bateria dupla OFICIAL (se tiver acesso)
Repetir a captura com a 2ª bateria oficial conectada (fw ≥ 01.03.01.10):
- Como a 2ª fonte **se anuncia** e qual `DevicePartType` usa.
- Como a tração **contabiliza a corrente** das duas (isso é o que satisfaz o Mecanismo 1).
- Se há bind/verify extra no boot da secundária.

---

## 6. Medição elétrica — por que trava nos 70–80% (com a bike atual)
Em paralelo à captura de dados, resolver (A) vs (B) do diagnóstico:

**A pergunta única:** no instante do disparo do erro, a corrente da **bateria principal** está:
- **Negativa / entrando** (o extensor está carregando a principal) → cenário **(A)** → conserto: **droop** (R série / tensão do extensor abaixo da principal).
- **~Zero sob carga** (o extensor assumiu tudo) → cenário **(B)** → conserto: **limitação ativa de corrente** (DC-DC CC) ou casamento fino dos packs.

**Como medir:**
- Alicate amperímetro DC no cabo da **principal** e no cabo do **extensor** (sinal/sentido).
- Telemetria do BMS via app/log (corrente, tensão, SoC) sincronizada.
- Anotar SoC / V_principal / V_extensor / I_principal / I_extensor **no momento exato** em que `0x160900a4/ab` aparece.

| SoC | V_principal | V_extensor | I_principal | I_extensor | Erro? |
|---|---|---|---|---|---|
| 100% | | | | | |
| 90% | | | | | |
| 80% | | | | | |
| 75% | | | | | |
| 70% | | | | | |

---

## 7. O que já sabemos (contexto da descompilação)
- Erro no display = `0x160900a4` (sugestão "remova as ligações externas…"); vizinhos `ab` (comunicação bateria, relatado em campo com extensor paralelo a 70–80%) e `ac` (troubleshooting do cabo‑Y).
- A bateria externa é **componente** (`DevicePartTypeExternalBattery`), no mesmo bloco do `EbikeComponentBindBloc` → provável caminho de **bind/verify**.
- Camada de segurança tem `challenge`/`nonce`/`HMAC`/`Signature`/`AES` + chaves por módulo (`EbikeModuleKeyV1`, `EbikeKeyList`) → **inclina pra desafio-resposta** (v2 provavelmente cripto-dependente).
- Bateria dupla oficial existe a partir do fw **01.03.01.10** (abr/2026).
- Binário de firmware é servido via API autenticada (`api.avinox-ebike.com/app/upgrade/check`); `dl.` é bucket S3 (só manuais), `fm.` é API JSON. Sem a bike (pra capturar a chamada autenticada) não dá pra baixar a imagem.

## 8. Lacunas que só a bancada preenche
- [ ] Pinout físico do conector (§1)
- [ ] CAN vs UART + baud (§2)
- [ ] Dump do boot da principal (§4) → **go/no-go do handshake**
- [ ] Corrente da principal no disparo: negativa vs zero (§6) → **droop vs controle ativo**
- [ ] (Se possível) captura da dupla oficial (§5)
