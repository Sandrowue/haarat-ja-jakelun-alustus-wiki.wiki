# Sovelluksen muuttaminen ajettavaksi tiedostoksi

Sovellusta voidaan käyttää suoraan lähdekoodista Python-tulkin avulla. Jakelua varten se kannattaa kuitenkin muuttaa ajettavaksi tiedostoksi. Muunnos tehdään PyInstaller-ohjelmalla. Ohjelma asennetaan komennolla `pip install -U pyinstaller`. Qt-sovelluksen pääohjelma esikäännetään, jolloin luodaan tarvittavat hakemistot ja konfiguraatiotiedosto tulevia käännöksiä varten. `administrative.py` käännetään komennolla `pyinstaller administrative.py`.

Esikäännös luo kansiot `dist` ja `build`, johon sovellus käännetään. Myöhempiä käännöksiä varten luodaan `.spec`-tiedosto. Seuraavassa esimerkissä on `administrative.spec`-tiedoston sisältö:

```python
# -*- mode: python ; coding: utf-8 -*-


a = Analysis(
    ['administrative.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
    optimize=0,
)
pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name='administrative',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=True,
    upx_exclude=[],
    name='administrative',
)
```

Konfiguraatiotiedostossa olevaan `datas`-listaan lisätään tarvittavat lisätiedostot, kuten asetustiedostot jne. Tiedostota saadaan myös poistettua Python-konsoli lopullisesta versiosta.

## Tiedostojen lisääminen asennuspakettiin

Seuraavassa kuvassa näkyy pyinstallerin luoma `dist`-hakemisto resurssien hallinasta katsottuna. Sovelluksen vaatimat kirjasto ja moduulit on pakattu `_internal`-kansioon `.pyd`-muodossa. Sovelluksen koodi on käännetty `.exe`-tiedostoksi `administrative.exe`. Asetustiedosto `settings.json` on luotu sovelluksesta käsin. Se olisi voitu myös kopoidan käännöksen yhteydessä lisäämällä `datas=[]`-listaan tiedoston nimi ja suhteellinen polku suhteessa `.exe`-tiedostoon. Nimi ja polku määritellään monikkona (tuple), esim. `datas=[('settings.json', '.')],`.

PyInstaller-ohjelman dokumentaation mukaan resurssit, kuten kuva- ja äänitiedostot kannattaa tallentaa saman nimiseen kansioon, kuin mitä lähdekoodissa on käytetty. Esim. `noPicture.png`, joka sijaitsee repositorion `uiPictures`-kansiossa voidaan kopioida sovelukseen seuraavalla monikolla `('uiPictures\noPicture.png', 'uipictures')`. Jokerimerkkien avulla voidaan kopioida kaikki tietyn tyyppiset tiedostot, esim. png-kuvatiedostot, `('uiPictures\*.png', 'uipictures')`. PyInstallerissa voidaan käyttää hakemistoerottimena sekä Windowsin `\`-merkkiä että muissa käyttöjärjestelmissä `/`-merkkiä. Huomaa, että nykyisin `\` on myös erikoismerkkien tunniste (escape character), joloin kenoviiva on `\\`. Tämä saattaa aiheutta ongelmia käännöksen suorittamisessa, joten kannataa käyttää kauttaviivaa `/`.

Sovellus ei kuitenkaan aina osaa hakea tiedostoja `_internal`-kansiosta. Autolainaussovelluksen kuva- ja äänikansiot kopioidaan ennen lopullista jakelupaketin tekoa sovelluksen kansioon, joka on hallintasovelluksessa `dist\administrative`. Myös `settings.json`-tiedoston voi kopioida, jolloin sovelluksella on oletusarvot sisältävä asetustiedosto valmiina.

# Asennusohjelman rakentaminen

Sovelluksen asentaminen tapahtuu NSIS-ohjelman avulla. Repostioriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennukskriptin rakentamiseen. Varsinainen asennusskripti on `administrative.nsi`. Asiakasohjelman repositoriossa (https://github.com/TiViOpetus/Autolainaus_Asiakas) on vastaavat asennusskriptit.

Asennuskripti käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla Compile NSI scripts. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositoroion `dist\administrative`-hakemiston sisällön ja tekemällä siitä zip-pakatun tiedoston ja käyttämällä NSIS-ohjelman tomintoa `Installer based on .ZIP file`.

## Asennuksen jälkeen suoritettavat käyttöoikeusmuutokset

Jos sovellus asennetaan `Program Files`-hakemistoon käyttäjällä ei ole oikeutta muokata tiedostoja. Hän tarvitsee kuitenkin oikeuden asetusten muuttamiseen `settings.json`-tiedostoon ja ajoneuvon kuvan päivittämiseen `currentCar.png`-tiedostoon. Oikeudet voidaan antaa joko käsin tai seuraavan komentojonon avulla:

```
icacls "C:\Program Files\AutolainausHallinta\settings.json" /grant "STARASOFT\Domain Users":(m,wdac)
icacls "C:\Program Files\AutolainausHallinta\currentCar.png" /grant "STARASOFT\Domain Users":(m,wdac)
```

Komentojonoa voi kutsua myös asennusohjelman päätteeksi lisäämällä nsi-skriptiin

```
!include PostExec.nsh
 ...
${PostExec1} giveUserRights.bat
```