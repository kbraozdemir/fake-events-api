# Fake Events API

Bu havuz, portföy projeleri için modüler, sahte etkinlik verileri sağlar. Tiyatro, konser ve tur etkinlikleri için ayrı JSON dosyaları içerir ve TicketApp gibi öfront-end uygulamaları için gerçek dünya API yanıtlarını simüle etmek üzere tasarlanmıştır.

### Mevcut Uç Noktalar

- `theatre.json` → 20 tiyatro etkinliği
- `concert.json` → 20 konser etkinliği
- `tour.json` → 5 turne etkinliği

### Nasıl Kullanılır

Verileri doğrudan GitHub ham bağlantılarından alabilirsiniz:

```js
fetch("https://raw.githubusercontent.com/kbraozdemir/fake-events-api/main/theatre.json")

```

Veya deponuzu klonlayın ve JSON Server kullanarak yerel olarak sunun:

```bash
json-server --watch theatre.json --port 3001
```

### Amaç ve Portföy Katkısı

Bu sahte API, front-end prototipleme, kullanıcı UI testi ve portföy görünürlüğü için tasarlanmıştır. Geliştiricilerin harici API'lere güvenmeden dinamik içerik simüle etmelerine olanak tanır.

### Yazar Notu

Kübra Özdemir tarafından modüler bir front-end portföyünün parçası olarak oluşturuldu. Sürdürülebilir kod ve estetik netlik görünürlüğe odaklandı.
