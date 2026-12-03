# h7-analyysi

## x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?" Laita mukaan tiedot, joilla pystyt käytännössä tekemään verkkoliikenteen analyysia, manipulointia ja purkamista.

Verkkoliikennettä voi analysoida muun muassa wiresharkilla. Tässä on muutamia prokokollia, joita voidaan analysoida:

- dns: kyselyt verkkotunnuksen nimijärjestelmälle.
- tls: Salattu liikenne, sisältää yleensä suurimman osan web-liikenteestä.
- http: salaamatonta liikennettä.
- icmp: näyttää ping pyynnöt sekä vastaukset
- arp: näyttää sen, kenelle kuuluu tämä ip-osoite
muita esimerkkejä: 
- tcp.port == 443: suodattaa pelkästää https-liikennettä
- ip.addr == 8.8.8.8 = näyttää liikentee kyseiselle verkkosivulle sisään ja ulos.
(karvinen 2026; WIL 2025)

Follow mahdollistaa eri protokollien seurannan muun muassa: tcp, udp,tl,http, https. Liikenne näyttää samanlaiselta kuin verkossa. Punainen väri kertoo asiakkaan liikenteesä palvelimelle ja sininen taas palvelimelta asiakkaalle. (Wireshark s.a)

- endpoints: Näyttää päätelaitteet, ja niiden mac-osoitteet
- I/O graps: Näyttää montako pakettia on lähetetty tiettynä ajanjaksona
- Protocol Hierarchy: Näyttää prokollakerrokset.
- tls.handshake: Näyttää tls-kättelyn, esimerkiksi `tls.handshake.type == 1` näyttää client-hello viestin, eli asiakas aloittaa tls-käyttelyn, kun taas tls.handshake.type == 2 näyttää server-hello viestit, eli serverin tls-kättelyn. (Garg 2026)

## Lähteet
- Garg, M. 2026. TLS 1.3 — Inside the Handshake, Byte by Byte . Luettavissa: https://ringsafe.in/academy-tls13-handshake/. Luettu: 3.12.2026.
- Wil 2025. Top 10 Wireshark Filters Every Beginner Should Know . Luettavissa: https://wininlifeacademy.com/blog/top-10-wireshark-filters/. Luettu: 3.12.2026.
- Karvinen 2026. Wireshark - getting started. Luettavissa: https://terokarvinen.com/wireshark-getting-started/. Luettu: 3.12.2026.
- Wireshark. 7.2 Following Protocol Streams. Luettavissa: https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html. Luettu: 3.12.2026.
