# Sčitače — vývoj a nasazení

## Aplikace

Aplikace slouží zaměstnancům ke správě sčítačů: mapa, poloha, aktuální stav, historie změn a fotky závad. Naměřené počty lidí ze zařízení zatím nepřijímá.

## Spuštění na Renderu

`render.yaml` nastavuje bezplatnou webovou službu a bezplatnou PostgreSQL databázi. V Render Dashboardu vytvoř Blueprint z GitHub repozitáře `Yaroslav-09/trafficcounters` a větve `main`. Render načte `render.yaml`, vytvoří službu i databázi a při buildu nainstaluje balíčky, připraví statické soubory a spustí migrace. Po úspěšném nasazení otevři URL služby a ověř `/healthz/`.

První účet vytvoř z lokálního PowerShellu proti externí URL databáze, protože bezplatná služba Renderu nemá shell. External Database URL najdeš v detailu databáze v Render Dashboardu → Connect. Následující příkazy URL načtou skrytě a po vytvoření účtu ji odstraní z prostředí PowerShellu:

```powershell
$env:SECRET_KEY = 'local-only-account-setup'
$env:DEBUG = 'False'
$env:ALLOWED_HOSTS = 'localhost'
$secureDatabaseUrl = Read-Host 'External Database URL z Renderu' -AsSecureString
$env:DATABASE_URL = [System.Net.NetworkCredential]::new('', $secureDatabaseUrl).Password
.\.venv\Scripts\python.exe manage.py createsuperuser
Remove-Item Env:DATABASE_URL, Env:SECRET_KEY, Env:DEBUG, Env:ALLOWED_HOSTS
Remove-Variable secureDatabaseUrl
```

Použij celou externí URL včetně `sslmode=require`. Nezveřejňuj ji ani ji neukládej do repozitáře. Účet vytvořený tímto příkazem se uloží přímo do databáze Renderu.

Tato konfigurace je pouze pro zkoušení, ne pro ostrý provoz.

Bezplatné služby mají omezení:

- Web se uspí po 15 minutách bez návštěv a jeho lokální soubory nejsou trvalé. Nahrané fotky se proto mohou ztratit po restartu nebo novém nasazení.
- Bezplatná PostgreSQL databáze má limit 1 GB a po 30 dnech vyprší. Po dalších 14 dnech Render její data smaže.
- Při vyčerpání bezplatného limitu může Render službu nebo další buildy pozastavit.

Toto nastavení je určené pro programování a zkoušení s testovacími daty. Důležité záznamy a fotografie si drž také mimo Render. Aktuální limity a případné použití nad bezplatný rámec kontroluj na stránce Billing v Renderu.

Render může automaticky nasadit změny po pushi do připojené Git větve. Samotný GitHub push ukládá kód; `render.yaml` pro tento projekt vybírá bezplatné plány.

## Lokální vývoj

Lokálně aplikace používá SQLite a `DEBUG=True`. Produkční režim vyžaduje `SECRET_KEY`, `DATABASE_URL` a platný hostitel. Render poskytuje hostname služby automaticky; vlastní doménu přidej přes proměnnou `ALLOWED_HOSTS`. Tajné hodnoty ani `.env` neukládej do GitHubu.

## Ochrana aplikace

Všechny aplikační stránky vyžadují aktivní účet se zapnutým Staff status. Přihlášení se po pěti chybných pokusech pro účet a IP adresu zablokuje na 30 minut. Produkce používá HTTPS a bezpečné session/CSRF cookies. Zaměstnancům nastav dlouhá jedinečná hesla; minimální délka je 12 znaků. Aplikace zatím nepodporuje MFA.

Admin účet vytvářej jen přes `python manage.py createsuperuser` (nebo Render shell). Migrace už neseedují žádný výchozí účet. Pokud na starší databázi zůstal seedovaný účet se slabým heslem, migrace `0005` ho deaktivuje — vytvoř nový silný účet a starý po ověření smaž v adminu.

Nahrávané fotky jsou omezené na 8 MB, 25 megapixelů a formáty JPEG/PNG/GIF/WEBP. V produkci se fotky servírují jen přes přihlášený endpoint, ne jako veřejné `/media/`. Pro veřejné nasazení nastav také limit velikosti požadavků na hostingu; aplikační validace sama neomezuje síťový provoz před přijetím souboru.
