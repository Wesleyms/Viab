# Tabela de Erros HMS — Sistema Avinox (DJI)

> Extraída por **descompilação do app** Avinox Ride 1.4.3 (`libapp.so`, Flutter/Dart AOT) com **blutter**.
> HMS = *Health Management System*, o catálogo de diagnóstico da DJI. Fonte: object pool do snapshot Dart 3.5.4.
> Material de interoperabilidade/reparo para o projeto Packbooster (WF Baterias de Lítio).

## 1. Estrutura dos códigos

Cada falha tem um código de 8 dígitos hex `0xFFFFFFFF`, com chaves `hms_<código>_reason` e `_suggestion`. Famílias por domínio:

| Prefixo | Domínio | Nº de códigos |
|---|---|---|
| `0x1609....` | **Bateria / BMS** | 47 |
| `0x2701....` | **Motor / unidade de tração** | 63 |
| `0x2703....` | Sistema / segurança | 42 |
| `0x2705....` | Periférico | 2 |

**Total: 154 códigos.** O texto de muitos erros (sobretudo família `1609`) é **gerado em runtime** (getter de localização `crm`/`drm`), cujo corpo o blutter não recupera (`size -0x1`) — por isso aparecem como _(gerado em runtime)_ na tabela. Os demais têm o motivo embarcado verbatim (abaixo, em chinês tradicional, o idioma inlined no pool).

## 2. Destaque: `0x27010083` = bateria secundária / extensor ("dual battery")

Família `2701` (motor/tração). Motivo gerado em runtime; **sugestão oficial embarcada (verbatim)**:

**EN:** "① Confirm the **dual battery** is compatible with Avinox. ② Disconnect the dual battery cable from the charging port, restart the bike, and switch to main battery power. Observe whether the error disappears: - Error disappears: Cross-test by replacing the dual battery power cable and dual battery separately to isolate the faulty component. - Error code changes: Troubleshoot according to the new error code."

**PT:** "① Confirme que a bateria secundária é compatível com o Avinox. ② Desconecte o cabo da bateria secundária da porta de carga, reinicie a bike e mude para a bateria principal. Observe se o erro some: - Erro some: faça teste cruzado trocando o cabo e a bateria secundária separadamente para isolar o componente com defeito. - O código muda: diagnostique pelo novo código."

Vizinhos que ancoram o domínio: `0x27010079` = *comunicação motor↔tela anormal* (電機與屛幕通信異常); `0x2701007a` = *comunicação motor↔bateria anormal* (電機與電池通信異常).

**Leitura p/ o Packbooster:** a DJI tem um código dedicado à bateria dupla/extensor, e o procedimento oficial assume que ela entra **pela porta de carga** e manda desconectá-la e voltar à principal — ou seja, o firmware trata a secundária como componente suspeito de primeira classe.

## 3. Tabela código → motivo (motivos embarcados, verbatim zh-TW)

> Pareamento confiável (chave adjacente ao valor no pool). Motivos _(gerado em runtime)_ não têm texto fixo. Para a redação oficial em inglês, veja o catálogo da seção 4.


### Família 0x1609 (47 códigos)

