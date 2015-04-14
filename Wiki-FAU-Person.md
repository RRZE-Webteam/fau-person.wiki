Zunächst muss das dazugehörige und seit 13.4.2015 von Karin bereitgestellte **Plugin** installiert werden, falls noch nicht geschehen. 
Das geht so: 
1. Unter Themes/Theme Options/Erweitert: Häckchen deaktivieren (4. von oben)
1. Neues Plugin unter Plugins installieren.

**Folgendes gilt es zu beachten:**
* Wird einmal eine Person oder ein Formular erstellt, wird ein so genannter Slug generiert, ein Schnipsel aus dem Link, der dabei auch generiert wird. Das sieht man unter dem Titel in dem Link (auch Permalink genannt). Dieses Slug ist wichtig für den Shortcode, um einen Ansprechpartner auf einer Seite oder einem Beitrag o. ä. einzubinden. 
* Wird nun der Name verändert, so ändert sich NICHT der Slug, der ja immer noch wichtig ist ´, um diese Person mit dem geänderten Namen einzubinden. (Ggf muss der Titel gar nicht verändert werden, denn der Name wird aus dem Formular selbst gezogen (Name; Vorname).
* Der Slug kann manuell einfach verändert werden (Klick darauf). Das ist von Relevanz, wenn der Permalink benutzt wird, denn da steht dann ggf. noch der alte Name, was verwirrend sein kann. 
* Noch WICHTIGER als der Slug ist die ID der Seite. Um diese herauszufinden, klickt man auf den Permalink und setzt den Cursor ganz ans Ende. Dort steht dann mal eine Zahl. Diese ist die ID der Seite (Person). Man sieht sie auch in der URL oben auf der Seite selbst. 
* ein SHORTCODE kann sowohl mit Slug als auch mit der ID verlässlich generiert werden, denn sowohl ID als auch SLUG werden immer auf der Seite angezeigt. Am sichersten ist die ID, denn diese wird NIE verändert, egal welche Änderung man an dem Formular vornimmt. Wie oben beschrieben, können sich Slug und Titel jedoch ändern. 
* Der Shortcode sieht dann folgendermaßen aus: [person id="Id der Seite"] ODER [person slug="SLUG"] Ein Slug hat meist die Form "max-mustermann"
* Der Shortcode kann so überall und in jedes beliebige Feld eingefügt werden. 
