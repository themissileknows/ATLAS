#BSIFIS #ITT-1 #ATLAS 


# Mainboard

![[Hardware-1796920450390.webp|365]]

1. CPU Sockel
2. RAM-Slots mit 2 Kanälen und 4 Steckplätzen
3. ATX Powerconnector
4. Bohrungen für Befestigungsschrauben
5. Chipsatz des MB
6. Frontpanel-Pins
7. M.2 Steckplatz
8. 8 M.2 Steckplatz
9. CMOS Batterie
10. PCIe x1
11. PCI x16
12. 8-Pin Power Power Connector (12V) für die CPU
13. 13 Backpanel-Anschlüsse

### Formfaktor
Bestimmt durch: 
- Position der Befestigungslöcher
- Dimensionen
- Anordnung/Anzahl der Anschlüssen und Steckplätze

### Seriell vs Parallel

|                   | Seriell                                                                | Parallel                                                                    |
| ----------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Erklärung**<br> | Einzelne Bits werden **nacheinander** über **eine** Leitung übertragen | Mehrere Bits werden **gleichzeitig** auf **mehreren** Leitungen  übertragen |
| **Beispiel**      | USB, SATA, PCIe                                                        | IDE, ISA, RAM                                                               |

### Kommunikationswege

![[Hardware-1796921070851.webp|429]]


### PCIe-Geschwindigkeiten

##### Formel
$$
Übertragungsrate = 1 \ Bit \cdot Anzahl \ der \ Lanes \cdot Takt \ in \ GT/s \cdot Codierung \div 8 
$$


##### Tabelle
Codierung:
- 8b/10b = $(8\div10)$ 
- 128b/130b = $(128\div130)$ 
- PAM-4 = (1)

**Lanes in GByte/s ohne Overhead**

| PCIe-Version               |   1.0   |  2.0   |    3.0    |    4.0    |    5.0    |   6.0   |
| :------------------------- | :-----: | :----: | :-------: | :-------: | :-------: | :-----: |
| **Schrittgeschwindigkeit** | 2,5GT/s | 5 GT/s |  8 GT/s   |  16 GT/s  |  32 GT/s  | 64 GT/s |
| **Codierung**              | 8b/10b  | 8b/10b | 128b/130b | 128b/130b | 128b/130b |  PAM-4  |
| **Lanes:**                 |         |        |           |           |           |         |
| **×1**                     |  0,25   |  0,5   |   0,985   |   1,969   |   3,938   |  7,529  |
| **×4**                     |   1,0   |  2,0   |   3,938   |   7,877   |  15,754   | 30,118  |
| **×8**                     |   2,0   |  4,0   |   7,877   |  15,754   |  31,508   | 60,235  |
| **×16**                    |   4,0   |  8,0   |  15,754   |  31,508   |  63,015   | 120,471 |


# CPU

```mermaid
flowchart LR
	subgraph Eingabe
        E["Eingabeeinheit"]
    end
    
    subgraph Verarbeitung
        subgraph R["Rechner"]
            direction TB
            subgraph CPU
                direction LR
                S["Steuerwerk"]
                W["Rechenwerk"]
            end
            M["Speicher"]
            CPU <-->|Speicherbus| M
        end
    end
    
    subgraph Ausgabe
        A["Ausgabeeinheit"]
    end
    
    E --> R --> A
```

### Fachbegriffe:

##### Rechnenwerk
Hier werden Mathematische und logische Operationen ausgeführt (Arithmetic Logic Unit)
##### Steuerwerk
Die Logic Unit steuert und koordiniert den Ablauf der Befehlsverarbeitung.
##### EVA Prinzip
Die Verkettung Eingabe → Verarbeitung → Ausgabe stellt das grundlegende Prinzip der Datenverarbeitung dar.
##### Von-Neumann-Architektur
Sie gilt als ein Referenzmodell für Computer, nach dem ein gemeinsamer Speicher Computerprogrammbefehle und Daten enthält.

##### Ausgabeeinheit AE
- Drucker
- Monitor
- Kopfhörer
##### Eingabeeinheit EE
- Maus
- Tastatur
- Mikrofon
##### Speichereinheit SE
- RAM
- Festplatte
##### Verarbeitungseinheit VE
- Prozessor
- Grafikkarte

##### Datenbus
Dient zur Übertragung von Daten zwischen Prozessor, Arbeitsspeicher und Peripherie
Die Anzahl der Busleitungen bestimmt die Anzahl der Bit, die Pro Takt übertragen werden können.
##### Adressbus
Verteilt "Hausnummern" an Baugruppen, mit denen sie angesprochen werden können. 
##### Steuerbus
Über dieses System wird der Baugruppe mitgeteilt, ob Daten hineingeschrieben oder ausgegeben werden sollen.

##### Cache
Zwischenspeicher/Pufferspeicher
##### ALU
Kürzel des Rechenwerks
##### Taktfrequenz 
Arbeitsschritte pro Sekunde (z.B. 64 GHz)
##### Formfaktor
Baugröße des Motherboard
##### Chipsatz
verantwortlich für die Kommunikation auf dem Motherboard
##### Thread
Physischer Mikroprozessor, verhält sich wie zwei logische virtuelle Kerne


# Arbeitsspeicher (RAM)

### Fachbegriffe

##### RAM
Speichert Daten, damit schneller darauf zugegriffen werden kann, kurz für *Random Access Memory*
##### DDR (Double Data Rate)
Je Taktzyklus können zwei Datentransfers stattfinden
##### SDRAM 
Schreib- und Lesezyklen orientieren sich am Prozessortakt (Systemtakt)
##### Dual-Channel Betrieb
Parallele Verwaltung von 2 baugleichen und speicherkapazitätsgleichen Modulen zur Verdoppelung des Datendurchsatzes