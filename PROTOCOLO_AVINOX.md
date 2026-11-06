# Protocolo de Comunicação Avinox — Engenharia Reversa do App

> Documento de interoperabilidade para o projeto **Packbooster** (WF Baterias de Lítio).
> Base: APK **Avinox Ride 1.4.3** (`com.avinox.ride`, XAPK APKPure), extraído e analisado
> estaticamente (sem executar o app, sem conectar a nenhum motor).
> Finalidade: entender como o aplicativo conversa com o sistema de motor Avinox para
> permitir que um acessório (bateria extensora) coexista no barramento.

---

## 1. Resumo executivo

O "Avinox" **não é um sistema proprietário independente** — é o sistema de drive
e-MTB da **DJI**. O app é um aplicativo **Flutter** que embarca o **DJI Mobile/Open SDK**
nativo. Tudo que diz respeito à comunicação com a bicicleta passa por essa stack.

Pontos-chave para o Packbooster:

| Aspecto | Achado |
|---|---|
| Fabricante real da eletrônica | **DJI** (libs `libDJISDK_ffi.so`, `libDJIProtobuf.so`, `libDJIUpgradeCore.so`, `libdjibase.so`, `libdji_innertools.so`) |
| Transporte local | **BLE GATT** — serviço `FFF0`, características `FFF3/FFF4/FFF5` |
| Também existe | Conexão **LTE** (SIM embarcado no bike) e **nuvem** (`api.avinox-ebike.com`) |
| Codificação de mensagens | **Protocol Buffers** (protobuf) dentro do framing DJI (**DUML**) |
| Modelo de dados | Mensagens `Ebike*` (catálogo completo na seção 6) |
| **Segurança (bloqueador)** | Comandos de controle usam **handshake ECDH (curva NIST P-256) + AES/CBC/PKCS7** com nonce/assinatura e uma chave de pareamento (`BIKE_BLE_KEY` / `EbikeKey`) |

**Conclusão de viabilidade:** *ler* telemetria coexistindo no BLE é plausível, mas
*enviar comandos* ao motor exige passar pela camada de segurança (pareamento +
criptografia autenticada), o que não é contornável apenas observando o app. Para o
Packbooster, o caminho realista é **ser uma bateria "burra" compatível eletricamente**
(o motor a enxerga como fonte) e, se precisar de dados, **ler** via BLE — não tentar
falar o protocolo de comando autenticado do motor. Ver seção 8.

---

## 2. Identidade do pacote e arquitetura

- **Package:** `com.avinox.ride`
- **Nome:** Avinox Ride — **Activity principal:** `com.avinox.ride.ebike.MainActivity`
- **App class:** `com.avinox.ride.ebike.App` (nota interna: `avinox-app`)
- **Framework:** Flutter — toda a lógica Dart está compilada em AOT dentro de
  `lib/arm64-v8a/libapp.so` (24 MB). As strings legíveis vêm dos nomes de classes/campos
  serializáveis (JSON) e logs de debug deixados no binário.
- **SDK de comunicação:** DJI (nativo). Observadas referências a OSDK / "registerPushPack",
  OSD push, e framing com `seq`/`sender_seq`/`receiver_seq` típico do DUML.
- **BLE plugin (Flutter):** `flutter_blue_plus` (pacote `com.boskokg.flutter_blue_plus`,
  proto `flutterblueplus.proto` presente no DEX).
- **Outras libs:** Huawei HMS (push/ML barcode para QR de pareamento), Firebase, play-services.

---

## 3. Camada de transporte (BLE)

### 3.1 Perfil GATT observado (constantes em `libapp.so`)

| UUID | Papel provável |
|---|---|
| `0000FFF0-0000-1000-8000-00805F9B34FB` | **Serviço primário** de comunicação com o bike |
| `0000FFF3-0000-1000-8000-00805F9B34FB` | Característica do serviço FFF0 |
| `0000FFF4-0000-1000-8000-00805F9B34FB` | Característica do serviço FFF0 |
| `0000FFF5-0000-1000-8000-00805F9B34FB` | Característica do serviço FFF0 |
| `00002902-...` | CCCD (descriptor padrão para habilitar notify/indicate) |
| `00002A05-...` | *Service Changed* (GATT genérico) |
| `00001801-...` | *Generic Attribute* (GATT genérico) |

