# Dijital Ofis MCP — Render sürümü

## GitHub'a yüklenecek dosyalar
Bu klasördeki `server.js`, `ofis.js` ve `package.json` dosyalarını deponun kök dizinine yükleyin. `baslat.sh` gerekmez.

## Render Web Service
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`
- Health Check Path: `/saglik`
- Environment Variable: `OFIS_ANAHTAR` = uzun, rastgele ve gizli bir değer

`OFIS_ANAHTAR` değerini GitHub'a, kaynak koda veya herkese açık mesajlara koymayın.
Render servis adresiniz örneğin `https://ornek.onrender.com` ise MCP adresiniz:
`https://ornek.onrender.com/mcp/ANAHTARINIZ`

Önce `https://ornek.onrender.com/saglik` adresini açın; `ok` görünmelidir.

## Raporlar ve kalıcı dosyalar
Render'ın geçici dosya sistemi yeniden başlatma veya yeniden dağıtımda silinebilir. Ücretsiz serviste yazılan raporların kalıcı olacağı garanti değildir.
Kalıcı dosya saklamak için Render'da bir Persistent Disk oluşturup `/var/data` konumuna bağlayın ve Environment Variables içine `DATA_DIR=/var/data` ekleyin. Diskin ücret/plan koşullarını Render panelinden kontrol edin. Disk bağlanmazsa uygulama kendi klasörüne yazar ve dosyalar geçicidir.

## Güvenlik
- `OFIS_ANAHTAR` zorunlu olarak Render Environment Variables içinde tanımlanmalıdır.
- Anahtar tanımlanmazsa uygulama yerel geliştirme için rastgele anahtar üretir; Render'da bu yönteme güvenmeyin.
