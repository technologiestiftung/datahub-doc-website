---
title: Data Hub Governance
sidebar_position: 2
hide_title: true
description: Dies ist der zentrale Wissensspeicher des prototypischen Data Hub Berlins, der urbanen Datenplattform der Berliner Verwaltung. Hier findest du Informationen zu Hintergründen, Aufbau und Anwendungsfällen der Plattform.
---

import styles from '../docs.module.css';

<div className={styles.doccontainer}>

  <div className="flex flex-col xl:flex-row items-center gap-8 xl:gap-10 xl:pl-16 pt-16">
 {/* <div className={styles.heroimage}>
      <img src="/img/wissen.svg" alt="Wissensspeicher Logo" />
    </div>  */}
    <div>
          <h1>Data Hub Governance</h1>
      <p className="text-lg">
        Damit der Data Hub fair, sicher und nachvollziehbar genutzt werden kann, braucht es einen klaren Rahmen für Zusammenarbeit und Verantwortung. Daher wird parallel zum Prototypen ein Vorschlag für eine Governance erarbeitet, die Rollen, Prozesse und Prinzipien für den verantwortungsvollen Umgang mit Daten in der Berliner Verwaltung definiert.
      </p>
    </div>
  </div>


## Was ist eine Data Governance? 

Unter dem Begriff Data Governance wird die Steuerung und Verwaltung von Daten mit dem Ziel der bestmöglichen Nutzbarmachung verstanden. Hierunter fallen unterschiedliche Richtlinien, Prozesse, Rollen und Standards. In öffentlichen Verwaltungen wird hierunter das Zusammenspiel zwischen strategischer Ebene (gesamtstädtische Zielsetzung zu Datennutzung) und operativem Datenmanagement (Datenerfassung, -pflege, -nutzung) verstanden. 

Das Versprechen von zentralen Datenschnittstellen wie dem Data Hub ist es, den Wert dieser Daten für Steuerung, Smart City-Initiativen und bessere Entscheidungsgrundlagen für politische Akteure zu heben. 

Die rein technische Infrastruktur des Data Hub reicht dafür allerdings nicht aus. Es bedarf der Zuarbeit der Nutzenden, ähnlich wie beim Thema Open Data, zu den Fragen: 

- Wer ist für welche Daten verantwortlich? 
- Wie werden Daten erfasst, gespeichert, gepflegt und gelöscht (Datenlebenszyklus)?  
- In welcher Qualität, welchem Format und Datenmodell sollen sie vorliegen? 
- Wie werden Metadaten einheitlich dokumentiert? 
- Wie können Datenschutz und Compliance-Vorgaben sichergestellt werden? 

Diese Fragen werden aktuell in den unterschiedlichen Fachverwaltungen und Bezirken jeweils meist in Eigenverantwortung verhandelt. Die Vision besteht darin, datenbasiertes Handeln in Berlin zu verankern und zu standardisieren. Dafür sind über Ebenen und Ressorts hinweg klare Verwantwortlichkeiten und Rollen zu etablieren.

## Was bedeutet das konkret mit Blick auf den Data Hub? 

Das Team des Data Hub kümmert sich in diesem Jahr bei der prototypischen Umsetzung um den fachlichen Betrieb der Datenplattform und die Umsetzung von ersten Use Cases. Ein Team zu stellen, welches sich um die Konfiguration und Vergabe von Rechten (Rechte-/Rollenmanagement) auf der Plattform kümmert, wird in anderen Kommunen bereits erfolgreich umgesetzt. Wir dokumentieren hier unsere Learnings und Erkenntnisse zum Thema Governance. 

Der Data Hub verfügt über die Möglichkeit, Datenzugriffe auf genau die Datensätze und Module (beispielsweise Superset oder Grafana) des Data Hub zu beschränken, die für die Umsetzung des jeweiligen Use Cases nötig sind. Das Data Hub-Team setzt die Konfiguration der Plattform in Absprache mit der Verwaltung um. Wir folgen hierbei den Prinzipien minimaler Rechtevergabe zum Schutz gegegbenfalls sensibler Daten und Reduzierung potenzieller Risiken, auch wenn sich die bisherigen Use Cases auf offene Daten beschränken.  

Die dadurch entstehenden, getrennten „Bereiche” innerhalb der Plattform werden als Dataspaces bezeichnet. 

Zu jedem Use Case müssen Rollen definiert und deren benötigte Privilegien festgelegt werden, um eine erfolgreiche Umsetzung zu gewährleisten (Daten pflegen, Anpassungen am Dashboard vornehmen, Daten zu erfassen und dergleichen). Dabei gilt es zukünftig Standardrollen zu definieren, um den Prozess bei jedem Use Case zu beschleunigen, wie: 

  <div className="w-full justify-center items-center pt-4 pb-6">
    <img
      src={require('./assets/governance.png').default}
      alt="Darstellung der Rechte und Rollen"
      label="Darstellung der Rechte und Rollen"
      className="block h-auto w-full xl:w-[80%] justify-center items-center mx-auto"
    />
    <figcaption className={styles.imgcaption}>Darstellung der Rechte und Rollen</figcaption>
  </div>

Dabei sind Zugriffe nur möglich, wenn sich die Nutzenden vorher authentifiziert haben. 

## Beispielhafter Ablauf einer Use Case-Umsetzung 

1. **Kontaktaufnahme der Verwaltungsorganisation** (Use-Case-Geber) über Data Hub-Team der Technologiestiftung Berlin oder die Arbeitsgruppe Smart City & Datenmanagement (6 B III) der Senatskanzlei 