O par FFF0 + (FFF3/FFF4/FFF5) é o padrão clássico da DJI para e-bike: uma característica
para **escrita** (comandos app→bike), uma para **notify** (bike→app) e, em geral, uma
terceira auxiliar. O app usa tanto `writeCharacteristic` quanto `writeWithoutResponse`
(ambas as chamadas aparecem no binário), e habilita `notify` via CCCD `2902`.

> **Ação de validação:** confirmar no bike real qual das três (FFF3/FFF4/FFF5) tem a
> propriedade *Write* e qual tem *Notify* — isso só se determina lendo as propriedades
> GATT do dispositivo (um simples scan com nRF Connect resolve).

### 3.2 Descoberta / scan

- O app filtra dispositivos cujo nome contém **"Avinox"**.
- Constantes internas: `DJI_BIKE_BLE_DEVICE_TYPE`, `DJI_PHONE_BLE_CONNECT`,
  `BIKE_BLE_KEY`, `BikeLinkType.`, `EbikeConnectedLinkType`.
- Pareamento também pode ser iniciado por **QR code** (daí o ML Kit barcode + câmera).

### 3.3 Tipos de link (não é só BLE)

O sistema suporta múltiplos canais simultâneos — relevante porque telemetria pode vir
pela nuvem, não só pelo BLE:

- **BLE** (local, telefone↔bike)
- **WIFI** (referenciado em `DataLinkType`/`BikeLinkType`)
- **LTE** (bikes "Corsa 3 LTE/3G" têm SIM — `EbikeIsInsertSimCard`, `EbikeApnInfo`,
  `EbikeApnMode`, APN config) → telemetria e antifurto via rede móvel
- **Nuvem:** `https://api.avinox-ebike.com/api/e-bike-be/proxy/api/device-manager/`
  (produção) e `https://stag-api.avinox-ebike.com/...` (staging)

---

## 4. Framing do protocolo (DUML / DJI)

A comunicação segue o protocolo de aplicação da DJI (conhecido como **DUML**), com as
cargas úteis codificadas em **Protocol Buffers**. Evidências no binário:

- `libDJIProtobuf.so` + arquivos `.proto` embarcados.
- Campos de controle de sequência: `sender_seq`, `ReceiverSeq`, `expected seq`,
  `rsp seq`, `dds seq` → cada frame tem número de sequência e correlação req/resp.
- Verificação de integridade: múltiplas referências a **CRC** (`CRC32`,
  "recorded CRC value" / "calculated CRC value" — rotina de validação de frame).
- Cada operação é uma mensagem nomeada `Ebike<Coisa>` com variantes `...Msg`
  (wire/transport), `...Event` (push assíncrono) e `...Para`/`...Req`/`...Set`/`...Get`
  (request/response).

