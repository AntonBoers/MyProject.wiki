Det første du gør når du skal sætte starte med at programmere en Android App er, at installere Eclipse.

Gå ind på Eclipse hjemmeside: https://eclipse.org/home/index.php
![](http://i.imgur.com/B5NBf8D.png)
Tryk på den store orange knap oppe i højre hjørne, hvor der står "Download"

![](http://i.imgur.com/3qR0HS2.png)

Du skal installere det der hedder "Eclipse Installer". I midten af hjemmesiden vil der være en boks,
hvor der står "Try the Eclipse Installer". Lidt under den vil der vær en sort streg,
hvor diverse styresystemer. Vælg dit styresystem, som du bruger og tryk på 32-bit hvis du har et 
32bit system ellers tryk på 64bit hvis du har et 64bit system
![](http://i.imgur.com/8VhoIcg.png)
Du skal nu vælge hvor du gerne vil installere Eclipse Installer fra. Vælg den download hvor der
står "IBM" og tryk på deres download button
![](http://i.imgur.com/yMNc30N.png)
Hvis du bruger browseren Chrome vil du nu se at den downloader "Eclipse Installer" nede i venstre
hjørne. Når den er færdig trykker du på Eclipse Installer ikonet.
![](http://i.imgur.com/dLqyadp.png)
Eclipse Installer er nu åbnet og den spørger dig, hvilken type Eclipse du vil installere
Vi skal programmere i Java, så tryk der hvor der står Eclipse IDE for Java Developers
![](http://i.imgur.com/LLe9KGz.png)
Tryk på den orrange knap for at installere Eclipse
![](http://i.imgur.com/tsOMN7w.png)

![](http://i.imgur.com/HTfZhRd.png)
Eclipse er nu færdig med at installere! Tryk på Launch for at åbne Eclipse
![](http://i.imgur.com/mMZ4aYq.png)


Eclipse vil vise sit start ikon og derefter spørge dig hvor dit "workspace" skal ligge
Dit workspace er stedet hvor alle dine projekter i Eclipse kommer hen.
![](http://i.imgur.com/dmYOOQQ.png)


![](http://i.imgur.com/04XBsgW.png)
Vælg dit workspace eller behold der hvor Eclipse har sat det og tryk OK
![](https://i.gyazo.com/f75ba50804e81f421c798c15449ccf0f.png)
Når du har åbnet Eclipse, så gå op øvers og hover din mus over 'Help' og tryk på Install New Software
![](http://i.imgur.com/5AwzkRM.png)
Et popup vindue komemr nu op med titlen "Avaible Software. Tryk på den øverste "Add.." knap

![](http://i.imgur.com/G7WOZ1Q.png)
Et nyt lille popup vindue popper op som spørger efter et navn og URL.
Under navn skriv "Android SDK"
Under lokation skriv: "https://dl-ssl.google.com/android/eclipse/" - dette henviser til det sted,
hvor Eclipse vil downloade de nødvendige filer til Android Development
Tryk OK når du har udfyldt felterne

![](http://i.imgur.com/Mw4YVDq.png)
Et nyt punk ved navn 'Developer Tools' er nu kommet frem. Sæt et check ved boxen til venstre for
Developer tools og tryk derefter Next allerenederst i vinduet.

![](https://i.gyazo.com/82e8547aced22174157bbd4a01665b0b.png)
Eclipse vil nu installere de nødvendige filer.
![](https://i.gyazo.com/88fe9c6fda080a0c57e95edc972f27b1.png)
Når Eclipse er færdig med at installere de nødvendige filer vil den vise dig Terms of the license Agreement
Sæt et check i I accept og tryk Finish

![](https://i.gyazo.com/c278aaf35cf6911c41d6c37f20219673.png)
Den vil nu installere det hele færdigt
![](https://i.gyazo.com/b08bc3108c4d492fbd3cfd32761318df.png)
Eclipse er færdig med at installere det hele og har brug for at blive genstartet
for at ændringer kan tage effekt. Tryk Yes og Eclipse vil genstarte af sig selv
![](https://i.gyazo.com/027af789e977195695e0459ebc0368a6.png)
Når Eclipse har startet fuldt op igen, så kig oppe i Venstre hjørne efter File. efter en lille
grøn alien og en hvid pil ikon. Tryk på dette ikon.
![](http://i.imgur.com/PRpNyF0.png)
Nu vil Android SDK Manager komme frem, som vi skal bruge til at installere de nyeste android
versioner og tools som vi skal bruge. 
![](http://i.imgur.com/PLNzULo.png)
Select Tools, Tools(Preview Channel), og skroll ned og select også Extras.
![](http://i.imgur.com/cHTzppz.png)
Tryk derefter Install X packages.
![](http://i.imgur.com/1yEFamM.png)
Eclipse vil nu installere dem for dig. Når den er færdig med at installere kan du lukke
vinduet ned.
![](http://i.imgur.com/9JKsx4B.png)
Gå hen på File og så derefter Other..

![](http://i.imgur.com/ZDzsG6e.png)
En Select Wizard vil komme frem som vil spørge dig hvad type fil du vil lave.
I vore tilfælde er det Android Application Project. Tryk på Android Application Project
og derefter tryk på Next
![](http://i.imgur.com/WX12bxW.png)
Nu vil vinduet ændre sig til indstillinger i vores Android Application Project.
Default indstillinger på denne side behøver du ikke at ændre, så du skal trykke Next
![](http://i.imgur.com/CMFJaSZ.png)
På denne side skal du skrive dit apps navn. I dette eksempel hedder den testApp
Under Project Name skal du navnet på dit projekt. I dette eksempel hedder projektet ProjektTestApp
I Package name skal du skrive noget man bedst kan beskrive som en nøgle. Den hedder det samme konstant
og bruges til at se, at forskellige versioner af din applikation stadig er "den samme applikation"

Det er en god idé at bruge x.x.projekt-navn

I dette eksempel hedder Package name test.projekt.projekttestapp

Under dette vil der være en sektion med hvad for en minimum android version din app vil understøtte.
Dette kan du bar lade være som det er, det behøver du ikke at ændre. Alt det andet behøver du heller
ikke at ændre. 

Tryk derefter Next. 
![](https://i.gyazo.com/71674fd3f37b38538a060e3e35907042.png)
På denne side skal du bare trykke Next. Den vil give din app et android alien ikon
Tryk Next
![](https://i.gyazo.com/099e9ab999902badd98182313c0e35ca.png)
Denne side er hvordan den første skærm/side i din app skal se ud. du kan vælge imellem forskellige udseender,
men i dette eksempel vælger vi Blank Activity som var valgt til at starte med og trykker Next
![](https://i.gyazo.com/5a1ecda09d218e75d5c5d07bfd9e1578.png)Her kan du vælge hvad filen som styrer appen's side/skærm skal hedde. Det er bedst bare at lade 
være med at ændre det og trykke Next
![](https://i.gyazo.com/8c76b0d9037cf0112f5dab714b23f209.png)
Tryk Finish.

Du har nu fået lavet dit første android projekt