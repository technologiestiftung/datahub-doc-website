---
title: Akteure im Sozialraum sichtbar machen
sidebar_position: 2
hide_title: true
description: Wo wirken Akteure, Träger und Netzwerke in Berlin-Neukölln? Mithilfe von Online-Formular, Karten-Tool und dahinterliegender Datenbank können soziale Akteure außerhalb der Verwaltung auf Basis einer Liefervereinbarung Informationen erfassen, aktuell halten und dem Bezirk zur Verfügung stellen. Auf Dashboards bis auf Ebene der Bezirksregion werden so Strukturen und Lücken in der Akteurslandschaft sichtbar und gegebenenfalls Handlungsbedarf deutlich.
---

import styles from '../docs.module.css';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import { CircleStackIcon, BuildingOffice2Icon, UsersIcon } from '@heroicons/react/24/solid';

<div className={styles.doccontainer}>

  <div className="flex flex-col xl:flex-row items-center gap-4 xl:gap-12 xl:pl-2 pt-16 -mb-8">
    <div>
      <h1>Akteure im Sozialraum sichtbar machen</h1>
        <p className="text-lg">
         Wo wirken Akteure, Träger und Netzwerke in Berlin-Neukölln? Mithilfe von Online-Formular, Karten-Tool und dahinterliegender Datenbank können soziale Akteure außerhalb der Verwaltung auf Basis einer Liefervereinbarung Informationen erfassen, aktuell halten und dem Bezirk zur Verfügung stellen. Auf Dashboards bis auf Ebene der Bezirksregion werden so Strukturen und Lücken in der Akteurslandschaft sichtbar und gegebenenfalls Handlungsbedarf deutlich.
        </p>
    </div>
    <div className="w-[250px] xl:flex-[0_0_250px]">
      <img className="w-full max-w-[250px]" src="/img/akteure_im_sozialraum_os.svg" alt="Akteure im Sozialraum" />
    </div>
  </div>

## Welche Rolle spielt Stadtteilkoordination für die Vernetzung im Sozialraum?

Im Bezirk Berlin-Neukölln pulsiert das Großstadtleben mit all seinen Facetten und Herausforderungen. Die Stadtteilkoordination ist als Teil der Organisationseinheit Sozialraumorientierte Planungskoordination (OESPK) maßgeblich für die Vernetzung der verschiedenen Akteure wie Jugendclubs, Geflüchtetenunterkünfte, Nachbarschaftstreffs oder Bibliotheken in den jeweiligen Bezirksregionen verantwortlich. Sie nimmt somit eine zentrale Rolle bei der Förderung von Kooperation und Synergien zwischen Netzwerken und Akteuren ein. Als Intermediärin gewährleistet die Stadtteilkoordination den Informationstransfer zwischen der Verwaltung und dem Sozialraum, wodurch ein reibungsloser Austausch und eine bessere Zusammenarbeit ermöglicht werden. 
Die Stadtteilkoordinationen haben sich vertraglich daran gebunden Daten über Akteure, Träger und Netzwerke regelmäßig zu erfassen und halbjährlich zu aktualisieren. Dies gewährleistet eine konsistente und aktuelle Datenbasis, die eine Übersicht über die bestehenden sozialräumlichen Strukturen im Bezirk ermöglicht. Dadurch können blinde Flecken im Sozialraum identifiziert und Lösungsansätze erarbeitet werden.


## Aktuelle Herausforderungen

Die bisher erprobten Prozesse – zuletzt über das CMS Imperia des Landes Berlin – zur Erfassung der Akteure, Träger und Netzwerke in den Neuköllner Kiezen stießen in der Vergangenheit immer wieder an ihre Grenzen. 

•	**Hoher Arbeitsaufwand und Fehleranfälligkeit**, da durch eine manuelle Eingabe Fehler in den Tabellen auftreten und zu einem erheblichen Korrekturaufwand für Stadtteilkoordinationen und Regionalkoordinationen der OESPK führt. Die Bearbeitung bereits gespeicherter Daten ist sperrig und zeitaufwendig, was den Arbeitsfluss erheblich beeinträchtigt.

•	**Wenig nutzendenfreundlich:** Das Erfassen der Daten in einer über Jahre gewachsenen Tabelle erschwert das Eintragen der Informationen oder das Filtern nach bestimmten Akteuren. Geodaten können nur sehr aufwendig eingetragen werden, eine Adresssuche fehlt. Es bleibt unklar, welche Felder wirklich ausgefüllt werden müssen. So werden Mehrwert und Nutzen der Daten kaum ersichtlich, Visualisierungen und datenbasierte Auswertungen sind nur schwer und mit großem Aufwand umsetzbar.

•	**Eingeschränkte Skalierbarkeit**, da die Datenmengen wachsen und die Erfassung der Daten und die tägliche Arbeit mit den Daten immer unübersichtlicher werden.

•	**Fehlende Rollen- und Rechtesystematik**, da keine Möglichkeit besteht, Benutzerrollen zu definieren oder Passwörter für die Eingabe zu nutzen. So kann die Regionalkoordination nur sehr umständlich überprüfen, ob die Daten richtig eingetragen wurden.

