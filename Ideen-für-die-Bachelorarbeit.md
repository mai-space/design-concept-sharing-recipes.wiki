## Zusammenarbeit in Branches
* Es gibt einen Main Branch 
* Commits auf Main sind gesperrt
* Es wird im Developbranch gearbeitet
* Dieser wird als Release in den Main Branch gemerged (squashed)
* Darauf hin wird der Dev Branch geschlossen und neu geöffnet vom Main Branch erstellt
* Vom Dev Branch aus können Feature/ Bugfix/ Task/ Branches geöffnet werden nach dem Schema:
    * Feature/ISSUE-NR-Beschreibung-mit-Bindestrichen zum Beispiel
    * Feature/42-Add-button-align-options
* Diese Branches werden wieder in den Dev branch squash gemerged
* Ein Merge von Dev auf Live bedeutet immer ein Release - nie unvollständig

## Versions Tags
Jede Version erhält einen Zutatennamen, zum Beispiel
* v1.3 - Basilikum

## Deployment (Blue Green)
* Es gibt 4 Umgebungen
    * Local
    * Dev
    * Live
    * Backup
* Gearbeitet wird in Local 
* Der Dev Branch wird auf Dev deployed bei einem Commit, Neueröffnung oder Merge
* Der Main branch wird auf Live deployed bei einem Merge (squashed)
* Wird auf Live deployed wird ein Backup erstellt und auf Backup Deployed, das bisherige Backup wird mit einem Datum/Nummer versehen und archiviert
* Da Main jetzt zum neuen Dev wird, wird auch die Datenbank von Main erneut für Dev kopiert und für die lokale Entwicklung genutzt.

## Pull-Request Stategie:
* The perfect commit
* Fast Forward merge eines PRs
* [WIP][FEATURE][TASK][BUGFIX] A strong commit message
    Tasks:
    * xy
    * xy
    * xy
  
    Refs: #41

## Zusammenarbeit mit Issues
* Gearbeitet wird in Sprints
* Issues werden priorisiert

## Code Prinzipien
### Stylesheets
* 01-settings 
    * Übergeordnete Sachen: Variablen, Font Definitionen, Color Definitionen
* 02-mixins 
    * Tools, Funktionen, Mixins 
* 03-generic 
    * Definitionen von Resets, Farben, Font-Faces, Abstände, Helper solche Sachen. 
* 04-atoms 
    * HTML Elemente(h1, img), Default Styling
* 05-molecules 
    * Klassenbasierte Selektoren
* 06-organisms 
    * Spezifische UI Komponenten 
* 07-templates 
    * Overrides für spezifische Content Elemente/Templates. 
* 08-utilities 
    * Helper, Aspect Ratios, Textausrichtungen, usw
* 09-vendor 
    * Frameworks, Bibliotheken //Aufteilen im Falle von Bootstrap 
* _shame.scss 
    * Nutz sie bitte nicht… !important
* default.scss 
    * Import von allen oberen Dateien 
#### Compiled to
* core.css
* print.css
### Javascript
* libaries
    * contains third party scripts
* libaries-extensions
    * contains any custom implementations for the third party scripts that may be required to work with the design system.
* main
    * contains code used on most/all pages.
### Andere Patterns
#### Atomic Design Methodology
* Atoms
* Molecules
* Organisms
* Templates
* Pages
