# 🔍 ESP32 C3 Modbus RTU Scanner & Diagnostics Tool

Een geavanceerde, interactieve Modbus RTU master implementatie voor ESP32 C3 microcontrollers met visuele status feedback via WS2812 LED en uitgebreide auto-detectie mogelijkheden.

## ✨ Functies

### 🔧 **Automatische Device Detectie**
- **Intelligente Auto-detectie**: Automatisch detecteren van Modbus apparaten met optimale instellingen
- **Baud Rate Detectie**: Test 5 verschillende baud rates (1200-19200 bps)
- **Serial Configuratie Detectie**: Automatische detectie van parity, data bits en stop bits
- **Multi-fase Scanning**: Gestructureerde aanpak voor maximale compatibiliteit

### 📡 **Uitgebreide Modbus Communicatie**
- **Volledige Function Code Support**:
  - 📊 Holding Registers (Read/Write)
  - 📈 Input Registers (Read)
  - 🔗 Coils (Read/Write)
  - 🔌 Discrete Inputs (Read)
- **Slave ID Scanning**: Scan alle mogelijke Slave IDs (1-247)
- **Realtime Register Monitoring**: Live uitlezen van register waarden
- **Error Diagnostics**: Gedetailleerde foutmeldingen met oplossingsrichtingen

### 🎨 **Visuele Status Indicatoren (WS2812 LED)**
- 🔵 **Blauw**: System Ready
- 🟣 **Paars (pulse)**: Scanning for devices
- 🔄 **Cyaan (pulse)**: Connecting/Reading
- ✅ **Groen**: Communication success
- 🔴 **Rood (blink)**: Communication error
- 🟠 **Oranje**: Warning/timeout
- 🟡 **Geel (pulse)**: Writing data

### 🖥️ **Interactief Menu Systeem**
1. **Auto-detect device** (Aanbevolen) - Volledige automatische detectie
2. **Manual device scan** - Scan alle Slave IDs handmatig
3. **Test specific slave ID** - Test individuele apparaten
4. **Sweep baud rates and serial formats** - Ruwe responses testen
5. **Read specific registers** - Targeted register reading
6. **TEC QRS11 Heat Pump analysis** - Dedicated warmtepomp diagnostics 🔥
7. **Show current configuration** - Systeemstatus weergave
8. **Change settings** - Runtime configuratie aanpassing
9. **Help/Troubleshooting** - Uitgebreide troubleshooting gids

### 🏠 **TEC QRS11 Heat Pump Ondersteuning**
- **Automatische herkenning** van TEC warmtepompen tijdens auto-detectie
- **Dedicated TEC analyse mode** (Menu optie 6) met:
  - Automatische 8E2 configuratie (8 data, Even parity, 2 stop bits)
  - Real-time temperatuur monitoring (Inlet/Outlet/Ambient/Suction/Discharge)
  - Druk sensoren (Low/High pressure side)
  - Systeem status (Heating/Cooling/Defrost/Standby/DHW/etc.)
  - Alarm status monitoring (AL01-AL19)
  - Compressor frequency en pump PWM waarden
  - DHW (Domestic Hot Water) configuratie parameters
- **Intelligente detectie** met confidence scoring
- **Veilige monitoring** - alleen read-only operaties

## 🔌 Hardware Specificaties

### **ESP32 C3 Pin Configuratie**
```
GPIO 10  → WS2812 LED Data Pin
GPIO 20  → Modbus RX Pin
GPIO 21  → Modbus TX Pin
GPIO 2   → Voorbeeld DE/RE-pin (optioneel; standaard uitgeschakeld)
GND      → Common Ground
3.3V/5V  → Power Supply
```

### **Ondersteunde Boards**
- ✅ Adafruit QT Py ESP32-C3
- ✅ Andere ESP32 C3 development boards
- 🔧 Aanpasbare pin configuratie

## 📋 Technische Specificaties

