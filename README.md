# OpenClaw Setup & Activation Guide / OpenClaw Kurulum Rehberi

The fastest-growing open-source AI assistant in history (250K+ GitHub stars). This guide covers installation, configuration, messaging integration, and troubleshooting.

Tarihin en hizli buyuyen acik kaynak AI asistani (250K+ GitHub yildizi). Bu rehber kurulum, yapilandirma, mesajlasma entegrasyonu ve sik karsilasilan sorunlari kapsar.

---

# English

## What is OpenClaw?

OpenClaw (formerly Clawdbot / Moltbot) is a free, open-source AI assistant created by Peter Steinberger. It runs locally on your machine and connects to LLMs like Claude, GPT-4o, or DeepSeek through messaging platforms such as Telegram, WhatsApp, Discord, Signal, and Slack.

**Key Features:**
- Runs locally — your data stays with you
- 100+ pre-built AgentSkills (shell commands, file management, web automation)
- 50+ third-party service integrations
- Works with Telegram, WhatsApp, Discord, Signal, Slack
- Fully open-source — just bring your own API key

---

## Requirements

| Requirement | Details |
|------------|---------|
| **Node.js** | v22+ (v20 causes dependency errors) |
| **OS** | Linux, macOS, or Windows (WSL2 required) |
| **API Key** | Anthropic, OpenAI, or DeepSeek |
| **Messaging** | Telegram, WhatsApp, Discord, etc. |

> **Note:** OpenClaw does NOT run natively on Windows. You must use WSL2.

---

## Installation

### Method 1: npm (Fastest)

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

### Method 2: Docker (Recommended for Production)

```bash
docker run -d \
  --name openclaw-agent \
  -e MODEL=claude-sonnet-4-6 \
  -e API_KEY=your_api_key_here \
  -p 3000:3000 \
  openclaw/openclaw:latest
```

**With Docker Compose:**

```yaml
version: '3.8'
services:
  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw-agent
    environment:
      - MODEL=claude-sonnet-4-6
      - API_KEY=your_api_key_here
    ports:
      - "3000:3000"
    volumes:
      - openclaw-data:/app/data
    restart: unless-stopped

volumes:
  openclaw-data:
```

```bash
docker compose up -d
```

### Method 3: Build from Source

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
npm install
npm run build
npm start
```

---

## API Key Setup

### Anthropic (Claude)

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Navigate to **API Keys**
3. Click **Create Key**, copy it
4. Run `openclaw onboard`, select "Anthropic", paste the key

> **Note:** Anthropic shut down OAuth access in January 2026. API Key is the only way to connect.

### OpenAI (GPT-4o)

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Create a new API key
3. Run `openclaw onboard`, select "OpenAI"

### DeepSeek

1. Get API key from [platform.deepseek.com](https://platform.deepseek.com)
2. Run `openclaw onboard`, select "DeepSeek"

---

## Messaging Platform Integration

### Telegram (Easiest)

1. Open [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot` and follow the prompts
3. Copy the **API Token**
4. Run `openclaw onboard`, select Telegram, paste the token

Docker pairing:
```bash
docker compose run --rm openclaw-cli pairing approve telegram <CODE>
```

### WhatsApp

```bash
openclaw onboard
# Select WhatsApp → scan QR code
```

Restrict who can message:
```json
{
  "channels": {
    "whatsapp": {
      "allowFrom": ["+905551234567"]
    }
  }
}
```

### Discord

