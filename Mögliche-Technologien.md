# [⚠️WIP⚠️] 
### [💾 IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)
* Vorteile: Kann Daten speichern und alle Operationen einer Normalen Datenbank mit Ausnahme von LIKE Operationen.
* Nachteile: Wird auch geleert wenn der Nutzer einen Request macht oder die PWA deinstalliert -> Eine DB auf dem Smartphone ist nur begrenzt die Lösung des Problems... Das Importieren und Exportieren von Rezepten würde dem Nutzer jedoch zusätzlich die Möglichkeit bieten Rezepte zu verwahren und einen präferierten Service als Backup Lösung zu nutzen.

***

### [💾 CushionDB](https://cushiondb.github.io/)
* Vorteile: Ausgelegt auf die Synchronierung verschiedener Clients mit einem Server.
* Nachteile: Nicht ganz der Use-Case den wir im Sinn haben. Jedoch könnten die angegebenen Architekturmodelle und deren Erklärung eine wichtige Lesson für die kommende Entwicklung sein.

***

### [💾 PWA als alternative zu WebApps](https://cs.uni-paderborn.de/fileadmin/informatik/fg/mci/Masterarbeiten/2018/MA__Ackermann_Eugen__Sander__Nicolas.pdf)
* Vorteile: 
* Nachteile:

***

### [💾 RxDB](https://expressflow.com/blog/posts/best-storage-for-web-apps)
* Vorteile: Optimiert für Reactive Web Apps und unterstützt Couch und Indexed DB
* Nachteile: Wie in dem Artikel angegeben bietet nur Chrome die Möglichkeit mehr als 1GB Daten zu speichern... Sub-optimal für eine ganze App.

***

### [💾 IDB-keyval](https://blog.logrocket.com/offline-storage-for-pwas/)
* Vorteile: Baut auf IndexedDB auf und bietet den Comfort von LocalStorage. Zusätzlich bietet IDB-keyval auch noch Asynchrone Funktionen. yey.
* Nachteile: -

***

### [💾 Firestore](https://dev.to/paco_ita/break-the-cache-api-limits-in-our-pwa-oo3)
* Vorteile: Sorgt von Haus aus dafür dass alle User den selben Stand haben, last write wins. Und ich hab damit schon gearbeitet.
* Nachteile: Google... Davon wollen wir ja weg.

***

### [💾 Couch und PouchDB](https://entwickler.de/online/development/offlinemodus-progressive-web-apps-579874341.html)
* Vorteile: Synchronisieren auch von Haus aus und sind von Google aber von IndexedDb abhängig.
* Nachteile: Bisher hab ich ein paar Mal gelesen dass die beiden in Javascript geschrieben und recht umfassend sind.

***

### [linktext](linkurl)
* Vorteile:
* Nachteile:

***

### [🔔 Pushy](https://pushy.me/)
* Vorteile: Push Notifications ohne Google und eine weitverbreitete Lösung.
* Nachteile: - 

***

### [✉️ freedomjs](https://github.com/freedomjs/freedom)
* Vorteile:
* Nachteile:

***

### [✉️ peerjs](https://github.com/peers/peerjs)
* Vorteile:
* Nachteile:

***