| **Feature** | **Specificatie** |
|-------------|------------------|
| **Platform** | ESP32 C3 (Adafruit QT Py) |
| **Framework** | Arduino |
| **Modbus Library** | ModbusMaster v2.0.1 |
| **LED Library** | FastLED v3.6.0 |
| **Modbus Baud Rates** | 1200, 2400, 4800, 9600, 19200 |
| **Serial Formats** | 8N1, 8E1, 8E2 (TEC), 8O1, 8N2, 7E1, 7O1 |
| **Slave ID Range** | 1-247 |
| **Monitor Speed** | 115200 bps |
| **TEC QRS11 Support** | ✅ Dedicated heat pump analysis |

## 🚀 Installatie & Setup

### **1. PlatformIO Projectstructuur**
```
Modbus-Scanner/
├── src/
│   └── main.cpp           # Hoofdprogramma
├── include/              # Header bestanden
├── lib/                  # Project libraries
├── platformio.ini        # Project configuratie
└── README.md             # Deze documentatie
```

### **2. Dependencies**
Het project gebruikt de volgende libraries (automatisch geïnstalleerd):
```ini
lib_deps = 
    4-20ma/ModbusMaster@^2.0.1    # Modbus RTU communicatie
    fastled/FastLED@^3.6.0        # WS2812 LED controle
```

### **3. Compileren & Uploaden**
```bash
# Project bouwen
platformio run

# Upload naar ESP32
platformio run --target upload

# Monitor serial output
platformio device monitor
```

## 🔧 Configuratie

### **Hardware Aanpassingen**
Pas de volgende defines aan in `main.cpp` voor jouw hardware setup:

```cpp
// WS2812 LED configuratie
#define LED_PIN 10        // GPIO pin voor WS2812
#define NUM_LEDS 1        // Aantal LEDs

// Modbus RTU configuratie
#define MODBUS_RX_PIN 20  // RX pin
#define MODBUS_TX_PIN 21  // TX pin
#define MODBUS_DE_PIN 2   // DE/RE pin (of -1 indien niet gebruikt)
#define MODBUS_BAUD 9600  // Default baud rate

// Default slave configuratie
#define SLAVE_ID 1        // Default slave ID
```

### **RS485 Configuratie**
Voor RS485 communicatie:
- Verbind **DE/RE pin** (GPIO 2) met de RS485 transceiver
- Gebruik **120Ω terminatie resistors** aan beide uiteinden van de bus
- Zorg voor correcte **A/B polariteit**

## 📖 Gebruikshandleiding

### **Quick Start Guide**

1. **Power On**: ESP32 start met blauwe LED (ready)
2. **Open Serial Monitor**: 115200 baud
3. **Selecteer Optie 0**: "Raw Modbus response diagnostic"
4. **Voer de communicatie-instellingen en een leesverzoek in** en bekijk de TX- en RX-bytes

### Ruwe Modbus-diagnose voor de QAW

Kies menuoptie **0** om een eenmalig read-only verzoek te versturen en alle ontvangen bytes in hex te tonen, ook bij een ongeldige CRC of een onvolledig antwoord. De test wacht twee seconden en toont maximaal 256 bytes. De CRC-controle geldt voor de volledige capture; echo of meerdere frames kunnen die controle beïnvloeden.

Voer achtereenvolgens de baudrate, het seriële formaat, de slave-ID, de leesfunctie (1-4), het startadres op de draad en het aantal registers of bits in. Gebruik de instellingen en adressering uit de documentatie van de QAW; het weergegeven registeradres kan afwijken van het adres op de draad. De bestaande QRS11-analyse bij optie 6 is niet bedoeld als QAW-registerkaart.

Open de seriële monitor op 115200 baud en kies een regelafsluiting met newline. Vergelijk `TX` en `RX`: sommige RS485-adapters echoën het verzoek en ander busverkeer kan ook zichtbaar zijn. Ontvangen bytes bewijzen dus niet vanzelf dat de warmtepomp heeft geantwoord. Geen bytes betekent dat er binnen de wachttijd niets is ontvangen, niet noodzakelijk dat de warmtepomp defect is.