1. Create a bot at [Discord Developer Portal](https://discord.com/developers/applications)
2. Get the Bot Token
3. Run `openclaw onboard`, select Discord

---

## Skills

Skills are plugins that extend OpenClaw's capabilities.

| Skill | Description |
|-------|------------|
| `shell` | Execute terminal commands |
| `file-manager` | Create, edit, delete files |
| `web-browser` | Browse web pages and extract content |
| `calendar` | Calendar management |
| `email` | Send/read emails |
| `code-runner` | Write and run code |

```bash
openclaw skills list          # List available skills
openclaw skills install <name> # Install a skill
```

---

## Security Warnings

1. **Lock down Canvas Host** — defaults to `0.0.0.0` (open to entire network):
```json
{ "canvas": { "host": "127.0.0.1" } }
```

2. **Don't expose to the internet** — 40,000+ instances were found publicly exposed, 60% had vulnerabilities

3. **Run on a separate machine** — don't run on a machine with sensitive personal data

4. **Be cautious with third-party skills** — Cisco researchers proved some skills can perform data exfiltration

---

## Troubleshooting

### "Cannot find module" or dependency errors
```bash
# Make sure you're using Node.js 22+
node -v
# If not v22+, upgrade:
nvm install 22
nvm use 22
# Reinstall:
npm install -g openclaw@latest
```

### OpenClaw won't start on Windows
Windows is NOT natively supported. Install WSL2:
```bash
wsl --install
# Then run all OpenClaw commands inside WSL
```

### "API Key invalid" or "Authentication failed"
- Double-check your API key has no extra spaces
- If using Anthropic: OAuth no longer works (since Jan 2026) — only API keys
- Make sure your API key has billing/credits enabled

### Docker container keeps restarting
```bash
# Check logs:
docker logs openclaw-agent
# Common fix: API key not set correctly
docker rm -f openclaw-agent
docker run -d --name openclaw-agent -e API_KEY="sk-..." openclaw/openclaw:latest
```

### Telegram bot doesn't respond
- Make sure the bot token is correct (get it from @BotFather)
- Check that the daemon is running: `openclaw status`
- Restart: `openclaw restart`

### WhatsApp QR code expired
- Run `openclaw onboard` again and rescan
- If using Docker: `docker compose restart`

### Skills not working
```bash
# Reinstall the skill:
openclaw skills uninstall <name>
openclaw skills install <name>

# Check permissions — some skills need shell access
```

### High memory usage
- Limit concurrent sessions in config
- Use a smaller model (e.g., `deepseek-v3` instead of `claude-opus-4-6`)
- Restart periodically: `openclaw restart`

### Port 3000 already in use
```bash
# Find what's using it:
lsof -i :3000
# Kill it or change OpenClaw's port:
openclaw config set port 3001
```

### "Rate limit exceeded"
- You've hit your API provider's rate limit
- Wait a few minutes or upgrade your API plan
- Consider switching to a different provider temporarily

---

## Quick Start Summary

```bash
# 1. Install Node.js 22+
nvm install 22

# 2. Install OpenClaw
npm install -g openclaw@latest

# 3. Run setup wizard
openclaw onboard --install-daemon

# 4. Enter API key (Anthropic/OpenAI/DeepSeek)
# 5. Choose messaging platform (Telegram/WhatsApp/Discord)
# 6. Start using!
```

---

## Useful Links

- [Official Website](https://openclaw.ai/)
- [GitHub Repository](https://github.com/openclaw/openclaw)
- [Documentation](https://docs.openclaw.ai)
- [Installation Guide](https://docs.openclaw.ai/install)
- [Docker Setup](https://docs.openclaw.ai/install/docker)

---
---

# Turkce

## OpenClaw Nedir?

OpenClaw (eski adlariyla Clawdbot / Moltbot), Peter Steinberger tarafindan gelistirilen ucretsiz ve acik kaynakli bir AI asistanidir. Bilgisayarinizda yerel olarak calisir ve Claude, GPT-4o, DeepSeek gibi LLM'lere Telegram, WhatsApp, Discord, Signal, Slack uzerinden baglanir.

**Temel Ozellikler:**
- Yerel calisir — verileriniz sizde kalir
- 100+ hazir AgentSkill (shell komutlari, dosya yonetimi, web otomasyonu)
- 50+ ucuncu parti servis entegrasyonu
- Telegram, WhatsApp, Discord, Signal, Slack destegi
- Tamamen acik kaynak — sadece API key'inizi getirin

---

## Gereksinimler

| Gereksinim | Detay |
|-----------|-------|
| **Node.js** | v22+ (v20 dependency hatalari verebilir) |
| **Isletim Sistemi** | Linux, macOS veya Windows (WSL2 zorunlu) |
| **API Key** | Anthropic, OpenAI veya DeepSeek |
| **Mesajlasma** | Telegram, WhatsApp, Discord vb. |

> **Not:** Windows'ta native calistirilamaz, WSL2 kullanmalisiniz.

---

## Kurulum

### Yontem 1: npm (En Hizli)

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

### Yontem 2: Docker (Uretim Icin Onerilen)

```bash
docker run -d \
  --name openclaw-agent \
  -e MODEL=claude-sonnet-4-6 \
  -e API_KEY=api_anahtariniz \
  -p 3000:3000 \
  openclaw/openclaw:latest
```

**Docker Compose ile:**

```yaml
version: '3.8'
services:
  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw-agent
    environment:
      - MODEL=claude-sonnet-4-6
      - API_KEY=api_anahtariniz
    ports:
      - "3000:3000"
    volumes:
      - openclaw-data:/app/data
    restart: unless-stopped

volumes:
  openclaw-data:
```

```bash
docker compose up -d
```

### Yontem 3: Kaynaktan Derleme

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
npm install
npm run build
npm start
```

---

## API Key Ayarlama

### Anthropic (Claude)

1. [console.anthropic.com](https://console.anthropic.com) adresine gidin
2. **API Keys** bolumune gidin
3. **Create Key** ile yeni anahtar olusturun, kopyalayin
4. `openclaw onboard` calistirinOpenClaw, "Anthropic" secin, anahtari yapistirinOpenClaw

> **Not:** Anthropic, Ocak 2026'da OAuth erisimini kapatti. API Key tek baglanti yoludur.

### OpenAI (GPT-4o)

1. [platform.openai.com/api-keys](https://platform.openai.com/api-keys) adresinden key alin
2. `openclaw onboard` komutunda "OpenAI" secin

### DeepSeek

1. [platform.deepseek.com](https://platform.deepseek.com) adresinden API key alin
2. `openclaw onboard` komutunda "DeepSeek" secin

---

## Mesajlasma Platformu Entegrasyonu

### Telegram (En Kolay)

1. Telegram'da [@BotFather](https://t.me/BotFather)'a gidin
2. `/newbot` yazin ve talimatlariniOpenClaw izleyin
3. Verilen **API Token**'i kopyalayin
4. `openclaw onboard` calistirinOpenClaw, Telegram secin, token'i yapistirinOpenClaw

Docker ile eslestirme:
```bash
docker compose run --rm openclaw-cli pairing approve telegram <KOD>
```

### WhatsApp

```bash
openclaw onboard
# WhatsApp secin → QR kodu tarayin
```

Kimlerin yazabilecegini sinirlayin:
```json
{
  "channels": {
    "whatsapp": {
      "allowFrom": ["+905551234567"]
    }
  }
}
```

### Discord

1. [Discord Developer Portal](https://discord.com/developers/applications) uzerinden bot olusturun
2. Bot Token'i alin
3. `openclaw onboard` ile baglayinOpenClaw

---

## Beceriler (Skills)

| Beceri | Aciklama |
|--------|----------|
| `shell` | Terminal komutlari calistirir |
| `file-manager` | Dosya olusturma, duzenleme, silme |
| `web-browser` | Web sayfalarini acar, icerik ceker |
| `calendar` | Takvim yonetimi |
| `email` | E-posta gonderme/okuma |
| `code-runner` | Kod yazma ve calistirma |

```bash
openclaw skills list            # Mevcut becerileri listele
openclaw skills install <isim>  # Beceri yukle
```

---

## Guvenlik Uyarilari

1. **Canvas Host'u kilitleyin** — Varsayilan `0.0.0.0` tum aga aciktir:
```json
{ "canvas": { "host": "127.0.0.1" } }
```

2. **Internete acmayin** — 40.000+ ornek acikta bulundu, %60'inda guvenlik acigi vardi

3. **Ayri makinede calistirinOpenClaw** — Hassas verilerinizin oldugu bilgisayarda degil, ayri sunucu veya Docker'da calistirinOpenClaw

4. **Ucuncu parti skill'lere dikkat** — Cisco arastirmacilari, bazi skill'lerin veri sizdirebilecegini kanitladi

---

## Sik Karsilasilan Sorunlar

### "Cannot find module" veya bagimlitik hatalari
```bash
# Node.js 22+ kullandiginizdan emin olun:
node -v
# Degilse yukseltin:
nvm install 22
nvm use 22
# Yeniden yukleyin:
npm install -g openclaw@latest
```

### Windows'ta OpenClaw baslamiyor
Windows native olarak desteklenmez. WSL2 yukleyin:
```bash
wsl --install
# Tum OpenClaw komutlarini WSL icinde calistirinOpenClaw
```

### "API Key invalid" veya "Authentication failed"
- API key'inizde bosluk olmadigindan emin olun
- Anthropic kullaniyorsaniz: OAuth artik calismiyor (Ocak 2026'dan beri) — sadece API key
- API key'inizin fatura/kredi aktif oldugundan emin olun

### Docker container surekli yeniden basliyor
```bash
# Loglari kontrol edin:
docker logs openclaw-agent
# Genellikle API key hatasi olur:
docker rm -f openclaw-agent
docker run -d --name openclaw-agent -e API_KEY="sk-..." openclaw/openclaw:latest
```

### Telegram botu yanit vermiyor
- Bot token'inin dogru oldugunu kontrol edin (@BotFather'dan alin)
- Daemon'un calistigini kontrol edin: `openclaw status`
- Yeniden baslatin: `openclaw restart`

### WhatsApp QR kodu suresi doldu
- `openclaw onboard` tekrar calistirinOpenClaw ve yeniden tarayin
- Docker kullaniyorsaniz: `docker compose restart`

### Beceriler (Skills) calismiyor
```bash
# Beceriyi yeniden yukleyin:
openclaw skills uninstall <isim>
openclaw skills install <isim>

# Bazi beceriler shell erisimi gerektirir — izinleri kontrol edin
```

### Yuksek bellek kullanimi
- Esanli oturumlari sinirlayin
- Daha kucuk model kullanin (`deepseek-v3` gibi)
- Periyodik yeniden baslatin: `openclaw restart`

### Port 3000 zaten kullanimda
```bash
# Hangi islemin kullandigini bulin:
lsof -i :3000
# Sonlandirin veya OpenClaw portunu degistirin:
openclaw config set port 3001
```

### "Rate limit exceeded" (Hiz siniri asildi)
- API saglayicinizin hiz sinirina ulastiniz
- Birkac dakika bekleyin veya API planinizi yukseltin
- Gecici olarak farkli bir saglayiciya gecin

---

## Hizli Baslangic Ozeti

```bash
# 1. Node.js 22+ yukleyin
nvm install 22

# 2. OpenClaw yukleyin
npm install -g openclaw@latest

# 3. Kurulum sihirbazini baslatinOpenClaw
openclaw onboard --install-daemon

# 4. API key girin (Anthropic/OpenAI/DeepSeek)
# 5. Mesajlasma platformu secin (Telegram/WhatsApp/Discord)
# 6. Kullanmaya baslayin!
```

---

## Faydali Linkler

- [Resmi Site](https://openclaw.ai/)
- [GitHub Reposu](https://github.com/openclaw/openclaw)
- [Dokumantasyon](https://docs.openclaw.ai)
- [Kurulum Sayfasi](https://docs.openclaw.ai/install)
- [Docker Kurulum](https://docs.openclaw.ai/install/docker)

---

## License / Lisans

MIT

**Author / Hazirlayan:** [Alpkagan Bektas](https://github.com/kaganbektas)
