# h7-analyysi

## x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?" Laita mukaan tiedot, joilla pystyt käytännössä tekemään verkkoliikenteen analyysia, manipulointia ja purkamista.

Verkkoliikennettä voi analysoida muun muassa wiresharkilla. Tässä on muutamia prokokollia, joita voidaan analysoida:

- dns: kyselyt verkkotunnuksen nimijärjestelmälle.
- tls: Salattu liikenne, sisältää yleensä suurimman osan web-liikenteestä.
- http: salaamatonta liikennettä.
- icmp: näyttää ping pyynnöt sekä vastaukset
- arp: näyttää sen, kenelle kuuluu tämä ip-osoite
muita esimerkkejä, jos haluaa kohdistaan tiettyyn porttiin tai osoitteeseen: 
- tcp.port == 443: suodattaa pelkästää https-liikennettä
- ip.addr == 8.8.8.8 = näyttää liikentee kyseiselle verkkosivulle sisään ja ulos.
(karvinen 2026; WIL 2025)

Follow mahdollistaa eri protokollien seurannan muun muassa: tcp, udp,tls,http, https. Liikenne näyttää samanlaiselta kuin verkossa. Punainen väri kertoo asiakkaan liikenteesä palvelimelle ja sininen taas palvelimelta asiakkaalle. (Wireshark s.a)

- endpoints: Näyttää päätelaitteet, ja niiden mac-osoitteet
- I/O graps: Näyttää montako pakettia on lähetetty tiettynä ajanjaksona
- Protocol Hierarchy: Näyttää prokollakerrokset.
- tls.handshake: Näyttää tls-kättelyn, esimerkiksi `tls.handshake.type == 1` näyttää client-hello viestin, eli asiakas aloittaa tls-käyttelyn, kun taas tls.handshake.type == 2 näyttää server-hello viestit, eli serverin tls-kättelyn. (Garg 2026)
## Wlan-verkkon analyysi
Verkkoliikennettä voidaan analysoida muun muassa `airmon-ng` työkalulla, ja monitor tilan saa käyttöön komennolla

```markdown
sudo airmon-ng start wlan0
```
Kuuntelu onnistuu komennolla

```markdown
 sudo airodump-ng wlan0mon -w scan --manufacturer
```

ja tässä voidaan myös käyttää -c, jos haluaa tietyn kanavan tai --wps, jos haluaa wps-tietoja
- BSSID = wlan mac-osoite
- ESSID = langattoman verkon nimi
- STATION = asiakkaan mac-osoite

Automaattisesti purkaminen WEP:ssä toimii näin

```markdown
airmon-ng check kill
besside-ng -c haluttu kanava -b (kohteen mac-osoite) wlan2 -v
```


## URH ja rtl_433

Näillä voidaan analysoida sekä purkaa radiotaajuuksia, tässä pitää huomioda oikea näytteenotto- sekä radiotaajuus. Esimerkiksi: `foo_433.92M_2000k.cs8`
- 433.92M on radiotaajuus
- 2000k on näytteenottotaajuus

Jos käyttää URH:ta, pitää muistaa `info`, kohdasta vahtaa näytteenottotaajuus oikeaksi. sekä sen jälkeen demuloida, ja tarkista raakabittien pituus.


rtl:ssä pitää syöttää rtl_433 ja tämän jälkeen tiedostonimi.

## Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali. Analysoi se valitsemallasi työkalulla.

Käytin tehtävässä Merbanan githubia, josta löytyi valmiita testejä. Latasin ensimmäikseksi Githubista tämän tiedoston. Tiedosto on siis Citroenin autosta, ja tässä on käytetty TPMS sovellusta, joka mittaa renkaidenpainetta sekä lämpötiloja. Se antaa myös hälytyksiä näistä, jos se poikkeaa normaalitilasta.

<img width="902" height="272" alt="kuva" src="https://github.com/user-attachments/assets/7ef953fe-1f4d-49ff-9e21-622df8d94d75" />

Tämän jälkeen käytin komentoa `rtl_433 -r gfile001.cu8`, jolla sain tiedoston auki.

<img width="720" height="378" alt="kuva" src="https://github.com/user-attachments/assets/4aa153df-7a14-4b70-911c-065b052f9aab" />

- Type: TPMS tarkistaa renkaiden painetta, ja antaa näistä varoituksia, jos niissä on jotain poikkeavaa. (Rengas365)
- Temperature: kertoo lämpötilasta eli 23 celciusta
- Pressure: Renkaan paineesta 289kpa (tämä on kilopascaleja, joka on baareissa 2,89bar)
- Integrity: checksum käyttää tarkistusalgoritmiä, joka varmistaa tiedon eheyden. Jos tieto on muuttunut lähetyksen aikana --> tietoa on täten peukaloitu (geekforgeeks 2024)

Tiivistettynä tässä on kolme näytettä, ja renkaiden paine on (2,89 kpa) sekä lämpötila (23 celciusta) on pysynyt samana. Muutoksia näin lyhyessä ajassa ei ole tullut ollenkaan.





## Lähteet
- Geek for geeks 2024. Understanding Checksum Algorithm for Data Integrity. Luettavissa: https://www.geeksforgeeks.org/system-design/understanding-checksum-algorithm-for-data-integrity/. Luettu: 4.12.2026
- Garg, M. 2026. TLS 1.3 — Inside the Handshake, Byte by Byte . Luettavissa: https://ringsafe.in/academy-tls13-handshake/. Luettu: 3.12.2026.
- Wil 2025. Top 10 Wireshark Filters Every Beginner Should Know . Luettavissa: https://wininlifeacademy.com/blog/top-10-wireshark-filters/. Luettu: 3.12.2026.
- Merbanan s.a. rtl_433. Luettavissa: https://github.com/merbanan/rtl_433. Luettu: 4.12.2026
- Karvinen 2026. Wireshark - getting started. Luettavissa: https://terokarvinen.com/wireshark-getting-started/. Luettu: 3.12.2026.
- Iso-Anttila, L. s.a. Verkkoon tunkeutuminen ja tiedustelu -opintojakson esitysmateriaali Moodlessa. Haaga-Helia ammattikorkeakoulu. Luettu: 4.12.2026.
- Rengas365. Mikä on TPMS ja miten se toimii? . Luettavissa: https://www.rengas365.fi/blogi/361/mika-on-tpms-ja-miten-se-toimii. Luettu: 4.12.2026
- Wireshark. 7.2 Following Protocol Streams. Luettavissa: https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html. Luettu: 3.12.2026.
- Törmänen, J. 2026. h3 aaltoja harjaamassa. Luettavissa: https://github.com/tormanenjanne/Verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h3%20aaltoja%20harjaamassa.md. Luettu: 4.12.2026.