Controleer bij geen antwoord de voeding, RX/TX, RS485 A/B, gemeenschappelijke massa, slave-ID en seriële instellingen. In de firmware staat `MODBUS_DE_PIN` op `-1`: dat werkt alleen met een adapter die de zendrichting automatisch regelt of op een andere manier correct wordt aangestuurd. Heeft de adapter een externe DE/RE-aansturing nodig, sluit die dan aan en stel de juiste GPIO in. Gebruik geen twee Modbus-masters tegelijkertijd op dezelfde bus.

### Automatisch communicatie-instellingen testen

Menuoptie **4** test eenmalig 30 combinaties: 1200, 2400, 4800, 9600 en 19200 baud, telkens met 8N1, 8N2, 8E1, 8E2, 8O1 en 8O2. De eerste poging gebruikt de opgegeven QAW-instelling: **9600 baud, 8N2, slave-ID 2**.

Elke poging leest één holding register op testadres 0 met functie 3. De scanner toont de verzonden en ontvangen bytes, ook als het antwoord onvolledig is of de CRC niet klopt. Na twee seconden luisteren volgt de ingestelde extra pauze van 100 tot 60000 ms. Met `x` en Enter kun je de scan stoppen. De scan gaat ook na ontvangen bytes door; noteer de combinatie waarbij een mogelijke reactie verschijnt.

Niet elk apparaat geeft een foutmelding voor een onbekend register of een niet-ondersteund verzoek. Geen antwoord bewijst daarom niet dat de baudrate verkeerd is. Bij verkeerde seriële instellingen kan de UART bytes ook missen voordat de software ze ziet. Controleer de bekabeling en aansturing en probeer met optie 0 een adres en functie uit de QAW-documentatie. Echo en ander busverkeer kunnen op een antwoord lijken.

### **TEC QRS11 Heat Pump Quick Start**

1. **Selecteer Optie 6**: "TEC QRS11 Heat Pump analysis"
2. **Voer Slave ID in**: Meestal 1 of 2
3. **Automatische configuratie**: Scanner stelt automatisch 8E2 in
4. **Bekijk live data**: Temperaturen, druk, alarms, systeem status

**TEC Specifieke Waarden:**
```
🌡️  B1 Inlet: 45.2°C     📊 Low Pressure: 2.3 bar
🌡️  B2 Outlet: 48.7°C    📊 High Pressure: 18.5 bar
🌡️  T2 Ambient: 12.4°C   ⚡ Compressor: 45 Hz
🎯 Unit State: Heating    🟡 Y3 Pump PWM: 87.5%
```

### **Auto-Detectie Proces**
```
Phase 1: Quick ID scan (IDs 1-10)
Phase 2: Baud rate detection
Phase 3: Serial configuration detection
Phase 4: Device information gathering
```

### **Handmatige Configuratie**
```
Menu Option 8: Change Settings
→ Baud Rate: 9600, 19200...
→ Slave ID: 1-247
→ Runtime configuratie (niet permanent)
```

## 🔍 Troubleshooting

### **Veel Voorkomende Problemen**

| **Probleem** | **Mogelijke Oorzaken** | **Oplossing** |
|--------------|----------------------|---------------|
| **Geen apparaten gevonden** | Verkeerde bedrading | Check RX↔TX, TX↔RX verbindingen |
| **Timeout errors** | Verkeerde baud rate | Gebruik auto-detectie of probeer andere baud rates |
| **CRC errors** | Slechte kabelkwaliteit | Gebruik twisted pair kabels, check lengte |
| **LED knippert rood** | Communicatie fout | Check voeding, GND verbinding |
| **TEC niet gedetecteerd** | Verkeerde serial config | Probeer handmatig 8E2 (Menu optie 6) |
| **Temperatuur waarden 0** | Sensor storing | Check TEC alarmen via discrete inputs |

### **Bedrading Checklist**
- ✅ **RX/TX**: Cross-connected (RX→TX, TX→RX)
- ✅ **GND**: Common ground verbinding
- ✅ **Power**: Correcte spanning (3.3V/5V)
- ✅ **DE/RE**: Voor RS485 transceivers
- ✅ **Terminatie**: 120Ω resistors op bus uiteinden