•	**Kaum Auswertungs- und Visualisierungsmöglichkeiten:** Bislang können Stadtteilkoordinationen und OESPK die Daten nur wenig intuitiv und mit eingeschränkten Möglichkeiten visualisieren. Ein Tool, um die Erkenntnisse nach außen zu kommunizieren, zum Beispiel an politische Entscheidungstragende, fehlt gänzlich.


## Zielsetzung

Der Data Hub wird eingesetzt, um den Erfassungsprozess zu vereinfachen, zu systematisieren und nutzendenfreundlich zu gestalten. Darauf aufbauend kann eine zuverlässige Datenbasis über Akteure im Sozialraum generiert werden. Zudem sollen die Daten für den gesamten Bezirk oder je Bezirksregion mit Dashboards ausgewertet und sichtbar gemacht werden.

•	**Ein Erfassungsformular auf Basis des Softwarebausteins [Appsmith](/docs/bausteine/2_2_datenverarbeitung/Appsmith)** regelt, standardisiert und steuert die Eingabe der Informationen über Akteure, Träger und Netzwerke. Das Erfassungsformular ist auf den Use Case zugeschnitten und bietet ein intuitives Interface sowie klare Bearbeitungsoptionen, um den Arbeitsaufwand schlank zu halten und die Effizienz zu erhöhen. Eine Integration der Erfassung in eine Kartenansicht auf Basis des Softwarebausteins [Masterportal](/docs/bausteine/2_3_datenvisualisierung/Masterportal) ermöglicht dabei eine adressgenaue Eintragung eines Akteurs.

• **Ein Rollen- und Zugangssystem** regelt, dass verwaltungsexterne Akteure wie die Stadtteilkoordination unabhängig von der Zugehörigkeit zum Bezirksamt Informationen eintragen und anpassen können. Die Regionalkoordination kann in ihrer Rolle Updates kontrollieren und freigeben oder selbstständig Anpassungen am Formular vornehmen und behält die Kontrolle über die vertraglich geregelten Daten-Updates.

•	Eine dem Prozess **dahinterliegende Datenbank** bildet die zentrale Datenquelle (den Single Source of Truth). Bei Bedarf kann aus der Datenbank ein Export gezogen werden, um die Daten für die tägliche Arbeit zu nutzen. Perspektivisch bilden die standardisierten Informationen die Grundlage für Datenvisualisierungen wie Dashboards oder die Darstellung von Netzwerksbeziehungen. Damit ließen sich zentrale Akteure identifizieren, Lücken im Netzwerk aufzeigen und gezielte Maßnahmen zur Optimierung der Zusammenarbeit ermöglichen. Zudem können Daten archiviert werden und darauf aufbauend Zeitreihenanalysen durchgeführt werden.

• Eine **Downloadfunktion** der Daten ermöglicht eine stärker auf Nutzende ausgerichtete Arbeit mit den Daten, die für die Vernetzungsarbeit der Stadtteilkoordination elementar ist. So kann nach Akteuren, den Adressen von Einrichtungen, Ansprechpersonen oder sonstige Informationen gefiltert werden und auch für Berichte als Datengrundlage genutzt werden.

• **Interaktive Dashboards** bis auf Ebene der Bezirksregion ermöglichen der OESPK und den Stadtteilkoordinationen vor Ort Analyse- und Visualisierungsmöglichkeiten, um Akteure, Strukturen und Lücken sichtbar zu machen und die Angebotslandschaft besser zu steuern.

  <div className="w-full justify-center items-center pt-4">
    <img
      src={require('../assets/akteure_sozialraum_masterportal_appsmith.png').default}
      alt="Erfassungsformular mit Kartenansicht"
      label="Erfassungsformular mit Kartenansicht"
      className="block h-auto w-full xl:w-[80%] justify-center items-center mx-auto"
    />
    <figcaption className={styles.imgcaption}>Die Erfassung neuer Akteure kann georeferenziert über die Kartenansicht und ein Formular erfolgen.</figcaption>
  </div>

  <div className="w-full justify-center items-center pt-4">
    <img
      src={require('../assets/akteure_sozialraum_dashboard.png').default}
      alt="Ausschnitt aus dem Dashboard mit den Diagrammen Themen und Netzwerke"
      label="Ausschnitt aus dem Dashboard mit den Diagrammen Themen und Netzwerke"
      className="block h-auto w-full xl:w-[80%] justify-center items-center mx-auto"
    />
    <figcaption className={styles.imgcaption}>Ausschnitt aus dem Dashboard mit zwei Diagrammen, die übergeordnete Themen der Angebote im Kiez und die Netzwerkstrukturen sichtbar machen.</figcaption>
  </div>

## Die Umsetzung

### Der Rahmen des Pilotprojekts

