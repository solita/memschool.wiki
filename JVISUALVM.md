JDK:n mukana tulee jvisualvm niminen pikku ohjelma, jolla pystyy monitoroimaan JVM:ää yllättävänkin kattavasti. Ei siis ole tarvetta välttämättä etsiä kolmannen osapuolen tuottamaa monitorointisoftaa - niistä on toki aivan varmasti hyötyä. Jvisualvm on ikäänkuin parannettu versio jconsolesta.

Jvisualvm:n saa käyntiin mäkeillä ja linuxeilla ihan vaan:

```
$ jvisualvm 
```

Jonka jälkeen gui-hirvityksen pitäisi käynnistyä. Valitettavasti en suoraan osaa sanoa, kuinka Windowsin kanssa pitäisi toimia, mutta olettaisin, että JDK:n sisuksista löytyy sopiva executable.

[[https://github.com/juhofriman/memschool/blob/master/wiki-images/jvisualvm-1.png|alt=octocat]]

Pyörivän jvm-prosessin monitorointi on niinkin yksinkertaista, että käynnistät prosessin ja avaat jvisualvm:n listauksesta halutun prosessin. Softa osaa siis lähes maagisesti haistella koneella pyörivät jvm-instanssit. Huomaa, että prosessin on oltava pitkäaikainen siten, ettei se vaan sammu esim. sekunnin jälkeen käynnistyksestä.

[[https://github.com/juhofriman/memschool/blob/master/wiki-images/jvisualvm-2.png|alt=octocat]]

Jvisualvm:ään saa asennettua myös plugareita joista ainakin VisualGC on suositeltava. Asennus onnistuu yksinkertaisesti Tools -> Plugins -> Available Plugins -> tsekkaa Visual GC

VisualGC tuo hienon muistimonitorointitabin josta näkee kun CG ajautuu jne. Screenshotissa ei näy mitään erityisen mielenkiintoista, mutta you get the idea.

[[https://github.com/juhofriman/memschool/blob/master/wiki-images/jvisualvm-3.png|alt=octocat]]