> **Importante:** os números exatos de *CmdSet*/*CmdId* do DUML **não** são extraíveis de
> forma confiável por strings (estão em código/tabelas binárias no `libdjisdk_ffi.so`).
> Para obtê-los seria necessário captura de tráfego BLE real (sniffing HCI) ou análise
> dinâmica. A estrutura, porém, está clara: `[framing DUML + seq + CRC] → [protobuf Ebike*]`.

---

## 5. Camada de segurança (o bloqueador de comando)

Esta é a parte mais importante para decidir a estratégia do Packbooster.

Evidências de que **comandos de controle são criptografados e autenticados**:

- **Criptografia simétrica:** `AES/CBC/PKCS7`, `AESMode.`, `EncryptionType.`,
  `EbikeCmdEncType.` ("init over isEncryption:", "indicateEncryptionRequired",
  "notifyEncryptionRequired", "encryptType:", "ENCRYPTED_SIZE").
- **Acordo de chave assimétrico:** constantes da curva **NIST P-256 (secp256r1)**
  presentes em `libapp.so` — o primo do campo
  (`ffffffff00000001000000000000000000000000ffffffff...`) e a ordem do grupo
  (`ffffffff00000000ffffffffffffffffbce6faada7179e84f3b9cac2fc632551`). Indica
  **ECDH/ECDSA sobre P-256** para estabelecer chave de sessão / assinar.
- **Handshake de sessão:** mensagens dedicadas
  `EbikeSecurityCtrlRequestMsg` / `EbikeSecurityCtrlResponseMsg` /
  `EbikeSecurityCtrlVerifyRequestMsg` / `EbikeSecurityCtrlVerifyResponseMsg`
  (`EbikeSecurityCtrlCMD`) → troca desafio/resposta antes de aceitar comandos.
- **Nonce + assinatura:** `X-Wk-Nonce`, `X-Wk-Signature-Method`, `buildSignature`,
  `signature:` → anti-replay.
- **Chave de pareamento persistente:** `BIKE_BLE_KEY`, `EbikeKey` (`keyConnection:`),
  `EbikeKeyList`, "Backup do código chave no app. Se a chave for perdida...".
- **Antifurto / seguro:** `EbikeTheftInsuranceSecureCommunication`,
  `EbikeTheftInsuranceSecureReqMsg/RspMsg`, bloqueio de motor atrelado à conta/dispositivo
  ("se marcado como perdido, a assistência do motor não estará disponível").
- **Firmware assinado:** `CARE_FIRMWARE_NONCE_VERIFY_FAIL`, `CARE_SIGNATURE_ERROR`
  (OTA via `libDJIUpgradeCore.so`) → não dá para flashear firmware alternativo.

**Implicação:** para *enviar* qualquer comando ao motor (mudar nível de assistência,
travar/destravar, etc.), um dispositivo precisa ter completado o pareamento e possuir a
chave de sessão negociada por ECDH. Observar o app no BLE **não** revela essa chave — ela
é por-dispositivo e negociada em runtime. Portanto, **replicar o controle do motor é
inviável sem a chave**, e não é algo que o Packbooster precise fazer.

---

## 6. Catálogo do modelo de dados (mensagens `Ebike*`)

Extraído dos nomes de classe serializáveis em `libapp.so`. Agrupado por função.

### 6.1 Conexão, identidade e pareamento
`EbikeKey`, `EbikeKeyList`, `EbikeBindAction`, `EbikeBindVerifyAction`,
`EbikeConnectedLinkType`, `EbikeLinkType(List)`, `EbikeRemoteConnectInfo/State`,
`EbikeActivateStateGet`, `EbikeBrandCode`, `EbikeModel`, `EbikeSnCodeInfo`,
`EbikeWholeSn`, `EbikeWakeUp(V)`, `EbikeDeviceStateMsg`, `EbikeToBParam`.

### 6.2 Componentes do sistema (motor, display, bateria, câmbio)
`EbikeComponents`, `EbikeComponentInfo`, `EbikeComponentManager`,
`EbikeComponentBindStatus/Bloc`, `EbikeComponentIllegalStatus`,
`EbikeComponentLossStatus`, `EbikeComponentState`, `EbikeAccessoryInfo`,
`EbikeDerailleurInfo` (câmbio eletrônico), `EBikeSubModule(Info)`.

### 6.3 Assistência / tuning do motor (o "coração" do controle)
`EbikeAssInfo(New)`, `EbikeAssOrder(New)` (ordem de nível de assistência),
`EbikeAssPara`/`EbikeAssParaFetch`/`EbikeAssParamType`, `EbikeAssModeCtrl`,
`EbikeAssLevelMsg`, `EbikeAssDefaultValue`, `EbikeAssMaxPowerDefaultValue`,
`EbikeAssTorqueDefaultValue`, `EbikeAssPowerGlobalMaxValue`,
`EbikeAssTorqueGlobalMaxValue`, `EbikeSetEbikeAssParaReqV`.
Modos: **Eco / Trail / Auto / Turbo / Boost / Custom** — cada um com params default:
`EbikeDeviceCapAssEcoTypeDefaultParam`, `...TrailType...`, `...AutoType...`,
`...TurboType...`, `...CustomType...`, `EbikeDeviceCapBoostAssParams`,
`EbikeBoostAssSwitch`, `EbikeBoostAutoSwitch`, `EbikeBoostAssPartEnhanceSwitch`,
`EbikeAutoboostSet`. Parâmetros por modo: nível de assistência, **coppia/torque máx**,
**potência máx**, **aceleração máx** (`max_torque`, `max_power`, `max_acc`).

### 6.4 Bateria (interno + externo) — relevante p/ Packbooster
`EbikeBatteryInfo`, `EbikeBatteryCap(Msg)`, `EbikeBatteryState`,
`EBikeBatteryCapacityInfo`, `EbikeChargeMaxSoc`,
**`EbikeDeviceCapExternalBattery`**, **`EbikeExtBatteryInfo`**,
**`EbikeExtBatteryChargeMaxSoc`**, `eBikeBatteryChangeSoc`.
→ **O sistema JÁ tem o conceito de "bateria externa" (`ExternalBattery`).** Este é o
gancho mais importante para o Packbooster — ver seção 8.

### 6.5 Telemetria / dados de pedalada (push em tempo real)
`EbikeCyclingData(Msg)`, `EbikeRealTimeMotionStatus`, `EbikeRealTimeOsdMotionStatus`,
`RealTimeMotionStatusSwitch`, `EbikePushOsdkData`, `EbikeOSDPush`, `EbikeOsdStateUpdate`.
Campos observados (chaves de log):
`speed / avgSpeed / maxSpeed`, `avgCadence / maxCadence`,
`motorPower / avgMotorPower / maxMotorPower`, `riderPower / avgRiderPower / maxRiderPower`,
`motorTorque / avgMotorTorque / maxMotorTorque / motorMaxTorque`,
`riderTorque / avgRiderTorque / maxRiderTorque / riderMaxTorque`,
`torque / avgTorque / maxTorque`, `range / defaultRange`, `tripDistance`,
`avgPower / maxPower / riderMaxPower`.
→ Separa explicitamente **potência/torque do motor** vs **do ciclista**.

### 6.6 Bateria — diagnóstico / faults (strings de erro)
Undervoltage, Cell Undervoltage, Cell Voltage Too High, Voltage Too High,
Discharge Overcurrent, Temperature Too High/Low, Charging Temperature Too High,
MOSFET Temperature Too High (charge/discharge), Temperature Sensor Error,
Three-Terminal Fuse Temperature/Voltage Too High, Low Temperature
Charging/Discharging Protection. → BMS reporta esses códigos pelo mesmo canal.

### 6.7 Configurações do display / tela
`eBikeScreenDial`, `EbikeDialInfoNew(s)`, `EbikeDialResetAction`,
`EbikeDeviceCapScreenDialType`, `EbikeDeviceCapScreenRegion`, `eBikeScreenRegion`,
`eBikeScreenPassword`, `EbikeScreenTiltAngle`, `EbikeScreenNavStorage`,
`EbikeScreenIllegalComponentStatus`, `EbikeOsdDeviceLockEnable`.

### 6.8 Navegação / GPS / percurso
`EbikeLocation`, `eBikeGps`, `EBikeLastGPSInfo`, `eBikeMarker`,
`EbikeNavTrackFileReq/CreateReq`, `EbikeDeviceCapDeviceNavParam`, `EbikeAlarmGpsRoute`,
`EbikeRideRecControl`, `EbikeRideRecordState`, `EbikeRideRecodeCtrlType`.

### 6.9 Antifurto / segurança / Apple Find My
`EbikeSecurityCtrl*` (handshake, seção 5), `EbikeResetBikePassWord`,
`EbikeDeviceCapPassword`, `EbikeAlarmLevel`, `EbikeAbnormal(Info)`,
`EbikeTheftInsuranceSecure*`, `EbikeAppleFindMyTokenGet/Set`,
`EbikeAppleFindMyBroadcastSwitch`, `EbikeOsdDeviceLockEnable`.

### 6.10 Unidades, rede, privacidade, debug
`EbikeAngleUnit`, `EbikeLengthUnit`, `EbikeTempUnit`, `EbikeTimeUnit`,
`EbikeApn*` (config APN do modem LTE), `EbikeNetworkServiceSwitch`,
`EbikeDataPrivacyCloudSwitch`, `EbikeDataPrivacyRCSwitch`, `EbikeHmsData`,
`EbikeDebugGet/Set`, `EbikeBackWheelPerimeter` (perímetro da roda → cálculo de velocidade),
`EbikeHeartRateSetting` (assistência adaptativa por frequência cardíaca),
`EbikeCapacitiesTlvId` / `EbikeDeviceSupportCapList` (descoberta de capacidades via TLV).

---

## 7. Backend / nuvem

- Produção: `https://api.avinox-ebike.com/api/e-bike-be/proxy/api/device-manager/`
- Staging: `https://stag-api.avinox-ebike.com/...`
- Autenticação de requisições: estilo AWS SigV4 (`AWS4-HMAC-SHA256`) + cabeçalhos
  próprios `X-Wk-Nonce`, `X-Wk-Signature-Method`.
- Funções: gerenciamento de dispositivo, bind/unbind de conta, backup de rides na nuvem,
  migração de conta, ativação (`getEagleActiveUrl`, `hmacSHA1`).
- Seleção de região muda o servidor (`getAvinoxHost`, `regionDomainList`).

---

## 8. O que isso significa para o Packbooster (recomendações)

### 8.1 O caminho que NÃO vale a pena
Tentar **falar o protocolo de comando do motor** (emular o app, enviar `EbikeAssOrder`,
travar/destravar). Barrado pela camada ECDH P-256 + AES + chave de pareamento por
dispositivo (seção 5). Não é extraível do app estaticamente e seria, na prática, quebra
de um esquema de segurança — fora de escopo.

### 8.2 O caminho promissor: a bateria externa já é um conceito nativo
O firmware tem **`EbikeDeviceCapExternalBattery` / `EbikeExtBatteryInfo` /
`EbikeExtBatteryChargeMaxSoc`**. Ou seja, o sistema Avinox/DJI **já prevê uma bateria
externa** (range extender) e reporta o estado dela. As perguntas a responder no hardware
real, não no app:

1. **Interface física/elétrica:** o range extender oficial da DJI conecta em qual porta?
   É um "dumb parallel battery" (entra na porta de carga/discharge com BMS próprio
   negociando corrente) ou há um barramento de dados (CAN/UART/1-Wire) entre bateria e
   motor?
2. **Há handshake bateria↔motor?** Se `EbikeExtBatteryInfo` é populado, o motor recebe
   dados da bateria externa de algum jeito. Descobrir se é:
   - só elétrico (motor mede tensão/corrente), **ou**
   - um barramento digital com seu próprio protocolo (provável CAN ou UART proprietário,
     **separado** do BLE do app).
3. **Esse barramento bateria↔motor é o que o Packbooster precisa falar** — e ele NÃO está
   no APK (o APK só fala com o motor via BLE; a conversa motor↔bateria é interna ao bike).

### 8.3 Próximos passos de investigação (hardware)
- **Sniff BLE HCI** com um bike real + app oficial → capturar o handshake e as mensagens
  `EbikeExtBatteryInfo`/`EbikeCyclingData` reais para mapear os CmdSet/CmdId do DUML
  (preenche a lacuna da seção 4). Isso dá acesso de **leitura** de telemetria.
- **Inspecionar fisicamente** o conector da bateria oficial (pinagem) e verificar com
  osciloscópio/analisador lógico se há linha de dados (CAN diff pair? UART? SMBus?).
- Se houver barramento digital bateria↔motor: capturá-lo é o alvo real do protocolo de
  comunicação do Packbooster — **não** o BLE do app.

### 8.4 Risco regulatório/garantia
O sistema amarra motor↔conta↔componentes (`EbikeComponentBindStatus`,
`EbikeComponentIllegalStatus`, antifurto, firmware assinado). Um acessório não homologado
pode disparar `EbikeComponentIllegalStatus` / alarme. Vale desenhar o Packbooster para
ser visto como fonte de energia compatível, não como componente que precisa se registrar.

---

## 8-B. Atualização de firmware (OTA) — existe código p/ a bateria?

**Resposta curta:** o app **não** contém código para atualizar o firmware de uma
bateria de terceiros, e **nenhum binário de firmware vem embarcado no APK**. O que existe
é o orquestrador OTA da própria DJI (`libDJIUpgradeCore.so`), que só atualiza componentes
DJI com firmware **assinado e baixado do servidor**.

### Como o OTA funciona
1. **Sem firmware no app.** Varredura do XAPK não achou `.bin/.img/.dfu/.fw/.sig/.pkg`
   (apenas `AssetManifest.bin` e `DebugProbesKt.bin`, que não são firmware).
2. **Consulta ao servidor:** `FFI_FetchFirmwareInformation` → `downloadUrl` + `md5`
   (endpoints `/app/upgrade/check`, `/app/upgrade/public/check`; tela
   `/ebike/page/upgrade/page_upgrade.dart`).
3. **Download** do pacote assinado (verificação `content-md5`).
4. **Transferência para o bike** em segmentos, pela ligação (BLE/LTE):
   `ReceiveFirmwareDataRequest module_id / file_size / file_name`,
   `FirmwareFileReceiveReq(Success/Failed) file_id`, com retries configuráveis.
5. **Distribuição por componente/submódulo:** cada módulo é identificado por
   `component`, `device_type`, `device_index`, `module_id`, `component_uuid`, com versão
   própria. Atualização "consistente" (todos os módulos numa leva):
   `FFI_StdStartConsistentUpgrade`, `FFI_CancelConsistentUpgrade`,
   observers de progresso (`FFI_StdUpgradeProgressObserver`, `UpgradeStep.upgrading`,
   `progress:`).

### A bateria é um componente desse esquema
Evidências: `GetSubModuleSN`, `GetSubModuleVersion`, `EBikeSubModuleInfo(Msg/Para)`,
`_onBatteryActive activateModulePushMsg`, `total_battery_value`, `EbikeExtBatteryInfo`,
`FFI_StdConfigFileSubModuleInformation`. Ou seja, a bateria DJI recebe firmware pelo mesmo
pipeline dos demais módulos — não há um canal separado "só da bateria".

### Por que isso NÃO serve para o Packbooster (e os bloqueios)
- **MD5 + assinatura obrigatórios:** `firmware verify md5`, `module_file md5 check failed`,
  `bind Step2 success: firmware signed`.
- **Assinatura/nonce verificados no device:** `CARE_FIRMWARE_NONCE_VERIFY_FAIL`,
  `CARE_FIRMWARE_SIGNATURE_ERROR` (e `FLY_SAFE_SIGNATURE_ERROR`).
- **Amarração a conta/SN/MAC + blacklist:** `CARE_FIRMWARE_ACCOUNT_VERIFY_FAIL`,
  `CARE_FIRMWARE_DRONE_SN_VERIFY_FAIL`, `CARE_FIRMWARE_SERVCE_MAC_VERIFY_FAIL`,
  `CARE_FIRMWARE_IN_BLACKLIST`, `CANNOT_UPGRADE_IN_CUR_STATE`.

Conclusão: firmware não assinado pela DJI é rejeitado pelo hardware. O app só empurra
**firmware DJI assinado** em **componentes DJI**.

### Recomendação para o Packbooster
- O update de firmware do Packbooster precisa ser um **caminho próprio e independente**
  (bootloader/DFU próprio, assinatura própria) — nunca depender do OTA do app Avinox.
- **Não** apresentar o Packbooster como submódulo DJI no barramento: isso faria o sistema
  esperar firmware assinado DJI e marcá-lo como `EbikeComponentIllegalStatus` / disparar
  alarme. Ser visto como fonte de energia compatível, não como componente registrável.

---

## 8-C. Extensor de autonomia / uso de 2 baterias (bateria externa)

**Sim — o sistema Avinox/DJI prevê explicitamente uma bateria externa / extensor de
autonomia como componente de primeira classe.** Este é o achado mais importante para o
posicionamento do Packbooster.

### Evidências (strings em `libapp.so`)
- **Tipo de componente reconhecido:** `DJI_BIKE_EXTERNAL_BATTERY`,
  `DevicePartTypeExternalBattery`.
- **Capacidade por modelo:** `EbikeDeviceCapExternalBattery`, `isSupportExternalBattery`,
  `DeviceCapacityState changed: isSupportExternalBattery=`,
  `deviceCapExternalBatteryFromV1String` (anunciada no TLV/string de capacidades),
  `shouldShowExtBattery` (UI condicional), `extChargeMaxSocAction: device does not
  support external battery` (bikes sem suporte recusam).
- **Termo de produto:** `charge_battery_extender` / `battery_extender`
  ("Zusatzakku" = akku auxiliar, em alemão).
- **Mensagem de dados:** `EbikeExtBatteryInfo`, `ExternalBatteryCapMsg`.

### Dados que o app lê da bateria externa
| Campo | Significado |
|---|---|
| `externalBatteryCap` / `externalBatteryCapacity` | Capacidade / carga da externa |
| `extBatteryState` / `extBatteryStateEnum` / `extBatteryStatus` | Estado (carregando/descarregando/erro) |
| `extBatteryTemp` | Temperatura da externa |
| `externalBatteryCycleTimes` / `extBatteryCycleTimes` | Nº de ciclos |
| `externalBatteryHealth` | Saúde (SOH) |
| `EbikeExtBatteryChargeMaxSoc` / `ebikeExtBatteryChargeMaxSoc` | Limite máx. de carga (configurável) |
| `totalBatteryCap` | **Capacidade combinada** (interna + externa) |
| `startExtBatteryListening` / `stopExtBatteryListening` | Escuta em tempo real do estado da externa |

### O que isso significa para o Packbooster
- A **arquitetura de extensor do Packbooster casa com um conceito nativo** do sistema: o
  motor/app já sabe somar uma segunda fonte (`totalBatteryCap`) e exibir seu estado.
- **A pergunta-chave (a testar no hardware):** um extensor de terceiros consegue ser
  aceito como `DevicePartTypeExternalBattery` — ou o sistema só reconhece o range extender
  oficial da DJI (por bind/assinatura de componente), marcando um terceiro como
  `EbikeComponentIllegalStatus`?
- **Dois cenários de produto, conforme a resposta acima:**
  1. **Compatível "nativo"** (ideal): o Packbooster é enxergado como bateria externa e seu
     estado aparece no app. Exige descobrir como a externa oficial se identifica/parea no
     barramento (provável handshake de componente) — alvo de captura no bike real.
  2. **Fonte de energia transparente** (robusto e seguro): o Packbooster entrega energia
     pelo caminho elétrico sem se registrar como componente, evitando
     `EbikeComponentIllegalStatus`. O app não mostra a externa, mas a autonomia aumenta.
     É o fallback garantido enquanto o cenário 1 não é validado.

---

## 9-B. Ferramenta de diagnóstico / verificação de erros do BMS

**Viável — é leitura, não esbarra na assinatura de firmware.** O app carrega a lista
completa de falhas que o BMS reporta. Catálogo extraído:

| Falha | Categoria |
|---|---|
| Undervoltage / Cell Undervoltage | Tensão baixa |
| Voltage Too High / Cell Voltage Too High | Tensão alta |
| Discharge Overcurrent | Sobrecorrente de descarga |
| External Short Circuit | Curto-circuito externo |
| Imbalance | Desbalanceamento de célula |
| Temperature Too High / Too Low | Temperatura de célula |
| Charging Temperature Too High | Temperatura de carga |
| MOSFET Temperature Too High (carga / descarga) | Temperatura do MOSFET |
| Three-Terminal Fuse Temperature Too High | Fusível de 3 terminais (temp.) |
| Three-Terminal Fuse Voltage Too High | Fusível de 3 terminais (tensão) |
| Low Temperature Charging / Discharging Protection | Proteção por baixa temperatura |
| Temperature Sensor Error | Sensor NTC com defeito |

### Dois caminhos para a ferramenta
- **Caminho A — via BLE (como o app lê):** ler `EbikeBatteryInfo`, `EbikeAbnormalInfo`,
  `EbikeExtBatteryInfo` pelo protocolo. Não abre a bateria. Risco: leitura de detalhe de
  célula pode exigir o canal pareado/autenticado (seção 5) — confirmar por sniff BLE.
- **Caminho B — direto no BMS (recomendado p/ bancada):** ler os registradores de falha
  pela interface de serviço do pack (provável UART/I²C/SMBus no conector, ou SWD no IC do
  BMS). Diagnóstico **independente da DJI**, no domínio que a WF já domina com packs
  próprios. Caminho mais robusto para um produto de reparo.

### Firmware em reparo (resumo da seção 8-B)
Re-gravar firmware numa bateria DJI **só** pelo fluxo OTA oficial (assinado + bind de
conta/SN/MAC). Firmware não assinado pela DJI é rejeitado no device. A maioria dos reparos,
porém, é estado de proteção do BMS / célula / fusível — recuperável no nível do BMS, sem
tocar no firmware.

---

## 9-C. Plano de bancada (próximos passos no hardware)

Objetivo: decidir entre os cenários de produto acima com dados reais.

1. **Sniff BLE (bike + app oficial):**
   - Capturar o log HCI (Android: *Bluetooth HCI snoop log* nas opções de desenvolvedor).
   - Mapear: handshake de segurança (seção 5), mensagens `EbikeBatteryInfo` /
     `EbikeExtBatteryInfo` / `EbikeCyclingData`, e os CmdSet/CmdId reais do DUML (lacuna
     da seção 4).
   - Responder: quais leituras são abertas vs. exigem pareamento.
2. **Inspeção elétrica do conector da bateria (e do range extender oficial, se houver):**
   - Levantar pinagem; identificar linhas de potência vs. dados.
   - Com osciloscópio/analisador lógico: há barramento digital bateria↔motor? (CAN par
     diferencial? UART? SMBus/I²C?) — este é o protocolo que o Packbooster precisa falar
     para o cenário "compatível nativo".
3. **Identificar o IC do BMS** no pack (marcação do chip) → datasheet → mapa de
   registradores de falha para o Caminho B da ferramenta de diagnóstico.
4. **Teste de aceitação de componente:** conectar uma fonte/extensor de teste e observar
   se o app dispara `EbikeComponentIllegalStatus` ou aceita como `externalBattery`.

> Entregáveis desta fase: (a) tabela CmdSet/CmdId do DUML preenchida; (b) definição do
> barramento bateria↔motor; (c) decisão cenário 1 vs. 2 para o Packbooster; (d) mapa de
> registradores do BMS para a ferramenta de diagnóstico.

---

## 9. Metodologia e limites

- Análise **100% estática** do APK 1.4.3 (unzip + `strings` sobre DEX e `.so`; `libapp.so`
  é Flutter AOT, logo só nomes de símbolos/campos e logs de debug são legíveis).
- **Não** foram extraídos: CmdSet/CmdId numéricos do DUML, layout exato dos protobufs,
  nem qualquer chave (nenhuma chave privada deve estar no app — o ECDH é por sessão).
- Os valores de UUID, nomes de mensagem e campos são citados **verbatim** do binário.
- Nada aqui envolve burlar a segurança do motor; o foco é a camada elétrica/de dados da
  **bateria**, que é onde o Packbooster atua.

---

*Arquivo gerado a partir da análise do Avinox Ride 1.4.3. Atualize a seção 4 e 8.3 após a
captura BLE/elétrica no bike real.*
