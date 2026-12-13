# Arcade Salonu – tarayıcıda C64 + Arcade emülatör

90'lar atari salonu temalı, tamamen statik bir site. Emülasyon [EmulatorJS](https://emulatorjs.org) (GPL-3.0) + VICE / FBNeo / MAME / Stella / FCEUmm / Snes9x / Genesis Plus GX çekirdekleriyle çalışır. Çekirdekler `data/cores` içinde, internet gerekmez (yalnızca Google Fonts yazı tipi).

## GitHub Pages
1. Bu klasörün içeriğini repoya yükle (`index.html`, `data/`, `.nojekyll` kökte olmalı).
2. Settings → Pages → Branch: `main` / `(root)` → Save.
3. `https://KULLANICI.github.io/REPO/` adresini aç.

## Yerelde çalıştırma
`file://` ile çalışmaz. Klasörde:
```
python3 -m http.server 8000
```
sonra http://localhost:8000 adresini aç.

## Kullanım
- Jeton yuvasına tıkla, oyunu sürükle-bırak yap ya da "Oyun / ROM yükle" ile seç.
- **Final Fight (arcade):** `ffight.zip` dosyasını zip hâlinde yükle, sistem "Arcade (FBNeo)"; olmazsa "MAME 2003+". ROM seti çekirdek sürümüne uygun olmalı.
- **C64:** .d64 .t64 .tap .prg .crt .zip
- ROM / oyun dosyaları bu pakette yoktur; kendi yasal kopyalarını kullan.
- Kontroller: oklar, X Z S A = butonlar, V = jeton (select), Enter = start.
