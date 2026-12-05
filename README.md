# VR Mühendislik Laboratuvarı – Ders Talep Sitesi

Tek dosyalık statik site (`index.html`): VR videosu + "ders öner" formu. GitHub Pages'te çalışır.

## 1. Ayarlar (index.html en alttaki `<script>` içinde)

| Ayar | Ne yazılır |
|---|---|
| `YOUTUBE_ID` | YouTube video kimliği. `youtube.com/watch?v=abc123` için `"abc123"`. 360° videolar da çalışır. |
| `VIDEO_FILE` | YouTube yerine kendi dosyan: ör. `"video/vr-lab.mp4"` (repoya koy; 100 MB sınırı var). |
| `FORM_ENDPOINT` | Formspree adresin, ör. `"https://formspree.io/f/abcdwxyz"`. |

`FORM_ENDPOINT` girilmezse form "önizleme modunda" çalışır: doğrular ama göndermez.

## 2. Form (Formspree, ücretsiz plan: ayda 50 gönderim)

1. https://formspree.io adresinde hesap aç, **New Form** de.
2. Verilen `https://formspree.io/f/xxxxxxx` adresini `FORM_ENDPOINT`'e yapıştır.
3. Gelen talepler e-postana ve Formspree paneline düşer. Spam koruması için `_gotcha` alanı hazır.

## 3. GitHub Pages

1. Yeni bir **public** repo aç (ör. `vr-lab-site`), `index.html` dosyasını köke koy.
2. Repo **Settings → Pages → Source: Deploy from a branch → main / root**.
3. Site `https://eypm.github.io/vr-lab-site/` adresinde açılır.

## 4. Porkbun alt alan adı (ör. `vr.alanadin.com`)

1. Porkbun → **Domain Management → DNS** → yeni kayıt:
   - Type: `CNAME`, Host: `vr`, Answer: `eypm.github.io`, TTL: 600
2. GitHub'da repo **Settings → Pages → Custom domain**: `vr.alanadin.com` yaz, kaydet (repoya `CNAME` dosyası ekler).
3. DNS yayıldıktan sonra (genelde 5–30 dk) **Enforce HTTPS** kutusunu işaretle.

Not: Menüdeki "Portfolyo" bağlantısı şu an `eypm.github.io/eyub-portfolio/...` adresine gidiyor; ana alan adın portfolyoyu gösteriyorsa onu `https://alanadin.com` yap.
