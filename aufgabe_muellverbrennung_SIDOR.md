# Schaltungssynthese – Müllverbrennungsanlage SIDOR (Leudelange)

> **Lerneinheit:** Schaltungssynthese in 4 Schritten
> **Thema:** Steuerung einer Müllverbrennungsanlage
> **Niveau:** Einführung – einfache kombinatorische Schaltung

---

## Aufgabenstellung

Bei der Müllverbrennungsanlage **SIDOR** in **Leudelange** wird der angelieferte Müll am Einfahrt-**Mülldépôt** zwischengespeichert. Die Anlage verfügt über **drei Öfen mit unterschiedlicher Leistung**:

- **Ofen 1 (O1):** kleiner Ofen — geringe Leistung (Stufe 1)
- **Ofen 2 (O2):** mittlerer Ofen — mittlere Leistung (Stufe 2)
- **Ofen 3 (O3):** großer (dicker) Ofen — hohe Leistung (Stufe 3)

### Funktionsweise

Die Öfen werden **abhängig vom Füllstand** des Mülldépôts zugeschaltet:

| Füllstand | Beschreibung | Aktive Öfen |
|---|---|---|
| leer | kein Müll vorhanden | – |
| niedrig | wenig Müll | nur **O1** |
| mittel | mittlerer Füllstand | **O1 + O2** |
| hoch (≥ 80 %) | Depot fast voll | **O1 + O2 + O3** |

### Sensorik (Eingänge)

Im Mülldépôt sind **drei Füllstandssensoren** auf unterschiedlicher Höhe verbaut:

- **E1** – Sensor auf niedriger Höhe
- **E2** – Sensor auf mittlerer Höhe
- **E3** – Sensor auf Höhe 80 %

Ein Sensor liefert das Signal **„1"**, sobald der Müll seine Höhe erreicht.
👉 *Physikalisch gilt: Wenn ein höherer Sensor anspricht, sind auch die tieferen aktiv (Sensoren werden „von unten nach oben" geflutet).*

### Anzeige (Ausgänge am Schaltschrank, außen sichtbar)

Am Schaltschrank befinden sich **4 Leuchtmelder**:

- **L0** – Sammelmeldung: „Mindestens ein Ofen läuft"
- **L1** – „Ofen 1 läuft"
- **L2** – „Ofen 2 läuft"
- **L3** – „Ofen 3 läuft"

### Skizze der Anlage

![Anlagenskizze](skizze_anlage.svg)

---

## Arbeitsauftrag

Führe die Schaltungssynthese in **vier Schritten** durch:

1. **Eingangs- und Ausgangsvariablen** definieren
2. **Wahrheitstabelle** aufstellen
3. **Funktionsgleichungen** ableiten (vereinfachen, wo möglich)
4. **Schaltung** zeichnen (Logikplan)

---

# 📘 Musterlösung

## Schritt 1 – Eingangs- und Ausgangsvariablen

### Eingangsvariablen

| Variable | Bedeutung | Signal = 1, wenn … |
|---|---|---|
| **E1** | Sensor niedrig | Müll erreicht untere Höhe |
| **E2** | Sensor mittel | Müll erreicht mittlere Höhe |
| **E3** | Sensor 80 % | Müll erreicht 80 % Füllhöhe |

### Ausgangsvariablen

| Variable | Bedeutung |
|---|---|
| **O1** | Steuersignal Ofen 1 (klein) |
| **O2** | Steuersignal Ofen 2 (mittel) |
| **O3** | Steuersignal Ofen 3 (groß) |
| **L0** | Sammelleuchte „ein Ofen läuft" |
| **L1** | Leuchte Ofen 1 |
| **L2** | Leuchte Ofen 2 |
| **L3** | Leuchte Ofen 3 |

---

## Schritt 2 – Wahrheitstabelle

Da die Sensoren von unten nach oben fluten, sind einige Eingangskombinationen **physikalisch unmöglich**. Sie werden mit **X (Don't Care)** markiert.

| Nr. | E3 | E2 | E1 | O1 | O2 | O3 | L0 | L1 | L2 | L3 | Bemerkung |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | Depot leer |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | niedrig → nur O1 |
| 2 | 0 | 1 | 0 | X | X | X | X | X | X | X | unmöglich |
| 3 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | mittel → O1+O2 |
| 4 | 1 | 0 | 0 | X | X | X | X | X | X | X | unmöglich |
| 5 | 1 | 0 | 1 | X | X | X | X | X | X | X | unmöglich |
| 6 | 1 | 1 | 0 | X | X | X | X | X | X | X | unmöglich |
| 7 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | hoch → O1+O2+O3 |

---

## Schritt 3 – Funktionsgleichungen

Aus der Wahrheitstabelle (unter Nutzung der Don't-Care-Felder zur Vereinfachung) ergeben sich folgende sehr einfache Beziehungen:

```
O1 = E1
O2 = E2
O3 = E3

L1 = O1 = E1
L2 = O2 = E2
L3 = O3 = E3

L0 = O1 ∨ O2 ∨ O3   (allgemeine Form, „mindestens ein Ofen läuft")
```

**Vereinfachung von L0:**
Da bei dieser Anlage **O1 immer mitläuft**, sobald ein Ofen läuft (Stufenkaskade), gilt zusätzlich:
```
L0 = E1
```

> 💡 **Didaktischer Hinweis:** Im Logikplan wird trotzdem die allgemeine Form `L0 = O1 ∨ O2 ∨ O3` mit einem ODER-Gatter gezeichnet — sie ist allgemeingültig und entspricht der formalen Synthese aus der Wahrheitstabelle.

---

## Schritt 4 – Schaltung (Logikplan)

![Schaltplan](schaltplan.svg)

**Erklärung:**

- Jeder Sensor steuert direkt seinen Ofen: `O1 = E1`, `O2 = E2`, `O3 = E3`
- Jede Ofenleitung wird auf die zugehörige Einzelleuchte gelegt: `L1, L2, L3`
- Die drei Ofensignale werden über ein **ODER-Gatter** zur Sammelleuchte **L0** geführt

---

## ✅ Zusammenfassung für die Schüler

| Schritt | Ergebnis |
|---|---|
| Eingänge | E1, E2, E3 (Sensoren) |
| Ausgänge | O1, O2, O3 (Öfen) + L0, L1, L2, L3 (Leuchten) |
| Gleichungen | O_i = E_i ; L_i = O_i ; L0 = O1 ∨ O2 ∨ O3 |
| Bauteile | 1 × ODER-Gatter (3-fach) + direkte Verdrahtung |