2. **Rücksprache mit dem Data Hub-Team** zu Umsetzbarkeit (Passung zu den technischen Möglichkeiten des Data Hub) und Kapazitäten 

3. **Rückmeldung an Use-Case-Geber:** Kick-Off-Termin zur Klärung von Rahmenbedingungen, konkreter Zieldefinition, der Festlegung von Rollen: 
        - Product Owner im Data Hub-Team 
        - Data Engineer (technische Umsetzung) im Data Hub-Team 
        - Verfügbarer Ansprechpartner bei Use Case-Geber 

4. **Konfiguration des Data Hub:**
    - Einrichtung eines Dataspaces 
    - Vergabe von Zugriffsrechten im Data Hub  

5. **Umsetzung des Use Cases / Erstellung des Datenprodukts**

6. **Übergabe und Festlegung der Pflege- und Aktualisierungsprozesse**


**Der Prozess im Detail**

Der Blueprint konkretisiert diesen Ablauf. Er gliedert ein Projekt in sieben Schritte, von der ersten Anfrage bis zum Support, und hält für jeden Schritt zwei Dinge fest:

- Artefakte sind die Ergebnisse, die in einem Schritt entstehen, zum Beispiel ein Dokument, ein Datensatz oder ein Prototyp.
- Checkpoints sind die Punkte, an denen der Stand gemeinsam geprüft und über das weitere Vorgehen entschieden wird.

<iframe
  docs="/assets/Use Case Canvas und Blueprint.pdf" 
  title="Blueprint des Data Hub-Prozesses"
  width="100%"
  height="600"
></iframe>

**Vorbereitung / Anfrage**

Die Verwaltungsorganisation nimmt Kontakt auf und beschreibt ihr Vorhaben. Die Anfrage ist die Grundlage für das erste Gespräch.

- Artefakte: [Anfrage-Formular](https://citylabberlin.typeform.com/datahub-projekt)

**Exploration und Entscheidung**

In dieser Phase wird geklärt, ob das Vorhaben im Data Hub umgesetzt werden kann. Die Entscheidung fällt in drei Stufen:

- Artefakte: Gesprächsnotizen, gegebenenfalls Case Canvas; Daten
Checkpoints:
1. Vorab-Check: Eine erste Einschätzung, ob das Vorhaben grundsätzlich zum Data Hub passt.
2. Machbarkeitsanalyse: Ein vertiefter Blick auf die Datengrundlage. Dafür müssen die Daten vorliegen.
3. Finale Zu- oder Absage: Die Entscheidung wird mit der Senatskanzlei abgesprochen und dem Use-Case-Geber mitgeteilt.

**Bedarfskonkretisierung**

Nach der Zusage wird das Vorhaben gemeinsam mit dem Use-Case-Geber ausgearbeitet. Das Use Case Canvas fasst den Anwendungsfall zusammen. Darauf aufbauend werden Bedarfe und Rollen festgehalten. Die Definition of Done legt fest, wann das Projekt als abgeschlossen gilt, die Roadmap beschreibt den Weg dorthin. Am Ende stehen ein Projektplan und gemeinsame Ziele.

Die hier definierten Rollen sind auch die Grundlage für die spätere Vergabe von Zugriffsrechten.

- Artefakte: Use Case Canvas, Bedarfe, Rollen, Definition of Done (DoD) und Roadmap
- Checkpoint: 4 Projektplan und Ziele

**Konzeption**

Der IST-Blueprint beschreibt, wie der Prozess heute abläuft. Der SOLL-Blueprint zeigt, wie er mit dem Data Hub künftig ablaufen soll. Beide zusammen führen zum Case Konzept, auf dem die technische Umsetzung aufbaut.

- Artefakte: IST-Blueprint, SOLL-Blueprint
- Checkpoint: 5 Case Konzept

**Technische Umsetzung**

Auf Basis des Konzepts wird der Data Hub konfiguriert und ein Prototyp entwickelt, getestet und schrittweise verbessert. Konzeption und technische Umsetzung sind als Kreislauf angelegt: Erkenntnisse aus dem Testing fließen in das Konzept zurück und können weitere Iterationen auslösen.

- Artefakte: Prototyp
- Checkpoint: 6 Testing und Iteration


**Abschluss / Übergabe**

Das Ergebnis wird mit einer Dokumentation an den Use-Case-Geber übergeben. Bei Bedarf kommt Begleitmaterial hinzu. In dieser Phase werden auch die Pflege- und Aktualisierungsprozesse festgelegt. Mit der Übergabe endet das Projekt.

- Artefakte: Dokumentation, optional Begleitmaterial
- Checkpoint: 7 Projektende 

**Support**

Nach dem Projektende folgt der Support. Ziel bleibt, dass der Use-Case-Geber das Ergebnis eigenständig nutzt und pflegt. Mehr dazu steht im Kapitel [Projekte umsetzen] (https://data-hub.berlin/docs/projekte_umsetzen).

**Ausblick**

Perspektivisch wäre es empfehlenswert, in den Fach- und Bezirksverwaltungen datenbezogene Prozesse so weit institutionell zu standardisieren, dass jede Behörde über klare, verantwortliche Rollen (beispielsweise Daten-Stewards) verfügt, die das Zusammenarbeiten mit der Datenplattform Data Hub regeln, Standards gemeinsam aushandeln und weitere Use Cases entwickeln.

:::warning Hinweis

Bisher existiert noch keine offizielle, abgestimmte Governance. Die hier dargestellten Prozesse sind als erste Vorschläge und als ein Arbeitsstand für die jetzige Phase des prototypischen Betriebs zu verstehen.

:::

  </div>