| Código | Motivo (verbatim) | Sugestão embarcada |
|---|---|---|
| `0x16090052` | _(gerado em runtime)_ | sim |
| `0x16090061` | _(gerado em runtime)_ | sim |
| `0x16090062` | _(gerado em runtime)_ | — |
| `0x16090063` | _(gerado em runtime)_ | — |
| `0x16090064` | _(gerado em runtime)_ | — |
| `0x16090065` | _(gerado em runtime)_ | sim |
| `0x16090066` | _(gerado em runtime)_ | sim |
| `0x16090067` | _(gerado em runtime)_ | — |
| `0x16090068` | _(gerado em runtime)_ | — |
| `0x16090069` | _(gerado em runtime)_ | — |
| `0x1609006b` | 自行車電池異常 | — |
| `0x1609006f` | 即將關機降溫 | — |
| `0x16090070` | _(gerado em runtime)_ | — |
| `0x16090072` | _(gerado em runtime)_ | sim |
| `0x16090073` | _(gerado em runtime)_ | sim |
| `0x16090075` | _(gerado em runtime)_ | sim |
| `0x16090076` | _(gerado em runtime)_ | — |
| `0x16090077` | _(gerado em runtime)_ | — |
| `0x16090078` | _(gerado em runtime)_ | — |
| `0x16090079` | _(gerado em runtime)_ | — |
| `0x1609007a` | _(gerado em runtime)_ | — |
| `0x16090080` | _(gerado em runtime)_ | — |
| `0x16090081` | _(gerado em runtime)_ | — |
| `0x16090082` | _(gerado em runtime)_ | — |
| `0x16090086` | 電池溫度過高 | sim |
| `0x16090090` | _(gerado em runtime)_ | — |
| `0x16090091` | _(gerado em runtime)_ | — |
| `0x16090093` | — | — |
| `0x16090094` | — | — |
| `0x16090095` | _(gerado em runtime)_ | — |
| `0x16090096` | _(gerado em runtime)_ | — |
| `0x16090097` | _(gerado em runtime)_ | — |
| `0x1609009b` | _(gerado em runtime)_ | — |
| `0x1609009c` | 自行車電池溫度過高 | — |
| `0x1609009d` | — | — |
| `0x1609009f` | _(gerado em runtime)_ | — |
| `0x160900a4` | _(gerado em runtime)_ | — |
| `0x160900a7` | _(gerado em runtime)_ | — |
| `0x160900a8` | _(gerado em runtime)_ | — |
| `0x160900a9` | _(gerado em runtime)_ | — |
| `0x160900ab` | _(gerado em runtime)_ | sim |
| `0x160900ac` | _(gerado em runtime)_ | — |
| `0x160900bf` | 自行車電池循環次數高 | sim |
| `0x160900e1` | — | — |
| `0x160900e2` | _(gerado em runtime)_ | — |
| `0x160900e3` | _(gerado em runtime)_ | — |
| `0x160900e4` | 電池三端保險欠壓 | — |

### Família 0x2701 (63 códigos)