<Tabs
  defaultValue="daten"
  values={[
    { label: 'Daten', value: 'daten' },
    { label: 'Zielgruppen', value: 'zielgruppen' },
    { label: 'Beteiligte', value: 'beteiligte' },
  ]}>

  <TabItem value="daten">
  <>
    <div className="tabs__content">
      <div className="mb-4">
        <CircleStackIcon className="w-5 h-5 text-green-600" />
        <h3 className="inline pl-2">Die Daten</h3>
      </div>
      <p>
       Die <strong>Hauptdatengrundlage</strong> bildet der gewachsene Datenpool aus der langjährigen Datenerfassung durch die Stadtteilkoordination. Die Eintragungen zu den Akteuren umfassen Informationen wie der Name des Akteurs, Trägers oder Netzwerks, Zielgruppe und Themen aber auch Kontaktinformationen zu den Akteuren, Trägern und Netzwerken wie Adresse, Kontaktdaten oder Ansprechpersonen. Ebenfalls enthält jeder Eintrag Informationen darüber, wer, wann den Eintrag erstellt oder aktualisiert hat.
      </p>  
      <!-- ![Daten](../assets/BZRP-daten.png) -->
    </div>
  </>
  </TabItem>

  <TabItem value="zielgruppen">
  <>
    <div className="tabs__content">
      <div className="mb-4">
        <UsersIcon className="w-5 h-5 text-green-600" />
        <h3 className="inline pl-2">Die Zielgruppen</h3>
      </div>
      <p>
        Vom Datenerfassungsprozess und der Datengrundlage profitieren langfristig:
      </p>
      <ul className="ml-4 list-disc">
        <li>Fachpersonen aus der Verwaltung, zum Beispiel</li>
          <ul className="ml-4 list-disc">
            <li>Stadtplanerische Koordinierungsstelle</li>
            <li>Stabsstelle für Dialog und Zukunft</li>
            <li>Fachsteuerung</li>
            <li>Entscheidungsinstanzen</li> 
            
          </ul>   
        <li>Externe Interessierte, zum Beispiel</li>
          <ul className="ml-4 list-disc">
            <li>Zivilgesellschaft</li>
            <li>Wissenschaft und Journalismus</li>
            <li>Stadtplanung</li>
            <li>Privatwirtschaft</li>
          </ul>
        
      </ul>
    </div>
  </>
  </TabItem>

  <TabItem value="beteiligte">
  <>
    <div className="tabs__content">
      <div className="mb-4">
        <BuildingOffice2Icon className="w-5 h-5 text-green-600" />
        <h3 className="inline pl-2">Die Beteiligten</h3>
      </div>
      <p>
        Beim Pilotprojekt „Akteure im Sozialraum sichtbar machen“ sind eine Vielzahl an Personen aus der OESPK eingebunden:
      </p>
      <ul className="ml-4 list-disc">
        <li>Regionalkoordination</li>
        <li>Stadtteilkoordination</li>
        <li>Datenkoordination</li>
      </ul>
    </div>
  </>
  </TabItem>

</Tabs>

### Technische Umsetzung
- **Erfassung und Kontrolle der Daten**: In **Appsmith** wurde ein Formular erstellt, das intuitiv zu bedienen ist und alle im Datenmodell definierten Informationen eintragen lässt. Die Kontrolle der Eintragung erfolgt ebenfalls direkt in Appsmith durch das Bezirksamt. Unterstützt wird die georeferenzierte Datenerfassung durch das Karten-Tool **Masterportal**.
- Parallel zur Dateneingabe werden die Daten in einer relationellen **Datenbank ([Postgres](/docs/bausteine/2_1_datenverwaltung/pgAdmin))** im Data Hub erfasst.
- Das **Rechte- und Rollensystem** wird direkt in der Anwendung Appsmith gestaltet.
- In **[Apache Superset](/docs/bausteine/2_3_datenvisualisierung/Superset)** werden die Daten in Form von Diagrammen und Karten als interaktive Dashboards präsentiert.


