# Ne Kadarım? - Kişisel Yatırım Takip Sistemi 

Bu proje; BIST, NASDAQ, Kripto Para ve Nakit varlıklarınızı tek bir noktadan, anlık kurlar ve fiyatlar üzerinden takip etmenizi sağlayan Flask tabanlı bir web uygulamasıdır.

## Öne Çıkan Özellikler
* **Anlık Veri Entegrasyonu:** yfinance, CoinGecko ve ExchangeRate API'leri ile gerçek zamanlı fiyat takibi.
* **Otomatik Kur Dönüşümü:** USD ve EUR varlıkların anlık kurlar üzerinden TL karşılıklarının hesaplanması.
* **Kar/Zarar Analizi:** Varlık bazlı ve toplam portföy bazlı günlük (24s), haftalık (7g) ve aylık (30g) kar/zarar takibi.
* **Veritabanı Yönetimi:** SQLite ve SQLAlchemy ile güvenli varlık kaydı ve düzenleme.
* **Responsive Arayüz:** Kullanıcı dostu portföy özet tabloları ve grafik verileri.

## Teknik Altyapı
* **Backend:** Python (Flask)
* **Veritabanı:** SQLite & SQLAlchemy (ORM)
* **API'ler:** Yahoo Finance (yfinance), CoinGecko, Exchange Rate API
* **Frontend:** HTML5, Jinja2 Templates, Bootstrap / Custom CSS
