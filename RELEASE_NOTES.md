# Deník skákavek 1.0.15-beta

Aktuální instalační verze pro Android · sestavení 25.

**Stáhněte přílohu `Denik_skakavek_1.0.15-beta.apk`.** Archivy „Source code“ neslouží k instalaci aplikace.

## Změny v této verzi

- Standardní ověření e-mailu a obnova hesla používají Firebase.
- Výslovné záložní odeslání používá samostatnou bránu.
- Záložní cesta má omezené čekání a podrobnější hlášení chyb.
- Zachovány jsou karty jedinců, evidence péče, rodokmeny a tisk, přírůstky, zálohy, dokumenty i nastavení vzhledu.

Příjem zprávy konkrétním e-mailovým poskytovatelem závisí také na doručování a jeho pravidlech; dokončené sestavení aplikace samo doručení nepotvrzuje.

## Instalace

Otevřete APK na Android telefonu nebo tabletu a dokončete instalaci. Při aktualizaci nejprve exportujte zálohu evidence. Novou APK instalujte přes dosavadní aplikaci. Při potížích s aktualizací původní aplikaci bez zálohy neodinstalovávejte.

## Kontrolní součet SHA-256

```text
9d230ee901d796e8aa79201f5085b5d5be157850e465b1c97cb8cc2e6dfdd2f4  Denik_skakavek_1.0.15-beta.apk
```

Android package: `cz.skakarium.denik.offline` · versionCode: `25`.

---

## English

Android beta, build 25. Download the attached `Denik_skakavek_1.0.15-beta.apk`; the source-code archives are not installers.

This update separates standard Firebase account emails from the explicit backup gateway and improves backup timeout/error handling. Email delivery to an individual provider still needs real-world confirmation. Other diary functions remain included.

Back up your records before updating and install over the existing app. Report issues with your app version, device and reproduction steps.