<iframe
  src="https://data-hub-flow-designer.lovable.app/?flow=JTdCJTIybm9kZXMlMjIlM0ElNUIlN0IlMjJpZCUyMiUzQSUyMm5vZGUtMTAxMyUyMiUyQyUyMnR5cGUlMjIlM0ElMjJzb3VyY2UlMjIlMkMlMjJwb3NpdGlvbiUyMiUzQSU3QiUyMnglMjIlM0EyOTkuNzAyNzE5MDI2NzM4NCUyQyUyMnklMjIlM0ExMDIuOTc1NTQ3NTcxNjAwMjYlN0QlMkMlMjJkYXRhJTIyJTNBJTdCJTIybGFiZWwlMjIlM0ElMjJtYW51ZWxsZXIlMjBEYXRlaXVwbG9hZCUyMiUyQyUyMnN1YnRpdGxlJTIyJTNBJTIySW5pdGlhbGUlMjBDU1YtRGF0ZWklMjBkZXIlMjBzb3ppYWxlbiUyMEFrdGV1cmUlMjBhdXMlMjBOZXVrJUMzJUI2bGxuJTIyJTdEJTJDJTIybWVhc3VyZWQlMjIlM0ElN0IlMjJ3aWR0aCUyMiUzQTM2NCUyQyUyMmhlaWdodCUyMiUzQTcyJTdEJTJDJTIyc2VsZWN0ZWQlMjIlM0FmYWxzZSUyQyUyMmRyYWdnaW5nJTIyJTNBZmFsc2UlN0QlMkMlN0IlMjJpZCUyMiUzQSUyMm5vZGUtMTAxNCUyMiUyQyUyMnR5cGUlMjIlM0ElMjJwcm9jZXNzaW5nJTIyJTJDJTIycG9zaXRpb24lMjIlM0ElN0IlMjJ4JTIyJTNBMjkwLjkyNTQ0NTgyOTE3Njk3JTJDJTIyeSUyMiUzQTI0NC45OTE5NjEyOTU1OTAwMiU3RCUyQyUyMmRhdGElMjIlM0ElN0IlMjJsYWJlbCUyMiUzQSUyMk5vdGUlMjBSZWQlMjIlMkMlMjJ0aXRsZSUyMiUzQSUyMkFwcHNtaXRoJTIyJTJDJTIyZGVzY3JpcHRpb24lMjIlM0ElMjJFaW50cmFndW5nJTIwbmV1ZXIlMjBBa3RldXJlJTIwJTI2JTIwUGZsZWdlJTIwZGVyJTIwRGF0ZW4uJTIwRGllJTIwU2NoZW1hdGElMjB3ZXJkZW4lMjB6dXIlMjBWYWxpZGllcmVuJTIwZGVyJTIwRWludHJhZ3VuZ2VuJTIwYXVzJTIwZGVyJTIwRGF0ZW5iYW5rJTIwZ2VsZXNlbi4lMjIlMkMlMjJjdXN0b21UaXRsZSUyMiUzQWZhbHNlJTdEJTJDJTIybWVhc3VyZWQlMjIlM0ElN0IlMjJ3aWR0aCUyMiUzQTM4MCUyQyUyMmhlaWdodCUyMiUzQTEyNSU3RCUyQyUyMnNlbGVjdGVkJTIyJTNBZmFsc2UlMkMlMjJkcmFnZ2luZyUyMiUzQWZhbHNlJTdEJTJDJTdCJTIyaWQlMjIlM0ElMjJub2RlLTEwMTUlMjIlMkMlMjJ0eXBlJTIyJTNBJTIyZGFzaGJvYXJkJTIyJTJDJTIycG9zaXRpb24lMjIlM0ElN0IlMjJ4JTIyJTNBMzI1Ljk0MjMwMTU4MTYyMDAzJTJDJTIyeSUyMiUzQTY1Mi4zNTE3OTIxOTQzMTAxJTdEJTJDJTIyZGF0YSUyMiUzQSU3QiUyMmxhYmVsJTIyJTNBJTIyRGFzaGJvYXJkJTIyJTJDJTIydGl0bGUlMjIlM0ElMjJNYXN0ZXJwb3J0YWwlMjIlMkMlMjJkZXNjcmlwdGlvbiUyMiUzQSUyMkdlb3JlZmVyZW56aWVydGUlMjBFaW50cmFndW5nJTIwZGVyJTIwQWt0ZXVyZSUyMGltJTIwTWFzdGVycG9ydGFsJTIyJTJDJTIyY3VzdG9tVGl0bGUlMjIlM0FmYWxzZSU3RCUyQyUyMm1lYXN1cmVkJTIyJTNBJTdCJTIyd2lkdGglMjIlM0EyODAlMkMlMjJoZWlnaHQlMjIlM0ExMDglN0QlMkMlMjJzZWxlY3RlZCUyMiUzQWZhbHNlJTJDJTIyZHJhZ2dpbmclMjIlM0FmYWxzZSU3RCUyQyU3QiUyMmlkJTIyJTNBJTIybm9kZS0xMDE2JTIyJTJDJTIydHlwZSUyMiUzQSUyMmNvbXBvbmVudCUyMiUyQyUyMnBvc2l0aW9uJTIyJTNBJTdCJTIyeCUyMiUzQS02Mi4xOTAzOTE4NTY5OTcyNSUyQyUyMnklMjIlM0EzODcuNTI3NDA2MDc2NDU3OSU3RCUyQyUyMmRhdGElMjIlM0ElN0IlMjJsYWJlbCUyMiUzQSUyMktvbXBvbmVudGUlMjIlMkMlMjJ0aXRsZSUyMiUzQSUyMnBnQWRtaW4lMkZEYXRlbmJhbmslMjIlMkMlMjJkZXNjcmlwdGlvbiUyMiUzQSUyMkRpZSUyMERhdGVuJTIwdW5kJTIwRGF0ZW5tb2RlbGxlJTIwKFNjaGVtYXRhKSUyMHdlcmRlbiUyMGhpZXIlMjBnZXNwZWljaGVydC4lMjIlMkMlMjJjdXN0b21UaXRsZSUyMiUzQWZhbHNlJTdEJTJDJTIybWVhc3VyZWQlMjIlM0ElN0IlMjJ3aWR0aCUyMiUzQTI4MCUyQyUyMmhlaWdodCUyMiUzQTEyNSU3RCUyQyUyMnNlbGVjdGVkJTIyJTNBZmFsc2UlMkMlMjJkcmFnZ2luZyUyMiUzQWZhbHNlJTdEJTJDJTdCJTIyaWQlMjIlM0ElMjJub2RlLTEwMDAlMjIlMkMlMjJ0eXBlJTIyJTNBJTIyZW5kdXNlciUyMiUyQyUyMnBvc2l0aW9uJTIyJTNBJTdCJTIyeCUyMiUzQTYzOC43MTcxMzYxMzM3Nzk0JTJDJTIyeSUyMiUzQTYyOC41MjM4ODYyOTY2MDk0JTdEJTJDJTIyZGF0YSUyMiUzQSU3QiUyMmxhYmVsJTIyJTNBJTIyRW5kJTIwVXNlciUyMiUyQyUyMnRpdGxlJTIyJTNBJTIySW50ZXJha3RpdmUlMjBLYXJ0ZSUyMiUyQyUyMmRlc2NyaXB0aW9uJTIyJTNBJTIyRGllJTIwS2FydGUlMjB6ZWlndCUyMGRpZSUyMGFrdHVlbGxlbiUyMEVpbnRyYWd1bmdlbiUyMHVuZCUyMGthbm4lMjBhbHMlMjBBbHRlcm5hdGl2ZSUyMHp1bSUyMEZvcm11bGFyJTIwYXVjaCUyMHp1bSUyMERhdGVuJTIwZWludHJhZ2VuJTIwdmVyd2VuZGV0JTIwd2VyZGVuLiUyMiUyQyUyMmljb24lMjIlM0ElMjJjaGFydCUyMiUyQyUyMmN1c3RvbVRpdGxlJTIyJTNBZmFsc2UlN0QlMkMlMjJtZWFzdXJlZCUyMiUzQSU3QiUyMndpZHRoJTIyJTNBMzAwJTJDJTIyaGVpZ2h0JTIyJTNBMTU5JTdEJTJDJTIyc2VsZWN0ZWQlMjIlM0FmYWxzZSUyQyUyMmRyYWdnaW5nJTIyJTNBZmFsc2UlN0QlMkMlN0IlMjJpZCUyMiUzQSUyMm5vZGUtMTAwMSUyMiUyQyUyMnR5cGUlMjIlM0ElMjJlbmR1c2VyJTIyJTJDJTIycG9zaXRpb24lMjIlM0ElN0IlMjJ4JTIyJTNBNjM2LjY3MjAzMjI3OTU5MjMlMkMlMjJ5JTIyJTNBNDI1LjI0MTQzMzQ0Mzg3MDclN0QlMkMlMjJkYXRhJTIyJTNBJTdCJTIybGFiZWwlMjIlM0ElMjJFbmQlMjBVc2VyJTIyJTJDJTIydGl0bGUlMjIlM0ElMjJFaW5nYWJlLUZvcm11bGFyJTIyJTJDJTIyZGVzY3JpcHRpb24lMjIlM0ElMjJEaWVzZXMlMjBGb3JtdWxhciUyMHdpcmQlMjB2b24lMjBkZW4lMjBEYXRlbmdlYmVuZGVuJTIwZ2VudXR6dCUyQyUyMHVtJTIwbmV1ZSUyMEVpbnRyJUMzJUE0Z2UlMjBhbnp1bGVnZW4lMjBvZGVyJTIwenUlMjBFZGl0aWVyZW4uJTIyJTJDJTIyaWNvbiUyMiUzQSUyMmNoYXJ0JTIyJTJDJTIyY3VzdG9tVGl0bGUlMjIlM0FmYWxzZSU3RCUyQyUyMm1lYXN1cmVkJTIyJTNBJTdCJTIyd2lkdGglMjIlM0EzMDAlMkMlMjJoZWlnaHQlMjIlM0ExNDIlN0QlMkMlMjJzZWxlY3RlZCUyMiUzQWZhbHNlJTJDJTIyZHJhZ2dpbmclMjIlM0FmYWxzZSU3RCUyQyU3QiUyMmlkJTIyJTNBJTIybm9kZS0xMDAyJTIyJTJDJTIydHlwZSUyMiUzQSUyMmNvbXBvbmVudCUyMiUyQyUyMnBvc2l0aW9uJTIyJTNBJTdCJTIyeCUyMiUzQS02MS44NjE4MzIxMDMwOTMxOCUyQyUyMnklMjIlM0E1NjYuNTk3ODIwMzYzNDk1NSU3RCUyQyUyMmRhdGElMjIlM0ElN0IlMjJsYWJlbCUyMiUzQSUyMktvbXBvbmVudGUlMjIlMkMlMjJ0aXRsZSUyMiUzQSUyMkdlb1NlcnZlciUyMiUyQyUyMmRlc2NyaXB0aW9uJTIyJTNBJTIyRGllJTIwRGF0ZW4lMjBkZXIlMjBEYXRlbmJhbmslMjB3ZXJkZW4lMjBoaWVyJTIwaW4lMjBlaW5lbiUyMFdGUy1UJTIwdW1nZXdhbmRlbHQuJTIyJTJDJTIyY3VzdG9tVGl0bGUlMjIlM0FmYWxzZSU3RCUyQyUyMm1lYXN1cmVkJTIyJTNBJTdCJTIyd2lkdGglMjIlM0EyODAlMkMlMjJoZWlnaHQlMjIlM0ExMDglN0QlMkMlMjJzZWxlY3RlZCUyMiUzQWZhbHNlJTJDJTIyZHJhZ2dpbmclMjIlM0FmYWxzZSU3RCUyQyU3QiUyMmlkJTIyJTNBJTIybm9kZS0xMDA0JTIyJTJDJTIydHlwZSUyMiUzQSUyMnNvdXJjZSUyMiUyQyUyMnBvc2l0aW9uJTIyJTNBJTdCJTIyeCUyMiUzQS01Ni41ODgyMjU2MzczMDc4MyUyQyUyMnklMjIlM0EyNDMuMjM5NjI3NTY1ODU5NzMlN0QlMkMlMjJkYXRhJTIyJTNBJTdCJTIybGFiZWwlMjIlM0ElMjJtYW51ZWxsZXIlMjBEYXRlaXVwbG9hZCUyMiUyQyUyMnN1YnRpdGxlJTIyJTNBJTIyRGF0ZW5tb2RlbGxlJTJGU2NoZW1hdGElMjBkZXIlMjBEYXRlbiUyMiUyQyUyMmN1c3RvbUxhYmVsJTIyJTNBZmFsc2UlN0QlMkMlMjJtZWFzdXJlZCUyMiUzQSU3QiUyMndpZHRoJTIyJTNBMjY3JTJDJTIyaGVpZ2h0JTIyJTNBNzIlN0QlMkMlMjJzZWxlY3RlZCUyMiUzQWZhbHNlJTJDJTIyZHJhZ2dpbmclMjIlM0FmYWxzZSU3RCU1RCUyQyUyMmVkZ2VzJTIyJTNBJTVCJTdCJTIyc3R5bGUlMjIlM0ElN0IlMjJzdHJva2VXaWR0aCUyMiUzQTIlMkMlMjJzdHJva2UlMjIlM0ElMjIlMjMwMDAlMjIlMkMlMjJzdHJva2VEYXNoYXJyYXklMjIlM0ElMjI1JTJDNSUyMiU3RCUyQyUyMmNsYXNzTmFtZSUyMiUzQSUyMmFuaW1hdGVkLWVkZ2UlMjIlMkMlMjJ0eXBlJTIyJTNBJTIyc21vb3Roc3RlcCUyMiUyQyUyMnNvdXJjZSUyMiUzQSUyMm5vZGUtMTAxMyUyMiUyQyUyMnRhcmdldCUyMiUzQSUyMm5vZGUtMTAxNCUyMiUyQyUyMmlkJTIyJTNBJTIyeHktZWRnZV9fbm9kZS0xMDEzLW5vZGUtMTAxNCUyMiU3RCUyQyU3QiUyMnN0eWxlJTIyJTNBJTdCJTIyc3Ryb2tlV2lkdGglMjIlM0EyJTJDJTIyc3Ryb2tlJTIyJTNBJTIyJTIzMDAwJTIyJTJDJTIyc3Ryb2tlRGFzaGFycmF5JTIyJTNBJTIyNSUyQzUlMjIlN0QlMkMlMjJjbGFzc05hbWUlMjIlM0ElMjJhbmltYXRlZC1lZGdlJTIyJTJDJTIydHlwZSUyMiUzQSUyMnNtb290aHN0ZXAlMjIlMkMlMjJzb3VyY2UlMjIlM0ElMjJub2RlLTEwMTQlMjIlMkMlMjJ0YXJnZXQlMjIlM0ElMjJub2RlLTEwMTYlMjIlMkMlMjJpZCUyMiUzQSUyMnh5LWVkZ2VfX25vZGUtMTAxNC1ub2RlLTEwMTYlMjIlN0QlMkMlN0IlMjJzdHlsZSUyMiUzQSU3QiUyMnN0cm9rZVdpZHRoJTIyJTNBMiUyQyUyMnN0cm9rZSUyMiUzQSUyMiUyMzAwMCUyMiUyQyUyMnN0cm9rZURhc2hhcnJheSUyMiUzQSUyMjUlMkM1JTIyJTdEJTJDJTIyY2xhc3NOYW1lJTIyJTNBJTIyYW5pbWF0ZWQtZWRnZSUyMiUyQyUyMnR5cGUlMjIlM0ElMjJzbW9vdGhzdGVwJTIyJTJDJTIyc291cmNlJTIyJTNBJTIybm9kZS0xMDE0JTIyJTJDJTIydGFyZ2V0JTIyJTNBJTIybm9kZS0xMDAxJTIyJTJDJTIyaWQlMjIlM0ElMjJ4eS1lZGdlX19ub2RlLTEwMTQtbm9kZS0xMDAxJTIyJTdEJTJDJTdCJTIyc3R5bGUlMjIlM0ElN0IlMjJzdHJva2VXaWR0aCUyMiUzQTIlMkMlMjJzdHJva2UlMjIlM0ElMjIlMjMwMDAlMjIlMkMlMjJzdHJva2VEYXNoYXJyYXklMjIlM0ElMjI1JTJDNSUyMiU3RCUyQyUyMmNsYXNzTmFtZSUyMiUzQSUyMmFuaW1hdGVkLWVkZ2UlMjIlMkMlMjJ0eXBlJTIyJTNBJTIyc21vb3Roc3RlcCUyMiUyQyUyMnNvdXJjZSUyMiUzQSUyMm5vZGUtMTAxNSUyMiUyQyUyMnRhcmdldCUyMiUzQSUyMm5vZGUtMTAwMCUyMiUyQyUyMmlkJTIyJTNBJTIyeHktZWRnZV9fbm9kZS0xMDE1LW5vZGUtMTAwMCUyMiU3RCUyQyU3QiUyMnN0eWxlJTIyJTNBJTdCJTIyc3Ryb2tlV2lkdGglMjIlM0EyJTJDJTIyc3Ryb2tlJTIyJTNBJTIyJTIzMDAwJTIyJTJDJTIyc3Ryb2tlRGFzaGFycmF5JTIyJTNBJTIyNSUyQzUlMjIlN0QlMkMlMjJjbGFzc05hbWUlMjIlM0ElMjJhbmltYXRlZC1lZGdlJTIyJTJDJTIydHlwZSUyMiUzQSUyMnNtb290aHN0ZXAlMjIlMkMlMjJzb3VyY2UlMjIlM0ElMjJub2RlLTEwMTYlMjIlMkMlMjJ0YXJnZXQlMjIlM0ElMjJub2RlLTEwMDIlMjIlMkMlMjJpZCUyMiUzQSUyMnh5LWVkZ2VfX25vZGUtMTAxNi1ub2RlLTEwMDIlMjIlN0QlMkMlN0IlMjJzdHlsZSUyMiUzQSU3QiUyMnN0cm9rZVdpZHRoJTIyJTNBMiUyQyUyMnN0cm9rZSUyMiUzQSUyMiUyMzAwMCUyMiUyQyUyMnN0cm9rZURhc2hhcnJheSUyMiUzQSUyMjUlMkM1JTIyJTdEJTJDJTIyY2xhc3NOYW1lJTIyJTNBJTIyYW5pbWF0ZWQtZWRnZSUyMiUyQyUyMnR5cGUlMjIlM0ElMjJzbW9vdGhzdGVwJTIyJTJDJTIyc291cmNlJTIyJTNBJTIybm9kZS0xMDAyJTIyJTJDJTIydGFyZ2V0JTIyJTNBJTIybm9kZS0xMDE1JTIyJTJDJTIyaWQlMjIlM0ElMjJ4eS1lZGdlX19ub2RlLTEwMDItbm9kZS0xMDE1JTIyJTdEJTJDJTdCJTIyc3R5bGUlMjIlM0ElN0IlMjJzdHJva2VXaWR0aCUyMiUzQTIlMkMlMjJzdHJva2UlMjIlM0ElMjIlMjMwMDAlMjIlMkMlMjJzdHJva2VEYXNoYXJyYXklMjIlM0ElMjI1JTJDNSUyMiU3RCUyQyUyMmNsYXNzTmFtZSUyMiUzQSUyMmFuaW1hdGVkLWVkZ2UlMjIlMkMlMjJ0eXBlJTIyJTNBJTIyc21vb3Roc3RlcCUyMiUyQyUyMnNvdXJjZSUyMiUzQSUyMm5vZGUtMTAwNCUyMiUyQyUyMnRhcmdldCUyMiUzQSUyMm5vZGUtMTAxNiUyMiUyQyUyMmlkJTIyJTNBJTIyeHktZWRnZV9fbm9kZS0xMDA0LW5vZGUtMTAxNiUyMiU3RCUyQyU3QiUyMnN0eWxlJTIyJTNBJTdCJTIyc3Ryb2tlV2lkdGglMjIlM0EyJTJDJTIyc3Ryb2tlJTIyJTNBJTIyJTIzMDAwJTIyJTJDJTIyc3Ryb2tlRGFzaGFycmF5JTIyJTNBJTIyNSUyQzUlMjIlN0QlMkMlMjJjbGFzc05hbWUlMjIlM0ElMjJhbmltYXRlZC1lZGdlJTIyJTJDJTIydHlwZSUyMiUzQSUyMnNtb290aHN0ZXAlMjIlMkMlMjJzb3VyY2UlMjIlM0ElMjJub2RlLTEwMTYlMjIlMkMlMjJ0YXJnZXQlMjIlM0ElMjJub2RlLTEwMTQlMjIlMkMlMjJpZCUyMiUzQSUyMnh5LWVkZ2VfX25vZGUtMTAxNi1ub2RlLTEwMTQlMjIlN0QlNUQlMkMlMjJ2ZXJzaW9uJTIyJTNBMSU3RA%3D%3D"
  width="100%"
  height="400"
  style={{ border: "1px solid #ccc", borderRadius: "8px" }}
  allowFullScreen