| Código | Motivo (verbatim) | Sugestão embarcada |
|---|---|---|
| `0x27010001` | 電機初嬯化異常 | sim |
| `0x27010002` | 電機 A 相高邊過流故障 | — |
| `0x27010003` | 電機 A 相低邊過流故障 | — |
| `0x27010004` | 電機 B 相高邊過流故障 | — |
| `0x27010005` | 電機 B 相低邊過流故障 | — |
| `0x27010006` | 電機 C 相高邊過流故障 | — |
| `0x27010007` | 電機 C 相低邊過流故障 | — |
| `0x27010008` | 電機 A 相高邊 MOS 故障 | — |
| `0x27010009` | 電機 A 相低邊 MOS 故障 | — |
| `0x2701000a` | 電機 B 相高邊 MOS 故障 | — |
| `0x2701000b` | 電機 B 相低邊 MOS 故障 | — |
| `0x2701000c` | 電機 C 相高邊 MOS 故障 | — |
| `0x2701000d` | 電機 C 相低邊 MOS 故障 | — |
| `0x2701000e` | VCP 與 VGLS 驅動欠壓故障 | — |
| `0x2701000f` | VM 與 VDR 供電欠壓故障 | — |
| `0x27010010` | 電機電流傳感器標定異常 | — |
| `0x27010015` | 電機繞組溫度過高 | sim |
| `0x27010016` | 電機 MOS 溫度過高 | — |
| `0x2701001f` | 電機霍爾信號未標定 | — |
| `0x27010020` | 霍爾標定電機堵轉 | — |
| `0x27010021` | 霍爾標定 HA 數據恆零 | — |
| `0x27010022` | 霍爾標定 HA 幅值超標 | — |
| `0x27010023` | 霍爾標定 HA 偏置超標 | — |
| `0x27010024` | 霍爾標定 HB 數據恆零 | — |
| `0x27010025` | 霍爾標定 HB 幅值超標 | — |
| `0x27010026` | 霍爾標定 HB 偏置超標 | — |
| `0x27010027` | 電機電氣角度未標定 | — |
| `0x27010028` | 電機電角度標定異常 | — |
| `0x27010033` | 電機霍爾 HA 溢出最小值 | — |
| `0x27010034` | 電機霍爾 HA 溢出最大值 | — |
| `0x27010035` | 電機霍爾 HB 溢出最小值 | — |
| `0x27010036` | 電機霍爾 HB 溢出最大值 | — |
| `0x2701003d` | 電機異常 | — |
| `0x2701003e` | 電機母綫過壓 | sim |
| `0x2701003f` | 電機母綫欠壓 | sim |
| `0x27010047` | — | — |
| `0x2701004a` | — | — |
| `0x27010051` | 踏頻霍爾 HA 溢出最小值 | — |
| `0x27010052` | 踏頻霍爾 HA 溢出最大值 | — |
| `0x27010053` | 踏頻霍爾 HB 溢出最小值 | — |
| `0x27010054` | 踏頻霍爾 HB 溢出最大值 | — |
| `0x2701005b` | 扭矩傳感器超限故障 | — |
| `0x2701005c` | 扭矩傳感器信號丢失 | — |
| `0x2701005d` | 扭矩傳感器零點異常 | — |
| `0x27010066` | 扭矩傳感器及助力參數未標定 | — |
| `0x27010067` | 踏頻霍爾綫性化未標定 | — |
| `0x27010068` | — | — |
| `0x2701006f` | 車速傳感器無信號 | sim |
| `0x27010070` | — | — |
| `0x27010079` | 電機與屛幕通信異常 | sim |
| `0x2701007a` | 電機與電池通信異常 | — |
| `0x27010083` | _(gerado em runtime)_ | sim |
| `0x27010085` | — | — |
| `0x27010086` | — | — |
| `0x27010089` | — | — |
| `0x2701008a` | 自行車電量過低(0%) | — |
| `0x27010097` | 電機繞組溫度過高過高 | — |
| `0x27010098` | — | — |
| `0x2701009a` | 自行車電量過低(5%) | — |
| `0x270100b5` | — | — |
| `0x270100b6` | 變速估算異常 | sim |
| `0x270100b7` | 自行車電量過低(10%) | — |
| `0x270100b8` | 電機供電電壓異常 | sim |

### Família 0x2703 (42 códigos)

| Código | Motivo (verbatim) | Sugestão embarcada |
|---|---|---|
| `0x27030001` | IMU傳感器或氣壓計溫度過高 | sim |
| `0x27030002` | 車屛供電電壓過低 | sim |
| `0x27030003` | 屛幕與電機斷開通訊 | — |
| `0x27030004` | 屛幕與電機通信質量差 | — |
| `0x27030005` | 自行車屛幕異常 | — |
| `0x27030006` | 屛幕傳感器初嬯化異常 | sim |
| `0x27030007` | 屛幕初嬯化異常 | — |
| `0x27030008` | 屛幕獲取出廠參數異常 | — |
| `0x27030009` | 屛幕 EMMC 異常 | — |
| `0x2703000a` | 無綫指撥斷開連接 | sim |
| `0x2703000b` | — | — |
| `0x2703000c` | 姿態傳感器溫度異常 | — |
| `0x2703000d` | IMU異常 | — |
| `0x2703000e` | 自行車SIM卡異常 | — |
| `0x2703000f` | 自行車 SIM 卡異常 | sim |
| `0x27030010` | GNSS 數據獲取失敗 | — |
| `0x27030011` | Type-C 口溫度過高 | sim |
| `0x27030012` | Type-C 口過流 | sim |
| `0x27030013` | Type-C 口過壓 | — |
| `0x27030014` | 自行車 Type-C 口進水 | — |
| `0x27030015` | Type-C 口硬件異常 | — |
| `0x27030016` | 屛幕讀取 IC 數據異常 | — |
| `0x27030017` | 觸摸傳感器數據獲取異常 | — |
| `0x27030018` | 光感傳感器數據獲取異常 | sim |
| `0x27030019` | 指南針數據獲取失敗 | — |
| `0x2703001a` | 指南針待校準 | sim |
| `0x2703001b` | 氣壓計數據獲取失敗 | — |
| `0x2703001c` | 高度計異常 | — |
| `0x2703001d` | 屛幕電池溫度過低 | — |
| `0x2703001e` | 屛幕電池無輸出及無法充電 | — |
| `0x2703001f` | 嘗試給屛幕電池充電失敗 | — |
| `0x27030020` | 𦢀壓計異常 | sim |
| `0x27030021` | 非自行車安全電池 | — |
| `0x27030022` | 非安全電機 | — |
| `0x27030023` | 屛幕安全參數異常 | — |
| `0x27030025` | — | sim |
| `0x27030026` | 屛幕電池溫度過高 | — |
| `0x27030027` | — | sim |
| `0x27030028` | 電量過低 | sim |
| `0x27030029` | — | — |
| `0x2703002a` | — | — |
| `0x27030030` | 檢測到非法部件： | sim |

