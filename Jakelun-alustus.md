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