></iframe>

### Organisatorische und methodische Begleitung
Zur Umsetzung wurden Methoden eingesetzt, um den aktuellen Datenerfassungsprozess zu durchdringen sowie Bedarfe und Lösungswege zu diskutieren und zu erproben. 

- Workshops mit dem Bezirksamt Neukölln zur Analyse des Ist-Zustands und Entwicklung von Bedarfen mithilfe der Methoden *Blueprint* und [Entwicklungsmatrix](https://www.oeffentliches-gestalten.de/buch/vorbereiten/ist-zustand-betrachten) 
- Durchführung eines Experteninterviews mit einer Stadtteilkoordinatorin als Schlüsselakteurin, Betroffene und Power-Userin sowie Präsentation des Erfassungsprozesses bei potenziellen Datennutzenden im Bezirksamt Neukölln
- Entwicklung eines umfangreichen Datenmodells für das standardisierte Erfassen der Informationen.
- Testphase und kontinuierliche Iteration des Datenerfassungsprozesses mit der OESPK
- Abstimmung der Diagrammtypen für das Dashboard sowie Rückkopplung und Schärfung der verwendeten Kategorien mit der OESPK und den Stadtteilkoordinationen, um die Aussagekraft der Daten zu verbessern.


### Zentrale Erkenntnisse
Ein entscheidender Erfolgsfaktor des Projekts war die konzeptionelle Vorarbeit der Daten- und Regionalkoordination der OESPK für ein Datenmodell. Dieses Datenmodell legt klare Feldnamen und Feldtypen fest und bildet so die Grundlage für die Umsetzung des Formulars in Appsmith. Beim iterativen Aufbau des Formulars wurden auftretende Hürden oder Unklarheiten immer wieder mit der Daten- und Regionalkoordination der OESPK gespiegelt und gelöst. Auch die zu Beginn eingesetzten Methoden, um den bisherigen komplexen Erfassungsprozess zu skizzieren und Bedarfe abzuleiten hat sich als wichtige Vorarbeit herauskristallisiert. So konnten zu Beginn des Projekts Bedarfe und Ziele erarbeitet und ein Minimum Viable Product (MVP) definiert werden. 

Die Erfahrungen aus der Umsetzung mit Postgres, Appsmith, Masterportal und Superset liefern wichtige Erkenntnisse für den gesamten Data Hub-Prototypen:

- Appsmith eignet sich nur eingeschränkt für komplexere Formulare und Anwendungen. Die Low-Code-Plattform ist in der Pflege und Weiterentwicklung vergleichsweise aufwendig, da Änderungen überwiegend über das User-Interface (UI) vorgenommen werden müssen und dadurch viele manuelle Klicks erforderlich sind. Eine Wiederverwendung oder Erweiterung für weitere Projekte gestaltet sich schwierig, da Appsmith stark auf die visuelle Oberfläche ausgerichtet ist und keine effiziente, codebasierte Weiterentwicklung ermöglicht. Dadurch ist die Lösung langfristig weniger flexibel und aufwendiger zu warten.

- Sehr einfache Formulare lassen sich in Appsmith eventuell auch ohne tiefere Programmierkenntnisse erstellen. In der Praxis sind sie dennoch notwendig, denn die meisten Anwendungsfälle erfordern eine Vielzahl an Anpassungen und Logik. Dadurch relativiert sich der *No-/Low-Code-Vorteil*, da man für realistische Projekte meist doch Entwicklerexpertise benötigt.

- Perspektivisch könnten sich Konventionen und Best Practices für Appsmith etablieren, sodass Code-Snippets und Komponenten besser wiederverwendet werden können. Zudem besteht die Möglichkeit, in Zukunft KI-Tools zu nutzen, um die Erstellung und Anpassung von Appsmith-Anwendungen zu unterstützen. Allerdings steht dieser Ansatz noch am Anfang und kann aktuell den Entwicklungsaufwand nur begrenzt reduzieren.

- Ein weiterer wichtiger Aspekt ist die Einführung klarer Konventionen beim Aufsetzen der PostgreSQL-Datenbank. Dazu wurde ein internes How-to erstellt, das unter anderem Regeln zur Namensgebung, zur Ablage von Metadaten sowie zu Datenstrukturen und Speicherformaten definiert. Es ist entscheidend, bereits zu Beginn ausreichend Zeit in die Planung der Datenbankarchitektur zu investieren, um spätere Anpassungen zu vermeiden und eine konsistente sowie wartbare Datenbasis sicherzustellen.

- Das Masterportal eignet sich sehr gut als Ergänzung zur Erfassung von Geodaten. Allerdings wäre es sinnvoll, zusätzlich Zeit zu investieren, um das übernommene Plugin insbesondere im Hinblick auf UI und UX weiter zu optimieren. Dadurch ließe sich die Bedienbarkeit verbessern und der Workflow für Nutzende noch effizienter gestalten.

- Die Aussagekraft von Dashboards ist nur so gut wie die zugrundeliegenden Kategorien. So wurden viele Informationen von den Stadtteilkoordinationen unter der Kategorie „Sonstiges“ eingetragen, was wiederum zu Informationsverlusten führte, die durch eine Nachschärfung der Kategorien behoben werden konnten.


### Status Quo

Seit Anfang 2026 wenden die Stadtteilkoordinationen die entwickelte Lösung im Data Hub Berlin an. Ende 2026 wurden die erfassten Daten in zunächst internen Dashboards in [Superset](/docs/bausteine/2_3_datenvisualisierung/Superset) visualisiert. Die OESPK wird perspektivisch die Dashboards pflegen und bei Bedarf weiterentwickeln. Offen sind noch die halbjährliche Veröffentlichung der Daten als Open Data im Berliner Open-Data-Portal sowie die Kommunikation der Dashboards nach außen.

Als Pilotprojekt ist der Datenerfassungsprozess der Akteure im Sozialraum anschlussfähig an die übrigen 11 Bezirke im Land Berlin sowie weitere Projekte der Verwaltung, in denen die Eingabe und Verwaltung von verwaltungsexternen Daten im Mittelpunkt stehen. Mit dem Bezirk Treptow-Köpenick laufen bereits Gespräche über eine Übernahme des Neuköllner Vorgehens, die 2027 fortgesetzt werden sollen.

</div>