### Família 0x2705 (2 códigos)

| Código | Motivo (verbatim) | Sugestão embarcada |
|---|---|---|
| `0x27050001` | 無綫指撥電量過低(10%) | sim |
| `0x27050003` | — | — |


## 4. Catálogo de textos (inglês oficial, verbatim)

Todos os **nomes de falha** (reasons) embarcados no app, em inglês:

- As you bring paired mobile device close to bike, power on bike to automatically unlock bike Go to Settings > Bike Protection to disable Mobile Key Unlock
- Attitude Sensor Temperature Error
- Barometric Altimeter Error
- Battery level 
- Bike Battery Dead (0%)
- Bike Battery Low (10%)
- Bike Battery Low (5%)
- Bike Control Display Error
- Bike Control Display Factory Parameter Retrieval Error
- Bike Control Display IC Data Reading Error
- Bike Control Display Initialization Error
- Bike Control Display Safety Parameter Error
- Bike Control Display Sensor Initialization Error
- Bike SIM Card Error
- Cadence Hall HA Signal Below Minimum Threshold
- Cadence Hall HA Signal Exceeds Maximum Threshold
- Cadence Hall HB Signal Below Minimum Threshold
- Cadence Hall HB Signal Exceeds Maximum Threshold
- Cadence Hall Sensor Linearization Not Calibrated
- Cellular data disabled. Go to Settings > 
- Communication Error Between Motor and Battery
- Communication Error Between Motor and Bike Control Display
- Communication Lost Between Bike Control Display and Motor
- Compass Not Calibrated
- Critically Low Battery
- Current app will soon no longer be available. Download Avinox Ride app for better user experience\r Allow us to migrate your account and transfer related data to Avinox Ride app, so that your login account and password remain the same\r You have
- Currently paired device does not support navigation
- Drahtloser Controller links
- Drahtloser Controller rechts
- Durch Anpassen der Reaktionsfähigkeit der Motor-Assistenz während der Fahrt kannst du dein Fahrerlebnis individuell anpassen
- EMMC Error on Bike Control Display
- Eine größere Motor-Assistenz erleichtert das Fahren
- Enable Password Authentication, Locate With Apple Find My, Mobile Key Unlock, and Abnormal Movement Alerts
- Est. Charging Time 
- Extreme Attitude Protection
- Failed to Charge Bike Control Display Battery
- Gear 
- Gear Shifting Estimation Error
- IMU Error
- IMU Sensor or Barometer Temperature Too High
- Kontrolliert das Ansprechverhalten der Motor-Assistenz beim Losfahren
- Large Voltage Difference Between 
- Light Sensor Data Retrieval Error
- Motor Bus Undervoltage
- Motor Bus Voltage Too High
- Motor Error
- Motor Hall HB Signal Exceeds Maximum Threshold
- Motor Power Supply Voltage Error
- Motor gesperrt. Falsche Fahrradausrichtung. Bring es in die richtige Position
- Motor-Assistenz
- Motor-Drehmoment (N·m)
- Motortemperatur
- No Output on Bike Control Display Battery and Unable to Charge
- No Signal From Speed Sensor
- Non-Official Bike Battery
- Non-Official Motor
- Poor Communication Between Bike Screen Display and Motor
- Power Supply Voltage of Bike Control Display Too Low
- Remaining Battery: 
- SIM Card Error
- Screen Battery Overheated
- Screen Battery Temperature Too Low
- Sensoren
- Tap Settings > General > Calibration on bike control display to calibrate
- This code applies exclusively to bikes in the German equipped with Control Display-powered lights.Per German regulatory requirements, when the remaining Battery level is insufficient to power the lights continuously for 2 hours at rated output, the system automatically cuts off Drive Unit assistance, prioritizing remaining Battery capacity for uninterrupted lighting. Charge the bike promptly to clear this warning.
- Three-Terminal Fuse Overcurrent in 
- Tire Pressure Gauge Error
- Torque Sensor Out-of-Range Error
- Torque Sensor Signal Lost
- Torque Sensor Zero Offset Error
- Torque Sensor and Parameters Not Calibrated
- Touch Sensor Data Retrieval Error
- Type-C Port Hardware Error
- Type-C Port Overcurrent
- Type-C Port Temperature Too High
- Type-C Port Voltage Too High
- Wireless Controller Battery Low (10%)
- Wireless Controller Disconnected

