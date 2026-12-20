# Kartoffel-Förderanlage – SPS-Simulation mit Siemens TIA Portal

Simulation einer SPS-gesteuerten Kartoffelförderanlage mit drei Förderbändern und Füllstandsregelung. Das Projekt verbindet eine Siemens S7-1500 (CPU 1511-1 PN), TIA Portal V19, eine WinCC-Bedienoberfläche (TP700 Comfort), S7-PLCSIM und eine 3D-Anlage in Factory I/O.

## Funktionsumfang

- Hand- und Automatikbetrieb der drei Förderbänder
- Anlaufwarnung sowie zeitlich gestaffelter Start (C3 → C2 → C1) und Stopp (C1 → C2 → C3)
- Überwachung von Motor- und Bewegungsstörungen, Störungsquittierung und simulierte Not-Halt- und Wiederanlaufsperren
- Füllstandsregelung mit einstellbaren Mindest- und Höchstgrenzen, Analogwertskalierung sowie Prüfung der Signal- und Sollwertgültigkeit
- Zuordnung digitaler Eingänge, Ansteuerung von Meldeleuchten sowie Bedienung, Überwachung und Störungssimulation über das HMI

## Projektdateien

| Datei | Inhalt |
| --- | --- |
| [TIA-Portal-V19-Projektarchiv (.zap19)](./TIA%20Projects/Potato_Conveyor_S7-1500_TIA-V19_20261213_2351.zap19) | Archiviertes SPS- und HMI-Projekt |
| [Factory-I/O-Szene (.factoryio)](./Potato%20Line%203D.factoryio) | Virtuelle 3D-Förderanlage |

## Dokumentation des SPS-Programms

Die folgenden PDF-Auszüge dokumentieren den Hauptorganisationsbaustein und die zentralen Funktionsbausteine der SPS-Steuerung.

| Baustein | Funktion |
| --- | --- |
| [Main (OB1)](./Main_OB1.pdf) | Aufruf und Verknüpfung der Steuerungsbausteine |
| [FB_Conveyor](./FB_Conveyor.pdf) | Hand-/Automatikbetrieb, Motor- und Bewegungsstörungen sowie Quittierung |
| [FB_LineControl](./FB_LineControl.pdf) | Automatische Liniensteuerung und Verhinderung eines unbeabsichtigten Wiederanlaufs |
| [FB_StartSequence](./FB_StartSequence.pdf) | Gestaffelter Anlauf nach der Anlaufwarnung |
| [FB_StopSequence](./FB_StopSequence.pdf) | Gestaffeltes Abschalten der Förderbänder |
| [FB_LevelControl](./FB_LevelControl.pdf) | Füllstandsregelung und Befüllanforderung |

## Ansichten der Simulation

### 3D-Förderanlage in Factory I/O

![Virtuelle Kartoffelförderanlage in Factory I/O](./FactoryIO_Scene.png)

### HMI – Anlagenübersicht

![Anlagenstatus, Bedienung und Behälterfüllstand](./HMI_Overview.png)

### HMI – Förderbandbedienung

![Einzelbedienung der Förderbänder und Störungsmeldungen](./HMI_Conveyors.png)

### HMI – Einstellungen und Simulation

![Füllstandseinstellungen und aktuelle Messwerte](./HMI_Settings.png)

Der maximale Füllstand ist einstellbar. Die Abbildung zeigt einen Beispielwert von 8.500 l; die dokumentierten Regelungstests wurden mit 8.000 l durchgeführt.

## Simulationsanleitung

**Benötigte Software:** TIA Portal V19, S7-PLCSIM V19, WinCC Runtime Advanced V17 sowie Factory I/O mit dem Siemens-S7-PLCSIM-Treiber.

1. Das [TIA-Portal-Projektarchiv](./TIA%20Projects/Potato_Conveyor_S7-1500_TIA-V19_20261213_2351.zap19) herunterladen, in TIA Portal V19 öffnen und in einen gewählten Ordner entpacken.
2. In TIA Portal die Steuerung `PLC_1` auswählen, die Simulation starten, das Projekt in S7-PLCSIM laden und die simulierte CPU in den Betriebszustand RUN versetzen.
3. Die [Factory-I/O-Szene](./Potato%20Line%203D.factoryio) öffnen, den Siemens-S7-PLCSIM-Treiber und S7-1500 auswählen, die Verbindung herstellen und die Szene starten.
4. In TIA Portal das Bediengerät `HMI_PotatoLine [TP700 Comfort]` auswählen und die HMI-Simulation starten.
5. Für die Bedienung über das HMI in der Simulation prüfen, dass `DB_InputSignals.UseHardwareInputs` den Wert FALSE hat. TRUE ist für die gezielte Prüfung der zugeordneten Hardwareeingänge in der Simulation vorgesehen. Bei Normalbetrieb alle simulierten Störungen deaktivieren.
6. Im HMI für die interne Füllstandssimulation „Line Simulation“ aktivieren. Für eine einfache Förderbanddemonstration „Regulations“ ausgeschaltet lassen. Alle drei Förderbänder auf AUTO stellen, die Linie freigeben, die Betriebsfreigabe („Run Permit“) prüfen und in der Anlagenübersicht „Start“ betätigen.
7. Für die Demonstration der Füllstandsregelung „Regulations“ aktivieren und einen Mindestfüllstand von 3.000 l sowie einen Höchstfüllstand von 8.000 l einstellen (Behälterkapazität: 12.000 l).

## Simulationstests

| Prüfung | Ergebnis |
| --- | --- |
| Automatischer Start und Stopp | Anlaufwarnung, Startreihenfolge C3 → C2 → C1 und Stoppreihenfolge C1 → C2 → C3 funktionierten. |
| Handbetrieb | Lokaler Start und Stopp funktionierten an allen drei Förderbändern. Bei gehaltenem Startsignal nach Freigabe des Stopps war ein erneuter Startbefehl erforderlich. |
| Störungen und Not-Halt | Motor- und Bewegungsstörungen, Störungsquittierung und alle vier simulierten Not-Halt-Eingänge wurden geprüft. Die Freigabe eines Not-Halts führte nicht zum automatischen Wiederanlauf. |
| Füllstandsregelung | Der Befüllzyklus schaltete bei 3.000 l und 8.000 l. Analogwertskalierung, ungültige Eingangssignale und ungültige Einstellungen wurden geprüft. |
| Digitale Ein- und Ausgänge | Alle 18 digitalen Eingangszuordnungen und acht Meldeleuchtenausgänge wurden in der Simulation geprüft. |
| Integrierter Testlauf | Der Materialfluss in Factory I/O funktionierte über zwei Befüll-, Stopp-, Entleer- und Wiederanlaufzyklen. |

Die exakten Zeitmessungen stehen noch aus. Die Ergebnisse beziehen sich auf die virtuelle Simulation und stellen keine physische Inbetriebnahme oder Validierung eines Sicherheitssystems dar.
