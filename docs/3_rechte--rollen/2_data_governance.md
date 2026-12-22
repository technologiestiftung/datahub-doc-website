---
title: Data Hub Governance
sidebar_position: 2
hide_title: true
description: Dies ist der zentrale Wissensspeicher des prototypischen Data Hub Berlins, der urbanen Datenplattform der Berliner Verwaltung. Hier findest du Informationen zu Hintergründen, Aufbau und Anwendungsfällen der Plattform.
---

import styles from '../docs.module.css';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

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

## Rollen auf Seiten des Use-Case-Gebers

Für die erfolgreiche Umsetzung eines Use Cases braucht es klare Rollen in der Verwaltungsorganisation, die den Use Case einbringt. Wir haben die folgenden Rollen identifiziert, die beim Use-Case-Geber mit einer konkreten Ansprechperson besetzt sein sollten. Perspektivisch wäre es empfehlenswert, solche Rollen in den Fach- und Bezirksverwaltungen institutionell zu verankern, sodass jede Behörde über klare Verantwortliche verfügt, die die Zusammenarbeit mit dem Data Hub regeln und weitere Use Cases entwickeln.

Die Rollen unterscheiden sich vor allem darin, auf welcher Ebene sie zum Use Case beitragen. Die **Use Case Owner:in** verantwortet den Use Case auf Leitungsebene: Diese Rolle erteilt das Mandat, liefert fachlichen Input und stellt sicher, dass die Daten rechtmäßig genutzt werden. Die **Data Owner:in** ist für die Daten selbst zuständig, von der rechtzeitigen Lieferung in ausreichender Qualität bis zur dauerhaften Pflege des Datenprodukts. Die **Projektmanager:in** steuert die Umsetzung im Alltag: Sie ist die zentrale Ansprechperson für das Data Hub-Team, legt gemeinsam mit dem Product Owner das Zielbild fest und kümmert sich um Planung, Fristen und die Einbindung der Stakeholder. Die **Datenschützer:in** ist keine dauerhaft eingebundene Rolle, sondern wird anlassbezogen hinzugezogen, um die rechtssichere Umsetzung zu unterstützen.

### Benötigte Rollen pro Use Case

<Tabs defaultValue="use-case-owner" values={[
    { label: 'Use Case Owner:in', value: 'use-case-owner' },
    { label: 'Data Owner:in', value: 'data-owner' },
    { label: 'Projektmanager:in', value: 'projektmanager' },
    { label: 'Datenschützer:in', value: 'datenschuetzer' },
]}>

  <TabItem value="use-case-owner">
    <div className="tabs__content">

**Was wird eingebracht?**

- Erteilt das Mandat für den Use Case
- Liefert fachlichen Input aus der eigenen Organisation
- Schafft Rechtssicherheit für die Datennutzung

**Welche Aufgaben werden übernommen?**

- Nimmt an Kick-Off und Abschluss teil
- Behält den Überblick über den Use Case (Oversight)
- Stellt die rechtmäßige Nutzung der Daten sicher
- Stimmt Rechte und Rollen im Data Hub ab

</div>
  </TabItem>

  <TabItem value="data-owner">
    <div className="tabs__content">

**Was wird eingebracht?**

- Stellt die benötigten Input-Daten bereit
- Bringt Expertise zu Daten und Fachverfahren ein

**Welche Aufgaben werden übernommen?**

- Liefert Daten rechtzeitig und in ausreichender Qualität
- Stimmt die Datenlieferung mit dem Data Hub-Team ab
- Arbeitet bei Bedarf aktiv am Datenprodukt mit
- Pflegt und aktualisiert das Datenprodukt dauerhaft (nach Absprache)

</div>
  </TabItem>

  <TabItem value="projektmanager">
    <div className="tabs__content">

**Was wird eingebracht?**

- Verantwortet den Umsetzungsprozess des Use Cases
- Verantwortet eine mögliche Verstetigung und Skalierung

**Welche Aufgaben werden übernommen?**

- Ist zentrale Ansprechperson für das Data Hub-Team
- Legt mit dem Product Owner das Zielbild fest (Definition of Done)
- Plant das Projekt und stimmt Fristen ab
- Informiert und beteiligt alle relevanten Stakeholder
- Arbeitet aktiv an der Zielerreichung mit
- Nimmt an Abstimmungsterminen mit dem Data Hub-Team teil
- Unterstützt die Öffentlichkeitsarbeit
- Steuert optional externe Dienstleister