### Sugestões de reparo (verbatim)

**S1.** ① Restart the bike and check if the fault clears. ② Replace the Drive Unit and verify if the fault clears. ③ Replace the Battery and confirm if the fault is resolved. ④ If unresolved, contact Avinox Technical Support.

**S2.** ① Restart the bike and check if the fault clears. ② Inspect connectors on both ends of the Y Charging Socket, the Battery power port, and the Drive Unit Y Charging Socket port for dust, dirt, or water ingress/corrosion. Clean with a dry cloth, reconnect cables, and rule out poor contact.*Note: If water ingress or corrosion is found, replace components on both sides of the connection. ③ Replace the Y Charging Socket to rule out cable fault. ④ Replace the Drive Unit for verification. ⑤ Replace the Battery and verify if the fault is resolved. ⑥ If unresolved, contact Avinox Technical Support.

**S3.** Check if rear wheel hub axle is loose and if original brake pads are used. Contact after-sales support or your local dealer if issue persists

**S4.** ① Inspect rear thru-axle: ensure it is installed to the specified torque of 10 N·m. ② Inspect brake disc: ensure an original brake disc is used. ③ Inspect connectors on both ends of the Speed Sensor Cable and the Speed Sensor Cable port on the Drive Unit for dust, dirt, or water ingress/corrosion. Clean connectors with a clean, dry cloth, and reconnect cables to rule out poor contact.*Note: If water ingress or corrosion is found, components on both sides of the connection must be replaced. ④ Replace the Speed Sensor Cable to rule out a cable fault. ⑤ If the error persists, replace the Drive Unit for verification. ⑥ If unresolved, contact Avinox Technical Support.

**S5.** ① Firmware update and reboot: Use the Avinox Ride APP to update the bike firmware to the latest version, then reboot the bike. ② Inspect ports and connectors: Ensure the Drive Unit To Display Cable connectors on both ends, the Drive Unit To Display Cable port on the Control Display, and the Drive Unit To Display Cable port on the Drive Unit are free of dust, dirt, or signs of water ingress/corrosion. Gently clean the connectors with a clean, dry cloth to ensure good contact; reconnect the cables to rule out poor connections.Note: If water ingress or corrosion is found, the components on both sides of the connection must be replaced. ③ Replace the Drive Unit To Display Cable to rule out a cable fault. ④ Replace the Control Display and confirm whether the fault is resolved. ⑤ Replace the Drive Unit and confirm whether the fault is resolved. ⑥ Contact support: If the issue persists, contact Avinox Technical Support for further assistance.

**S6.** ① Confirm the dual battery is compatible with Avinox. ② Disconnect the dual battery cable from the charging port, restart the bike, and switch to main battery power. Observe whether the error disappears:  - Error disappears: Cross-test by replacing the dual battery power cable and dual battery separately to isolate the faulty component.  - Error code changes: Troubleshoot according to the new error code.

