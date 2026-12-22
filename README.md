# RaCar Arayüzü

Araç kiralama projesinin Angular arayüzü. Verileri [RaCar-Back-End](https://github.com/Oguzhaniscn1/RaCar-Back-End) API'sinden alır.

![Angular 17](https://img.shields.io/badge/Angular%2017-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Bootstrap 5](https://img.shields.io/badge/Bootstrap%205-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

## Özellikler

- Marka, renk ve müşteri listeleri
- Her kaynak için ayrı servis ve tipli modeller
- Bootstrap ile duyarlı görünüm

## Kurulum

```bash
git clone https://github.com/Oguzhaniscn1/RaCar-Front-End.git
cd "RaCar-Front-End"
npm install
npm start
```

Uygulama `http://localhost:4200` adresinde açılır. API'nin `https://localhost:44315` adresinde çalışması gerekir (Visual Studio'da IIS Express profili). Farklı bir adres kullanıyorsan `src/app/services` altındaki `apiUrl` değerlerini değiştir.
