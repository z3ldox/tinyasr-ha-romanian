# tinyasr-ha-romanian

**TinyASR for Home Assistant in Romanian** — o rețetă scurtă ca să folosești
[TinyASR](https://github.com/dkaraush/tinyasr) (de la Telegram) ca speech-to-text **local**
în Home Assistant, în română.

Serverul: [jarekmor/TinyASR_HomeAssistant](https://github.com/jarekmor/TinyASR_HomeAssistant)
(Wyoming Protocol, CPU only). Pe scurt: **nu trebuie nimic modificat în cod**, doar schimbi
modelul la build.

---

## De ce

Pe română, `faster-whisper` (add-on-ul Wyoming clasic) greșește cuvinte chiar și cu modelul
`small`. **TinyASR cu modelul `ro-sq` transcrie mult mai bine** — testat real, pe un HA
care rulează în casă:

| | |
|---|---|
| Ce am zis (TTS, ro_RO-liana-high) | **Aprinde lumina din dormitor** |
| Ce a transcris faster-whisper `small` | *greșeli* |
| Ce a transcris **tinyasr** (`ro-sq`) | **A prinde lumina din dormitor.** |

Restul e perfect — o singură despărțire greșită. Și mai e ceva: tinyasr are **VAD Silero**
integrat, deci nu transcrie zgomotul ca „cuvinte", are **punctuație și majuscule**, și ia
**~130 MB RAM** față de ~1 GB cât lua faster-whisper `small`.

Viteza pe un mini-PC N100 (4 threads): **~0,5 s** pentru o comandă scurtă.

---

## Pași (Docker Compose)

```bash
git clone https://github.com/jarekmor/TinyASR_HomeAssistant.git
cd TinyASR_HomeAssistant
```

### 1. `compose.yaml` — modelul de română și limba

```yaml
services:
  tinyasr:
    build:
      context: .
      args:
        MODEL: ro-sq        # română + albaneză (36,8 MB)
    image: wyoming-tinyasr:0.2.0
    container_name: wyoming-tinyasr
    init: true
    restart: unless-stopped
    ports:
      - "10300:10300"
    volumes:
      - ./phrases.txt:/phrases.txt:ro
    command: ["--language", "ro", "--phrases", "/phrases.txt"]
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
```

### 2. `phrases.txt` — cuvintele tale

Vezi [`phrases.txt`](./phrases.txt) din repo-ul ăsta — dispozitive, camere, nume.
Lista ajută modelul să recunoască numele proprii (ex. `Spooky`, `Micky`, `plafoniera`).

### 3. Build + pornire

```bash
docker compose up -d --build
docker compose logs -f
```

Log-ul bun arată așa:

```
listening on 0.0.0.0:10300; languages: ro, sq; default: ro; threads: 4; beam: 4; phrases: 22
```

### 4. În Home Assistant

1. **Settings → Devices & services → Add integration → Wyoming Protocol**
   - Host: IP-ul mașinii (ex. `192.168.1.100`), port `10300`
   - Se creează entry-ul `tinyasr`
2. **Settings → Voice assistants** → pipeline-ul tău → **Speech-to-text: `tinyasr`**,
   **Language: română**
3. Testează cu o comandă vocală.

---

## Capcane întâlnite (pe pielea noastră)

- **Portul 10300 poate fi ocupat** de `wyoming-faster-whisper` (add-on-ul clasic).
  Verifică: `ss -tulpn | grep 10300`. Dacă e luat, oprește-l
  (`systemctl --user stop whisper.service`, apoi `disable`).
- **Docker Compose poate păstra port mapping-ul vechi** după editarea `compose.yaml`:
  fă `docker compose down && docker compose up -d` dacă `docker port wyoming-tinyasr`
  întoarce gol.
- **Wyoming n-are parolă** — nu expune portul 10300 pe internet.
- Dacă vrei și albaneză, modelul `ro-sq` le are pe amândouă; limba se alege per request
  în HA (sau `--language` la pornire).

---

## Ce e în repo

- `README.md` — pașii de mai sus
- `phrases.txt` — lista mea de cuvinte (română, dispozitive de casă)

Licență: e doar o rețetă; codul TinyASR e GPL-3.0 (vezi repo-ul lor).

*Testat pe: Home Assistant 2026.12, Wyse/Wyoming, un mini-PC N100, decembrie 2026.*