**S7.** 1. Check speed sensor connection and make sure selected cassette size is correct on app\r 2. Use original brake pads and make sure rear wheel hub axle is secure

**S8.** ① Open Avinox Ride APP and reset the correct cassette model. ② Ensure the rear thru-axle is installed to the specified torque of 10 N·m. ③ Ensure an original brake disc is being used. ④ Inspect connectors on both ends of the Speed Sensor Cable and the Speed Sensor Cable port on the Drive Unit for dust, dirt, or water ingress/corrosion. Clean connectors with a clean, dry cloth and reconnect to rule out poor contact.*Note: If water ingress or corrosion is found, components on both sides of the connection must be replaced. ⑤ Replace the Speed Sensor Cable to rule out a cable fault. ⑥ If the error persists, replace the Drive Unit for verification. ⑦ If the issue remains, contact Avinox Technical Support.

**S9.** ① Restart the bike and check if the fault clears. ② Inspect connectors on both ends of the Drive Unit To Display Cable, the port on the Control Display, and the port on the Drive Unit for dust, dirt, or water ingress/corrosion. Clean connectors with a dry cloth, reconnect cables to rule out poor contact.*Note: If water ingress or corrosion is found, replace components on both sides of the connection. ③ Replace the Drive Unit To Display Cable to rule out a cable fault. ④ Replace the Control Display and verify if the fault clears. ⑤ Replace the Drive Unit and confirm if the fault is resolved. ⑥ If unresolved, contact Avinox Technical Support.

**S10.** ① Power off the bike, let it sit in an environment between 10°C and 40°C, then restart and verify if the fault clears. ② Replace the Control Display. ③ If the issue persists, contact Avinox Technical Support.

**S11.** 1. Inspect the Control Display connectors: Ensure the Drive Unit To Display Cable connector and the Control Display\'s port are free of dust, dirt, or signs of water ingress/corrosion. Gently clean the connectors with a clean, dry cloth to ensure good contact, and reconnect the cables to rule out poor connections. *Note: If signs of water ingress or corrosion are found, the components on both sides of the connection must be replaced. 2. Plug in the charger and charge: Connect the charger and begin charging. Observe whether the system powers on normally. If it does, first replace the Y Charging Socket and observe whether normal operation is restored; if the error continues to occur frequently after replacement, replace the Battery. If the system does not power on normally, proceed to Step 3. 3. Inspect the Drive Unit connectors: Ensure the Drive Unit To Display Cable connector, the Y Charging Socket connector, and the Drive Unit\'s Drive Unit To Display Cable port and Y Charging Socket port are free of dust, dirt, or signs of water ingress/corrosion. Gently clean the connectors with a clean, dry cloth to ensure good contact, and reconnect the cables to rule out poor connections. *Note: If signs of water ingress or corrosion are found, the components on both sides of the connection must be replaced. 4. Try replacing the Drive Unit To Display Cable. 5. Try replacing the Control Display. 6. If the error continues to occur frequently, replace the Drive Unit. 7. If the issue persists, contact Avinox Technical Support for further assistance.

**S12.** ① Use the Avinox Ride APP to update the bike firmware to the latest version, then reboot the bike. ② Replace the Control Display and confirm whether the fault is resolved. ③ If the issue persists, contact Avinox Technical Support for further assistance.

**S13.** ① Update bike firmware to the latest version via Avinox Ride APP and reboot the bike. ② Press the Wireless Controller button and observe the LED indicator. Green indicates normal battery level; red flashing or LED remains off — replace battery (CR1620). ③ Press and hold the Wireless Controller up/down buttons for about 5 seconds until the LED flashes rapidly to enter unpairing state. Cancel the original pairing on the Control Display, re-pair the Wireless Controller, and verify if the fault clears. ④ Press and hold the Control Display power button for about 20 seconds to force-restart the Bluetooth module. Re-pair the Wireless Controller after reboot and verify if the fault clears. ⑤ Replace with a new Wireless Controller, re-pair, and verify if the fault clears. ⑥ If all above steps are ineffective, Replace with a new Control Display, re-pair the Wireless Controllers, and verify if the fault clears.（Both Wireless Controllers disconnected） ⑦ If unresolved, contact Avinox Technical Support.

