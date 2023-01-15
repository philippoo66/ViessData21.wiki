Welcome to the ViessData21 Wiki!

Zunächst möchte ich mich ganz herzlich bei allen bedanken, die die hervorragende Arbeit geleistet haben, auf der ich aufsetzen konnte - Chris für das ViessData 2.0, allen, die die Kommunikation und die unterschiedlichen Protokolle 'rausgesnifft' haben, und auch denen, die die Datenpunkte in Erfahrung gebracht haben!

Obwohl inzwischen seit ein paar Jahren die Geräte mit Optolink Schnittstelle durch die E3 Gerätegeneration ersetzt wurden, gibt es noch so einige, die ViessData benutzen. So wie ich auch, weil ich meine Heizung auf keinen Fall in's Internet stelle und dann irgendwer auch noch ohne mein Wissen dran rumstellt und meine ganzen ja auch nicht ganz unpersönlichen Daten 24/7 mitschreibt.

Also habe ViessData noch mal etwas überarbeitet. Von aussen sieht man nicht viel, aber im Inneren hat sich schon einiges getan. Das Wichtigste ist wahrscheinlich die Umstellung auf die gekapselte asynchrone Kommunikationsbibliothek OptoLinkCommAsyncLib.dll und damit die Entflechtung von Applikation und Kommunikation, wordurch ein erheblich saubereres Betriebsverhalten möglich wurde.  

Die OptoLinkCommAsyncLib.dll könnt ihr übrigens auch in eure Tools einbauen, dazu wird es demnächst noch ein eigenes Projekt geben. Das sind jedenfalls so schöne Funktionen wie ReadDataA(addr, len), WriteDataA(addr, data[]) oder Read2ByteValueA(addr), Write1ByteValuA(addr, val) usw. drin. 

Einfach Port öffnen, ggf. noch 300er Protokoll aktivieren und loslesen/schreiben. Keine Gedanken um irgendwelchen flow control, timing, COM port, Bits und Bytes und so. Die Kommunikation ist gequeuet, d.h. man kann sie lustig befeuern mit Kommunikationsrequests und alles wird der Reihe nach abgearbeitet, inklusive Delay um die Steuerung nicht zu überfordern.

Was ist jetzt neu an Version 2.1

* - Werte schreiben funktioniert jetzt explizit per Enter Taste, es gibt eine Rückmeldung bezüglich der erfolgreichen Durchführung.
* - Das ganze 'lese_alles_zweimal' ist Vergangenheit. Es wird alles gelesen a) am Anfang und b) wenn man den entsprechenden Knopf oben links drückt (dazu muss VD verbunden sein) - dann aber auch definitiv und unmittelbar (ist aber gegen das zyklische Lesen verriegelt und andersrum).
* - Die Kommunikation / der COM Port wird geöffnet durch den Startknopf und beendet durch den Stopknopf (gleicher Knopf wie gehabt).
* - In der Liste können Werte jetzt auch einzeln gelesen und neuerdings auch geschrieben werden. Hierbei ist Bedacht angesagt, man muss den zu schreibenden Raw Wert angeben, und es wird nicht geprüft, ob der Wert überhaupt geschrieben werden darf u.s.w. (wie gesagt, V2.1 ist nur eine Zwischenlösung).
* - ViessData 2.1 funktioniert auch mit den alten Geräten mit KW Protokoll (ich meine, das ging in der 2.06 nicht). Datenpunkte müssen natürlich ggf angepasst werden und die hard-programmierten Sachen funktionieren ggf nicht, aber die Liste auf alle Fälle.
* - csv Dateien werden bei Konfigurationsänderungen nicht mehr überschrieben, sondern die zu Ersetzende unbenannt. Aufgezeichnete Daten gehen so nicht mehr verloren.
* - noch so Kleinigkeiten wie Behandlung der Dezimaltrennzeichenproblematik, Betriebssystem(un)abhängige Bildung der Datei-Pfade, ...
* - sauberes, stabiles Beenden/Schliessen des Programms
* - Durch die 'Entflechtung' der Kommunikation von der Oberflächenbehandlung sind Anpassungen und 'Tweaks' jetzt viel einfacher.

       




