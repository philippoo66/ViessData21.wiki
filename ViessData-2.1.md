Welcome to the ViessData21 Wiki!

Zunächst möchte ich mich ganz herzlich bei allen bedanken, die die hervorragende Arbeit geleistet haben, auf der ich aufsetzen konnte - Chris für das ViessData 2.0, allen, die die Kommunikation und die unterschiedlichen Protokolle 'rausgesnifft' haben, und auch denen, die die Datenpunkte in Erfahrung gebracht haben!

Obwohl inzwischen seit ein paar Jahren die Geräte mit Optolink Schnittstelle durch die E3 Gerätegeneration ersetzt wurden, gibt es noch so einige, die ViessData benutzen. So wie ich auch, weil ich meine Heizung auf keinen Fall in's Internet stelle und dann irgendwer auch noch ohne mein Wissen dran rumstellt und meine ganzen ja auch nicht ganz unpersönlichen Daten 24/7 mitschreibt.

Also habe ViessData noch mal etwas überarbeitet. Von aussen sieht man nicht viel, aber im Inneren hat sich schon einiges getan. Das Wichtigste ist wahrscheinlich die Umstellung auf die gekapselte asynchrone Kommunikationsbibliothek OptoLinkCommAsyncLib.dll und damit die Entflechtung von Applikation und Kommunikation, wordurch ein erheblich saubereres Betriebsverhalten möglich wurde.  

Die OptoLinkCommAsyncLib.dll könnt ihr übrigens auch in eure Tools einbauen, dazu wird es demnächst noch ein eigenes Projekt geben. Das sind jedenfalls so schöne Funktionen wie ReadData(addr, len), WriteData(addr, data[]) oder Read2ByteValue(addr), Write1ByteValue(addr, val) drin. 

Einfach Port öffnen, ggf. noch 300er Protokoll aktivieren und loslesen/schreiben. Keine Gedanken um irgendwelchen flow control, timing, COM port, Bits und Bytes und so. Die Kommunikation ist gequeuet, d.h. man kann sie lustig befeuern mit Kommunikationsrequests und alles wird der Reihe nach abgearbeitet, inklusive Delay um die Steuerung nicht zu überfordern.

      