**S14.** ① Check temperature: Power off, let the bike sit in a 10°C–40°C environment, then restart and verify if the fault clears. ② Inspect the Control Display PD port for water ingress or corrosion. If moisture is visible, power off, gently absorb visible moisture with a dry towel or cotton swab, place the bike in a well-ventilated area until fully dry, then restart and verify if the fault clears. ③ Replace the Control Display and verify if the fault clears. ④ If unresolved, contact Avinox Technical Support.

**S15.** ① Inspect the Control Display PD port for water ingress or corrosion. If water is visible, Power off the bike, gently absorb moisture from the PD port with a dry towel or cotton swab, and place the bike in a well-ventilated area until internal moisture has fully evaporated. Restart and check if the fault clears. ② Check device compatibility: Use other known-good charging cables or devices to test the PD port and confirm whether it can supply power normally. ③ Replace the Control Display and verify if the fault clears. ④ If the issue persists, contact Avinox Technical Support.

**S16.** ① Check Control Display surface for dust, dirt, or debris and clean if necessary. ② Update bike firmware to the latest version via Avinox Ride APP, then restart the bike. ③ Replace the Control Display and verify if the fault is resolved. ④ If unresolved, contact Avinox Technical Support.

**S17.** ① Update bike firmware to the latest version via Avinox Ride APP. Move the bike away from strong magnetic sources (e.g., induction stoves, strong magnets, wireless chargers, large metal structures), restart the bike, and verify if the fault clears. ② On the Control Display, go to Settings → General → Calibration → Compass Calibration. Follow the prompts to recalibrate the compass and verify if the fault clears. ③ If the above steps are ineffective, replace the Control Display and verify if the fault clears. ④ If unresolved, contact Avinox Technical Support.

**S18.** Use bike at temperatures above 0° C

**S19.** Check connection

**S20.** Use official bike battery

**S21.** Use official motor

**S22.** Use bike at temperatures below 60° C

**S23.** ① System detected abnormally high resultant acceleration followed by a fallen position, indicating a possible collision or crash. ② Inspect frame, fork, and handlebar for deformation or damage. ③ Check Drive unit, Battery, Control Display, and harness connectors for looseness or damage. ④ Inspect wheels, brakes, and drivetrain for proper function. ⑤ After confirming all components are intact, please test ride to verify. ⑥ If the issue remains, contact Avinox Technical Support.

**S24.** Charge promptly

**S25.** Contact previous owner or after-sales service for assistance

**S26.** ① System detected components flagged as stolen. Contact Avinox Technical Support to verify the status of affected components. ② If the bike was recovered after theft and the customer previously registered the theft and locked the bike via the App, initiate a recovery operation through the App to remove the stolen lock status and restore normal use.

**S27.** Replace battery of wireless controller

**S28.** Check verification code on bike control display and pair

**S29.** 1. Download GPS file in another app\r 2. Select GPS file, then tap open or share to other apps\r 3. Select Avinox Ride app to open file\r 4. In Avinox Ride app, select Save or Save & Send for navigation

**S30.** 4. In Avinox Ride app, select Save or Save & Send for navigation

**S31.** 1. Download GPS file in another app

**S32.** 3. Select Avinox Ride app to open file

**S33.** 2. Select GPS file, then tap open or share to other apps

**S34.** Update to v1.2.1, then follow info to download new app. Contact service for help

**S35.** Open control center and enable Bluetooth

**S36.** Contact Us

**S37.** 1. Check Bluetooth on last paired mobile device, and make sure device 

**S38.** Charge at up to 

**S39.** Update-Datei wird heruntergeladen ...

**S40.** Update verfügbar

---

## 5. Confirmação em campo (relatos da comunidade)

