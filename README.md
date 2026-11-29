# Лаборатори №11. PIT ашиглан тестийн чанарыг хэмжих

**Оюутны нэр:** Х.Цогтбаяр  
**Оюутны код:** B232270072  
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест

## Ажилласан орчин

`java -version`

```text
openjdk version "21.0.13" 2026-10-20
OpenJDK Runtime Environment (build 21.0.13+9-1-deb13u2-Debian)
OpenJDK 64-Bit Server VM (build 21.0.13+9-1-deb13u2-Debian, mixed mode, sharing)
```

`mvn -version`

```text
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 21.0.13, vendor: Debian, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.12.117+deb13-amd64", arch: "amd64", family: "unix"
```

## Эхний хэмжилт

| Үзүүлэлт | Анхны тестийн үр дүн |
| --- | --- |
| JUnit тест | 6/6 тэнцсэн |
| JaCoCo Line Coverage | 25/25 мөр (100%) |
| JaCoCo Branch Coverage | 38/41 салаа (тайланд 92%) |
| PIT Mutation Coverage | 17/63 мутант (27%) |

![ScholarshipCalculator-ийн эхний JaCoCo тайлан](images/jacoco-start.png)

PIT-ийн эхний хэмжилтийн нэгтгэл:

```text
>> Generated 63 mutations Killed 17 (27%)
```

Хэмжилтийн файлууд: [Maven verify гаралт](results/mvn-verify-start.txt), [JaCoCo CSV](results/jacoco-start.csv), [PIT-ийн бүтэн гаралт](results/pit-start.txt).

### Эхний ажиглалт

Анхны тестүүд кодын 25 мөрийг бүгдийг нь ажиллуулсан ч PIT-ийн үүсгэсэн 63 өөрчлөлтөөс 17-г нь илрүүлсэн. Жишээ нь, `letterGrade(95)`-ийн тест зөвхөн `assertNotNull` шалгадаг тул хариу нь хоосон тэмдэгт мөр болсон ч тест тэнцэнэ. Мөрийн хамралт тестээр ямар код ажилласныг, mutation coverage нь тест тухайн кодын зан төлөвийн өөрчлөлтийг хэр сайн илрүүлж байгааг харуулсан.
