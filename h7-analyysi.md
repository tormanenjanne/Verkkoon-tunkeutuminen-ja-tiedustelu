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






## Lähteet
- Garg, M. 2026. TLS 1.3 — Inside the Handshake, Byte by Byte . Luettavissa: https://ringsafe.in/academy-tls13-handshake/. Luettu: 3.12.2026.
- Wil 2025. Top 10 Wireshark Filters Every Beginner Should Know . Luettavissa: https://wininlifeacademy.com/blog/top-10-wireshark-filters/. Luettu: 3.12.2026.
- Karvinen 2026. Wireshark - getting started. Luettavissa: https://terokarvinen.com/wireshark-getting-started/. Luettu: 3.12.2026.
- Iso-Anttila, L. s.a. Verkkoon tunkeutuminen ja tiedustelu -opintojakson esitysmateriaali Moodlessa. Haaga-Helia ammattikorkeakoulu. Luettu: 4.12.2026.
- Wireshark. 7.2 Following Protocol Streams. Luettavissa: https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html. Luettu: 3.12.2026.
- Törmänen, J. 2026. h3 aaltoja harjaamassa. Luettavissa: https://github.com/tormanenjanne/Verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h3%20aaltoja%20harjaamassa.md. Luettu: 4.12.2026.
