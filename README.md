# 🏗️ Build Bot — GitHub Actions

Repo ini digunakan oleh **RizTeam Build Bot** untuk compile Flutter APK & Web2APK via GitHub Actions.

---

## 📋 Workflows

| Workflow | Trigger | Deskripsi |
|---|---|---|
| `build_flutter.yml` | API / Bot | Build Flutter APK dari ZIP URL |
| `build_web2apk.yml` | API / Bot | Bungkus website jadi APK |
| `build_base.yml` | API / Bot | Build BASE project (DEY/LIGH) |

---

## 🔑 Setup GitHub Token

1. Buka: `https://github.com/settings/tokens`
2. **Generate new token (classic)**
3. Centang: `repo` (full) + `workflow`
4. Expiration: **No expiration**
5. Copy token → paste ke config bot

---

## ⚙️ Cara Kerja

```
User kirim ZIP ke Bot Telegram
  → Bot upload ZIP ke file host (catbox/telegraph/dll)
  → Bot trigger GitHub Actions via API
  → Actions build APK
  → APK dikirim balik ke user via Telegram
```

---

## 📌 Versi Flutter

Default: `3.27.4 stable`

Bisa diubah di setiap workflow file pada bagian:
```yaml
flutter-version: '3.27.4'
```