> Cruzamento dos códigos extraídos do firmware com relatos públicos (emtbforums, AvinoxLab).
> AvinoxLab é um projeto independente (dono de Orbea Wild LT); os textos abaixo são relatos de donos, **não** documentação oficial DJI. Avinox **não publica** tabela de erros.

| Código | Status público | O que a comunidade relata | Nosso achado (firmware) |
|---|---|---|---|
| `0x160900ab` | **Confirmado em campo** | "Main battery communication error" (Crítico). Surge com **bateria externa de terceiros em paralelo**, quando a principal chega a **70–80%**; motor desliga; **some ao desconectar o extensor**. Fix oficioso: "remova o range extender de terceiros". | Família 1609 (bateria), `reason` dinâmico; `suggestion` = bloco do **cabo‑Y** (compartilhado com `ac`). |
| `0x160900a4` | **Não decodificado publicamente** | — (ninguém no fórum listou) | **Achado nosso.** Sugestão embarcada: *"Remova as ligações externas e tente reiniciar para recuperar"*. É o erro que apareceu no display do Wesley. |
| `0x160900ac` | **Não decodificado publicamente** | — | **Achado nosso.** `reason` dinâmico (closures `Wqm`/`Xqm`); `suggestion` = troubleshooting do **cabo de força tipo‑Y**: atualizar firmware, teste cruzado do carregador, checar conectores das 2 pontas do cabo‑Y / porta de alimentação da bateria / lado da unidade de assistência (poeira, sujeira, corrosão por água), trocar cabo‑Y, unidade de assistência, bateria. |
| `0x27030021` | **Confirmado em campo** | "Non-official bike battery / Illegal component detected" (Crítico). **Component binding anti-furto**: sistema não aceita bateria/display e corta assistência, mesmo com peças originais, até re-vincular no app. Fix do suporte: perfil → **"Mark devices as lost"** → Retrieve→Lost→Bind, por componente, e reiniciar. | Família 2703 (sistema/segurança); alinha com `EbikeSecurityCtrl` / `BIKE_BLE_KEY` da descompilação. |
| `0x2701007a` | **Confirmado em campo** | "Motor error", reportado **junto com `0x27030021`**. | Já tínhamos: *comunicação motor↔bateria anormal* (電機與電池通信異常). O motor falha **em resposta** ao fault de bateria/componente. |
| `0x2701006f` | Confirmado em campo | "No signal from speed sensor — motor power restricted" (sensor de velocidade). | Família 2701, sensor de roda. |

### Fatos novos relevantes para o Packbooster

- **Existe bateria dupla OFICIAL Avinox**, habilitada a partir do firmware **`v01.03.01.10`** (abr/2026). O firmware distingue a oficial (reconhecida via binding/comunicação) da de terceiros (só potência) — e é o cluster `1609`/`2703` que faz essa distinção.
- O gatilho **70–80% SoC** é a assinatura do `0x160900ab`: ponto onde a redistribuição de corrente entre os packs em paralelo é máxima.
- Camada dupla de defesa: **elétrica/comunicação** (`1609`) **+ vínculo criptográfico por componente** (`2703` / binding anti-furto). "Simular uma bateria real" teria que respeitar as duas.

### Linha do tempo de firmware (AvinoxLab)
`01.03.03.50` (Nov/26, atual) · `01.03.02.29` (Out/26) · `01.03.02.21` (Jul/26) · `01.03.02.16` (Jun/26) · **`01.03.01.10` (Abr/26 — libera dupla bateria oficial)** · `00.14.01.03` (Dez/25) · `00.13.04.01` (Out/25) · `00.12.05.07` (Jul/25) · `00.11.03.04` / `00.10.16.06` (Mai/25) · `00.09.09.07` (Fev/25) · `00.09.09.02` (Dez/24) · `00.08.03.06` (Nov/24) · `00.08.03.05` (Out/24) · `00.07.04.04` (Set/24).

> Fontes: AvinoxLab — Avinox Error Codes & Fixes (avinoxlab.cc/error-codes); emtbforums — thread 0x160900ab com bateria externa em paralelo (thread 47404).
