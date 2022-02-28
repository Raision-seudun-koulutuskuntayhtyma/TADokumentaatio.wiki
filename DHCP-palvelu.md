# Asetustenjakelu
Nykyisissä TCP/IP-verkoissa työasemat saavat asetuksensa DHCP-palvelimelta. 

![DHCP-liikenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/DHCPLiikenne.png)

## Asetusten haku ensimmäisen kerran

**DHCP Discovery**-viesti lähetetään verkon kaikille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osoitteista (MAC- tai IP-osoite). Kaikkien koneiden MAC-osoite on `FF-FF-FF-FF-FF-FF` ja IP-osoitteena on 255.255.255.255. Tällaisesta sanomasta käytetään termiä yleislevitysviesti (broadcast). Niitä voi käyttää vain omassa lähiverkossa. Viestin tarkoituksena on saada vastaus DHCP-palvelimena toimivalta koneelta.

Palvelin vastaa **DHCP Offer**-viestillä, jonka sisältönä on tarjous koneelle sopivista IP-asetuksista. Asiakas ei kuitenkaan saa vielä ottaa asetuksia käyttöön. Tarjouksessa on mukana asetusten käyttöaika (lease time).

Saatuaan tarjouksen DHCP-asiakas pyytää saada ottaa tarjouksen mukaiset asetukset käyttöön **DHCP Request**-viestillä. Palvelin vastaa tähän **DHCP Acknowledgement**-viestillä, jolloin asetukset ovat lopulta käytettävissä. Palvelin voi myös estää niiden käytön lähettämällä **DHCP Not Acknowledged**-viestin.