</div>
  </TabItem>

  <TabItem value="datenschuetzer">
    <div className="tabs__content">

*Wird anlassbezogen hinzugezogen.*

**Was wird eingebracht?**

- Unterstützt das Use-Case-Team bei der rechtssicheren Umsetzung

**Welche Aufgaben werden übernommen?**

- Berät Use Case Owner:in und Projektmanager:in bei Bedarf

</div>
  </TabItem>

</Tabs>

## Beispielhafter Ablauf einer Use Case-Umsetzung 

Jedes Projekt im Data Hub durchläuft sieben Schritte, von der ersten Anfrage bis zum Support. Die Grafik zeigt, welche Ergebnisse (Artefakte) in jedem Schritt entstehen und an welchen Checkpoints gemeinsam über das weitere Vorgehen entschieden wird.

  <div className="w-full justify-center items-center pt-4 pb-6">
    <img
      src={require('./assets/blueprint_prozess.png').default}
      alt="Blueprint des Data Hub-Prozesses mit sieben Schritten, den jeweiligen Artefakten und sieben Checkpoints"
      className="block h-auto w-full justify-center items-center mx-auto"
    />
    <figcaption className={styles.imgcaption}>Blueprint des Data Hub-Prozesses</figcaption>
  </div>

**1. Vorbereitung und Anfrage:** Die Verwaltungsorganisation (Use Case-Geber) meldet sich beim Data Hub-Team der Technologiestiftung Berlin oder bei der Arbeitsgruppe Smart City & Datenmanagement (6 B III) der Senatskanzlei. Am einfachsten geht das über das [Anfrage-Formular](https://citylabberlin.typeform.com/datahub-projekt).

**2. Exploration und Entscheidung:** Gemeinsam wird geprüft, ob das Vorhaben zu den technischen Möglichkeiten des Data Hub und zu den Kapazitäten des Teams passt. Nach einer ersten Einschätzung folgt ein genauerer Blick auf die Daten. Diese sollten dafür bereits vorliegen. Über die Zu- oder Absage wird in Absprache mit der Senatskanzlei entschieden.

**3. Bedarfskonkretisierung:** In einem Kick-off werden Ziele, Rahmenbedingungen und Rollen festgelegt, zum Beispiel eine Product Ownerin oder ein Product Owner im Data Hub-Team, wer die technische Umsetzung übernimmt und eine feste Ansprechperson beim Use Case-Geber. Zusammen wird festgehalten, wann das Projekt als abgeschlossen gilt und wie der Weg dorthin aussieht. Die hier definierten Rollen sind zugleich die Grundlage für die spätere Vergabe von Zugriffsrechten.

**4. Konzeption:** Es wird beschrieben, wie der Prozess heute abläuft und wie er mit dem Data Hub künftig ablaufen soll. Daraus entsteht das Konzept für die technische Umsetzung.

**5. Technische Umsetzung:** Das Data Hub-Team richtet einen Dataspace ein und vergibt die Zugriffsrechte. Das Datenprodukt entsteht als Prototyp, je nach Projekt durch das Data Hub-Team, einen Dienstleister oder die Verwaltung selbst (siehe [Projekte umsetzen](/docs/projekte_umsetzen)). Konzeption und Umsetzung greifen dabei ineinander: Erkenntnisse aus dem Testen fließen zurück ins Konzept, bis das Ergebnis passt.

**6. Abschluss und Übergabe:** Das Ergebnis wird mit einer Dokumentation an den Use Case-Geber übergeben. Gemeinsam wird festgelegt, wer die Daten künftig pflegt und aktualisiert.

**7. Support:** Ziel ist, dass der Use Case-Geber das Ergebnis eigenständig nutzt und pflegt. Das Data Hub-Team oder ein Dienstleister kommt nur bei neuen Funktionen oder komplexen Erweiterungen hinzu. Mehr dazu im Kapitel [Projekte umsetzen](/docs/projekte_umsetzen).

**Ausblick**

:::warning Hinweis

Bisher existiert noch keine offizielle, abgestimmte Governance. Die hier dargestellten Prozesse sind als erste Vorschläge und als ein Arbeitsstand für die jetzige Phase des prototypischen Betriebs zu verstehen.

:::

  </div>