### **LED Status Diagnostics**
- 🔵 **Blauw constant**: Systeem operationeel
- 🟣 **Paars pulsend**: Bezig met scannen
- 🔴 **Rood knipperend**: Communicatie probleem
- 🟠 **Oranje**: Timeout/waarschuwing
- ✅ **Groen flash**: Succesvolle communicatie

## 🛠️ Advanced Features

### **Custom Register Maps**
```cpp
// Voorbeeld: Lees specifieke registers
readHoldingRegisters(slaveId, 100, 10);    // Registers 100-109
readInputRegisters(slaveId, 0, 5);         // Input registers 0-4
readCoils(slaveId, 0, 16);                 // Coils 0-15
```

### **TEC QRS11 Register Examples**
```cpp
// TEC Temperature readings (Input Registers)
readInputRegisters(slaveId, 1, 1);         // B1 Inlet Temperature (0.1°C)
readInputRegisters(slaveId, 2, 1);         // B2 Outlet Temperature (0.1°C)
readInputRegisters(slaveId, 20, 1);        // Unit State (1=Heating, 2=Cooling, etc.)

// TEC Configuration (Holding Registers - READ ONLY)
readHoldingRegisters(slaveId, 62, 1);      // ST02 Heating mode temperature
readHoldingRegisters(slaveId, 79, 1);      // ST09 DHW temperature setup

// TEC Alarms (Discrete Inputs)
readDiscreteInputs(slaveId, 1, 8);         // AL01-AL08 alarm status
```

### **Batch Operations**
```cpp
// Meerdere registers schrijven
writeSingleRegister(slaveId, 100, 12345);
writeSingleRegister(slaveId, 101, 67890);
```

### **Error Handling**
Het systeem biedt gedetailleerde error codes:
- `0x01` - Illegal Function
- `0x02` - Illegal Data Address  
- `0x03` - Illegal Data Value
- `0x04` - Slave Device Failure
- `Timeout` - No response

## 📊 Performance Specificaties

| **Metric** | **Waarde** |
|------------|------------|
| **Scan Snelheid** | ~50 IDs per seconde |
| **Response Time** | <100ms typisch |
| **Max Bus Length** | 1200m (RS485) |
| **Max Devices** | 247 slaves |
| **LED Refresh Rate** | 60Hz smooth animations |
| **Memory Usage** | <50KB RAM |

## 🔄 Firmware Updates

### **Version History**
- **v1.0.0**: Initial release met basic Modbus support
- **v1.1.0**: WS2812 LED status indicators toegevoegd
- **v1.2.0**: Auto-detectie algoritmes geïmplementeerd
- **v1.3.0**: Uitgebreide error handling en diagnostics
- **v1.4.0**: TEC QRS11 Heat Pump ondersteuning toegevoegd
  - Dedicated TEC analyse menu (optie 6)
  - 8E2 serial configuratie ondersteuning
  - Automatische TEC detectie in auto-detect mode
  - Real-time warmtepomp monitoring
  - Alarm status en systeem state weergave

### **Updating**
```bash
# Fetch latest code
git pull origin main

# Clean build
platformio run --target clean
platformio run

# Upload updated firmware
platformio run --target upload
```

## 🤝 Contributing

### **Development Setup**
1. Fork het repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

### **Bug Reports**
Gebruik GitHub Issues met:
- ESP32 board info
- PlatformIO versie
- Detailed error description
- Serial monitor output

## 📄 License

Dit project is gelicenseerd onder de MIT License - zie het [LICENSE](LICENSE) bestand voor details.

## 🙏 Credits

- **ModbusMaster Library**: [4-20ma/ModbusMaster](https://github.com/4-20ma/ModbusMaster)
- **FastLED Library**: [FastLED/FastLED](https://github.com/FastLED/FastLED)
- **ESP32 Arduino Core**: [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
- **TEC QRS11 Documentation**: Community GitHub documentation voor warmtepomp register mapping

---

**Made with ❤️ for the Industrial IoT Community**

> *"Modbus communication made simple and reliable"*