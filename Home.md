[![forthebadge](https://forthebadge.com/images/badges/you-didnt-ask-for-this.svg)](https://forthebadge.com) [![forthebadge](https://forthebadge.com/images/badges/powered-by-responsibility.svg)](https://forthebadge.com) [![forthebadge](https://forthebadge.com/images/badges/makes-people-smile.svg)](https://forthebadge.com)
## Willkommen
![Developer greeting](https://media.giphy.com/media/WtTnAfZn6aVJfBzlN3/giphy.gif)

***

![Code on a Computer](https://media.giphy.com/media/xVRRDVP6lqtNQJrzN7/giphy.gif)
### Über das Projekt
Datenschutz, Privatsphäre, Verschlüsselung. Aktuelle Probleme, die die Menschen zur Zeit beschäftigen. Der alltägliche Datenverkehr wird über die großen Unternehmen ermöglicht und kontrolliert.
Wer kommunizieren will, muss das meist durch die Abwesenheit von Alternativen über die bereitgestellten Kanäle tun. Die Alternativen die es gibt, sind meist nur rudimentär implementiert oder spärlich etabliert. Sensible Daten, wie zum Beispiel persönliche Erinnerungen, werden unbedacht mit Dritten geteilt. Dabei gibt es schon längst die technologische Möglichkeit, die Kommunikation über eine verschlüsselte, von fremden Servern unabhängig zu etablieren.
Peer To Peer.
Meiner Meinung nach, eine viel zu selten genutzte Alternative im Vergleich zu traditioneller Server-Client Verbindungen.

![Whats Wrong](https://media.giphy.com/media/ihNTmVeuxt0UbPFps0/giphy.gif)
### Der Problemraum
Das Thema des Praxisprojekts soll das des Entwicklungsprojekts aufgreifen und erweitern. Dabei werde ich mich jedoch nicht sehr an den erarbeiten Inhalten orientieren. Ziel ist es zwar die Idee weiterzuentwickeln, dabei jedoch nicht wieder die selben Fehler und Irrwege zu gehen. So soll das Framework den Austausch von Rezepten über peer to peer ermöglichen und die Synchronisierung der Rezepte auf verschiedenen Endgeräten des selben als auch verschiedener Nutzer ermöglichen. Die Voraussetzung dafür ist es, ein bequemes, nutzerfreundliches Interface und ein System, welches die persistente Datenspeicherung, als auch den sicheren und von großen Unternehmen unabhängigen p2p Austausch ermöglicht.

Gerade diese Punkte wurden für der Prototypen des Entwicklungsprojekts aus Zeitgründen nicht so intensiv behandelt wie erhofft.

Daher ist dieses Mal der erste Schritt, alle notwendigen Kommunikationswege zu erfassen, so wie die Systemschwachstellen zu identifizieren, diese mit bereits bestehenden technologischen Möglichkeiten zu implementieren und auf diesem Framework, das Interface aufzubauen.

Für das Interface ist es besonders ratsam, die bereits erarbeiteten Artefakte zu prüfen und gegebenenfalls zu überarbeiten oder zu ergänzen. Darunter zählen das Domänenmodell, die Nutzermodelle, sowie die erarbeiteten UseCases und Szenarien, die sich sicherlich, mit Abwandelung des zu Grunde liegenden Systems ändern werden.

Das Problem, welches im Praxisprojekt behandelt werden soll, lässt sich in zwei Domänen aufteilen.
1. Wollen Menschen untereinander Rezepte austauschen, so gibt es bis her die Möglichkeit eine handgefertigte oder digitale Kopie mit der anderen Person zu teilen. Alternativ könnten sich beide bei gängigen Online Portalen anmelden und dort die Rezepte miteinander, jedoch auch meist mit der Welt teilen. Hier ist zwar das zu Grunde liege Ziel erreicht worden, der Austausch des Rezepts, jedoch können die Nutzer sich hier nur zwischen der Möglichkeit des öffentlichen Teilen aller Informationen oder weniger entscheiden.
Gerade in Familien ist es oftmals üblich, dass über die Jahre eine Rezeptsammlung oder gar ein Kochbuch entsteht. Dieses mit den Kindern oder Eltern zu teilen ist oft mit viel bürokratischem Aufwand verbunden, entweder muss das Handschriftliche erst digitalisiert werden oder aufwendig handgefertigte Kopien geteilt werden. Dabei geht der Charm des Erhaltens eines Rezepts der Geliebten verloren.
Nicht zu ignorieren ist auch das Problem des Entzifferns oder der Verlust sonst nur verbal weitergebender Besonderheiten an einem Rezept. Die Rezeptweitergabe erfolgt in vielen verschiedenen Kulturen auf verschiede Art und Weisen, dabei sind die Punkte die für den Erfolg der Weitergabe in der Regel die selben. 
Es gibt bestimmte Erfahrungsberichte, Tipps oder bestimmte Beschaffungen der Zutaten auf die bei der Zubereitung geachtet werden sollte. Auch die Mengenangaben führen in der Internationalen Küche hin und wieder zu zerlaufenden Keksen. So sind Mengenangaben wie eine Tasse nicht in jedem Haushalt die selbe Menge.
Das einheitliche Anlegen und über die persönlichen Kommentare erweiternde Individualisierung würde den Frust aus der Küche nehmen und den Spaß am entdecken der eigenen Kultur fördern.
Ein Rezept ist erstmal ein Rezept, jedoch kann es über die Anreicherung von Medien durch aus zum Leben erweckt werden. Das würde nicht nur den Reiz am Stöbern fördern, aber auch die Familie über geteilte Erfahrungen fördern.
2. Datenschutz ist wichtig. Bisher gibt es nur wenig Möglichkeiten, Rezepte mit Erinnerungen und Erfahrungen von unterhaltsamen Momenten mit den Engsten anzureichern und diese effizient mit besagten zu teilen. Will man öffentliche Plattformen für diese Zwecke nutzen, so muss man Abstriche bei der Privatsphäre machen. Eine suboptimale Lösung. Das Speichern besagter Rezepte verläuft meist über selbst angelegte lokale Strukturen oder auf den Servern der Giganten. Der Austausch der Daten, wenn mindestens über https gesichert, bietet Angriffspotential für dutzend weiterer Attacken. Woher weiß der Nutzer im Netz ob die Person mit der er gerade kommuniziert, dass die andere Person auch wirklich die ist, für die sie sich ausgibt. Die Organisation der Gruppen in denen Inhalte geteilt werden sollen, sollten die Nutzer selbst anlegen und verwalten können. Das würde ihnen die Freiheit geben zu entscheiden ob nur mit der Familie oder mit ganzen Religionsgemeinden Inhalte geteilt werden sollten, da hier die eigene Tradition und Kultur massiv geprägt wird. Durch die Erfahrungen des vorherigen Semesters kristallisierte sich die Komplexität von Synchronisierungsabläufen dar. Weshalb in diesem Projekt die Implementierung besondere Zusprüche an Ressourcen erhält. Nutzern soll es schließlich möglich sein, nicht nur an ein Endgerät gebunden zu sein, sondern ihre Inhalte auch auf weiteren Geräten, möglichst ohne Zeitverlust, einsehen zu können. Eine solche Anforderung beinhaltet nicht nur das Teilen von Daten, sondern auch die Verifizierung von Nutzern um vor Datenverlust an Dritte zu schützen.

![Whats Next](https://media.giphy.com/media/lPY5d1vUYBreWtF1I0/giphy.gif)
### Die Vision und das Ziel
Familien scheinen sich durch die Digitalisierung immer mehr zu zerstreuen und gemeinsame Erlebnisse scheinen mit dem Alter immer seltener zu werden. Die Wahrung dieser Erlebnisse und das Anregen neue zu erleben ist ohne Frage ein Ziel welches die Gesellschaft zum Besseren bringen würde.
Auch der Schutz des Privatem sollte weiter thematisiert werden. Alternativen zu den gängigen Kommunikationswegen sind immer wieder im Fokus der Presse.
Open Source Projekte etablieren sich oft nur in Nischen, dieses hier hätte aber das Potential weitere Projekte dieser Art anzuregen und für mehr Alternativen zu sorgen. Auch die Bereitstellung eines Sharing Services, welcher sich an Sozialen Netzwerken anlehnt, könnte durch aus das öffentliche Interesse wecken.
Die Weiterentwicklung von P2P hat das Potential weitere Entwicklungen in diesem Bereich der modernen Kommunikation anzuregen. Es ist wünschenswert die Kommunikation von den Augen neugieriger Dritte abzuwenden und für mehr nutzerorientierter Entwicklung im Web zu sorgen.
Die Implementierung ist mit viel Aufwand verbunden, leider kommt man ohne einen Broker und Provider in der Struktur des Webs nicht aus. Mein Wunsch ist es, ein Framework zu schaffen, welches die Probleme vor denen unser Team letztes Semester stand löst. Ich glaube daran das P2P ein wichtige Alternative ist und es wert ist, dass man sich mit ihr beschäftigt. Auch die Entwicklung eines Nutzerorientierten Interfaces begeistert mich und wird wahrscheinlich mich für den Rest meines Lebens begleiten.   

***
# ⚠️⚠️⚠️ WIP
![Ouf](https://media.giphy.com/media/VEcTFNFG6SJAQjcBTV/giphy.gif)
### Die Dokumentation


***

![Breath in](https://media.giphy.com/media/4Zki4FNMTtJCn85jLQ/giphy.gif)
### Das Fazit


![Feedback welcome](https://media.giphy.com/media/VeSW2dMVQg7nZURTgV/giphy.gif)