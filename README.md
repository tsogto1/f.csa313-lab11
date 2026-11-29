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

## A. Амьд үлдсэн мутантуудын ангилал

Эхний PIT тайлангаар 63 мутантаас 17 нь `KILLED`, 46 нь `SURVIVED` болсон. Доорх № нь тухайн кодын мөрөн доторх PIT тайлангийн дугаар юм. Ижил тайлбартай мутантуудыг нэгтгэж, хамрагдсан бүх дугаарыг тэмдэглэв.

Жишээнүүдэд анхны код болон мутантын үр дүнг дарааллаар нь бичсэн. Тестэд анхны кодын хүлээгдэж буй үр дүнг шалгана. `gpa([85])` гэдэг нь `gpa(new double[]{85})` дуудлагыг товчилсон бичлэг.

| Кодын мөр | № | PIT-ийн мутаци | Ангилал | Үндэслэл ба хийх засвар |
| ---: | --- | --- | --- | --- |
| 20 | 3, 4 | `changed conditional boundary` | Тест дутуу | `letterGrade(0)` нь `"F"`, `letterGrade(100)` нь `"A"` буцаах ёстой боловч хязгаарын харгалзах мутаци тус бүр эдгээр зөв оролтын нэгд `IllegalArgumentException` шиднэ. |
| 23 | 1 | `replaced return value with ""` | Тест дутуу | `letterGrade(95)` дээр анхны код `"A"`, мутант `""` буцаана. |
| 23 | 2 | `changed conditional boundary` | Тест дутуу | `letterGrade(90)` дээр анхны код `"A"`, мутант `"B"` буцаана. |
| 23 | 3 | `removed conditional - replaced comparison check with true` | Тест дутуу | `letterGrade(85)` дээр анхны код `"B"`, мутант `"A"` буцаана. |
| 23 | 4 | `removed conditional - replaced comparison check with false` | Тест дутуу | `letterGrade(95)` дээр анхны код `"A"`, мутант `"B"` буцаана. |
| 24 | 1 | `removed conditional - replaced comparison check with true` | Тест дутуу | `letterGrade(75)` дээр анхны код `"C"`, мутант `"B"` буцаана. |
| 24 | 2 | `changed conditional boundary` | Тест дутуу | `letterGrade(80)` дээр анхны код `"B"`, мутант `"C"` буцаана. |
| 24 | 3 | `removed conditional - replaced comparison check with false` | Тест дутуу | `letterGrade(85)` дээр анхны код `"B"`, мутант `"C"` буцаана. |
| 24 | 4 | `replaced return value with ""` | Тест дутуу | `letterGrade(85)` дээр анхны код `"B"`, мутант `""` буцаана. |
| 25 | 1 | `removed conditional - replaced comparison check with true` | Тест дутуу | `letterGrade(65)` дээр анхны код `"D"`, мутант `"C"` буцаана. |
| 25 | 2 | `removed conditional - replaced comparison check with false` | Тест дутуу | `letterGrade(75)` дээр анхны код `"C"`, мутант `"D"` буцаана. |
| 25 | 3 | `replaced return value with ""` | Тест дутуу | `letterGrade(75)` дээр анхны код `"C"`, мутант `""` буцаана. |
| 25 | 4 | `changed conditional boundary` | Тест дутуу | `letterGrade(70)` дээр анхны код `"C"`, мутант `"D"` буцаана. |
| 26 | 1 | `removed conditional - replaced comparison check with false` | Тест дутуу | `letterGrade(65)` дээр анхны код `"D"`, мутант `"F"` буцаана. |
| 26 | 2 | `replaced return value with ""` | Тест дутуу | `letterGrade(65)` дээр анхны код `"D"`, мутант `""` буцаана. |
| 26 | 3 | `removed conditional - replaced comparison check with true` | Тест дутуу | `letterGrade(30)` дээр анхны код `"F"`, мутант `"D"` буцаана. |
| 26 | 4 | `changed conditional boundary` | Тест дутуу | `letterGrade(60)` дээр анхны код `"D"`, мутант `"F"` буцаана. |
| 27 | 1 | `replaced return value with ""` | Тест дутуу | `letterGrade(30)` дээр анхны код `"F"`, мутант `""` буцаана. |
| 36 | 1 | `Changed switch default to be first case` | Тест дутуу | Мутант `switch`-ийн салааны чиглэлийг сольж `A`-гийн оноог нэмэхгүй тул `gpa([95])` дээр анхны код `4.0`, мутант `0.0` буцаана. |
| 38 | 1 | `Replaced double addition with subtraction` | Тест дутуу | `B`-ийн 3 оноог нэмэхийн оронд хасахад `gpa([85])` дээр `3.0`-ийн оронд `-3.0` гарна. |
| 40 | 1 | `Replaced double addition with subtraction` | Тест дутуу | `D`-ийн 1 оноог нэмэхийн оронд хасахад `gpa([65])` дээр `1.0`-ийн оронд `-1.0` гарна. |
| 44 | 1 | `replaced double return with 0.0d` | Тест дутуу | `gpa([95, 85])` дээр анхны код `3.5`, мутант `0.0` буцаана. |
| 48 | 1, 4 | `changed conditional boundary` | Тест дутуу | `scholarship(0.0, 12, false)` нь `0`, `scholarship(3.0, 0, false)` нь `50` буцаах ёстой боловч GPA эсвэл кредитийн хязгаар өөрчлөгдөхөд харгалзах дуудлага `IllegalArgumentException` шиднэ. |
| 48 | 6 | `removed conditional - replaced comparison check with true` | Тест дутуу | Сөрөг голчийн шалгалт алгасагдвал `scholarship(-0.01, 12, false)` дээр `IllegalArgumentException` шидэхийн оронд `0` буцаана. |
| 51 | 1 | `removed conditional - replaced equality check with false` | Тест дутуу | Зөрчлийн нөхцөлийг алгасахад `scholarship(4.0, 20, true)` дээр `0`-ийн оронд `100` гарна. |
| 51 | 2 | `removed conditional - replaced equality check with true` | Тест дутуу | Зөрчлийн нөхцөл үргэлж биелэхэд `scholarship(3.9, 16, false)` дээр `100`-ийн оронд `0` гарна. |
| 52 | 1 | `replaced int return with 0` | Тест дутуу | `scholarship(3.9, 16, false)` дээр анхны код `100`, мутант `0` буцаана. |
| 52 | 2, 7 | `removed conditional - replaced comparison check with true` | Тест дутуу | GPA шалгалтыг алгасахад `scholarship(3.5, 15, false)`, кредитийн шалгалтыг алгасахад `scholarship(3.8, 14, false)` тус бүр `70`-ын оронд `100` буцаана. |
| 52 | 3, 5 | `removed conditional - replaced comparison check with false` | Тест дутуу | GPA эсвэл кредитийн нөхцөлийн аль нэгийг үргэлж худал болгоход `scholarship(3.9, 16, false)` дээр `100`-гийн оронд `70` гарна. |
| 52 | 4, 6 | `changed conditional boundary` | Тест дутуу | GPA-г `> 3.8` болгоход `scholarship(3.8, 16, false)`, кредитийг `> 15` болгоход `scholarship(3.9, 15, false)` тус бүр `100`-гийн оронд `70` буцаана. |
| 53 | 1, 7 | `removed conditional - replaced comparison check with false` | Тест дутуу | GPA эсвэл кредитийн нөхцөлийн аль нэгийг үргэлж худал болгоход `scholarship(3.5, 13, false)` дээр `70`-ын оронд `50` гарна. |
| 53 | 2, 6 | `changed conditional boundary` | Тест дутуу | GPA-г `> 3.4` болгоход `scholarship(3.4, 13, false)`, кредитийг `> 12` болгоход `scholarship(3.5, 12, false)` тус бүр `70`-ын оронд `50` буцаана. |
| 53 | 3 | `replaced int return with 0` | Тест дутуу | `scholarship(3.5, 13, false)` дээр анхны код `70`, мутант `0` буцаана. |
| 53 | 4, 5 | `removed conditional - replaced comparison check with true` | Тест дутуу | GPA шалгалтыг алгасахад `scholarship(3.1, 12, false)`, кредитийн шалгалтыг алгасахад `scholarship(3.5, 11, false)` тус бүр `50`-ийн оронд `70` буцаана. |
| 54 | 1 | `replaced int return with 0` | Тест дутуу | `scholarship(3.1, 5, false)` дээр анхны код `50`, мутант `0` буцаана. |
| 54 | 2 | `changed conditional boundary` | Тест дутуу | `scholarship(3.0, 0, false)` дээр анхны код `50`, мутант `0` буцаана. |
| 54 | 3 | `removed conditional - replaced comparison check with true` | Тест дутуу | `scholarship(2.0, 1, false)` дээр анхны код `0`, мутант `50` буцаана. |
| 54 | 4 | `removed conditional - replaced comparison check with false` | Тест дутуу | `scholarship(3.1, 5, false)` дээр анхны код `50`, мутант `0` буцаана. |

Бүх 46 мутантын хувьд анхны кодоос өөр үр дүн өгөх оролт байгааг тогтоосон тул бүгдийг **Тест дутуу** гэж ангилсан. Дараагийн шатанд эхлээд буцаах утгыг `assertEquals`-оор шалгаж, дараа нь зааг болон дутуу оролтын тестүүдийг нэмнэ.

Мутацийн тайлбар, тэр дундаа `switch`-ийн салаа хэрхэн солигддогийг PIT-ийн баримттай тулгав. [PIT Mutation operators](https://pitest.org/quickstart/mutators/)

## B. Тестийн сайжруулалт

| Хэмжилт | Үүссэн мутант | Илрүүлсэн мутант | Mutation Coverage |
| --- | ---: | ---: | ---: |
| Starter | 63 | 17 | 27% |
| B1 | 63 | 45 | 71% |
| B2 | 71 | 67 | 94% |

### B1. Буцаах утгыг яг утгаар шалгах

Одоо байгаа тестийн сул шалгалтуудыг `assertEquals`-ээр сольсон. Жишээ нь `letterGrade(95)` дээр `"A"`, `gpa(new double[]{95, 85})` дээр `3.5`, `scholarship(3.9, 16, false)` дээр `100` буцаж байгааг шалгасан.

B1-ийн PIT гаралтын нэгтгэл.

```text
>> Generated 63 mutations Killed 45 (71%)
```

Хоёр хэмжилтэд тус бүр 25/25 мөр ажилласан. Яг утга шалгаснаар 28 нэмэлт мутант илэрч, Mutation Coverage 27%-аас 71% болж өссөн. Тухайлбал үсгэн дүнгийн оронд хоосон мөр буцаасан 5 мутант болон тоон утгын оронд 0 буцаасан 4 мутант бүгд B1 дээр илэрсэн.

B1-ийн дараа 18 мутант амьд үлдсэн. Тэдгээрийн 13 нь нөхцөлийн заагийг өөрчилсөн, 5 нь харьцуулалтын шалгалтыг арилгасан мутант байв. [B1-ийн бүтэн PIT гаралт](results/pit-B1.txt)

### B2. Зааг утга болон оролтын хязгаарыг шалгах

`letterGrade()` дээр `90/89.99`, `80/79.99`, `70/69.99`, `60/59.99` хос утга, мөн `0` ба `100`-ыг шалгасан. `gpa()` дээр `A`-аас `F` хүртэлх үсгэн дүн тус бүр зөв голчид хөрвөж байгааг баталсан. `scholarship()` дээр `3.8` голч ба `15` кредит, `3.4` голч ба `12` кредит, мөн `3.0` голчийн заагийг шалгасан. Оролтын хязгаарт `0.0` ба `4.0` голч, `0` кредит, сөрөг голчийг оруулсан.

Жишээ нь `scholarship(3.8, 15, false)` нь `100` буцаана. Голчийг `3.79` болгож эсвэл кредитийг `14` болгож аль нэг нөхцөлийг дангаар нь бууруулахад `70` буцаах ёстой.

B2-ийн PIT гаралтын нэгтгэл.

```text
>> Generated 71 mutations Killed 67 (94%)
```

Mutation Coverage **94%** хүрч, лабораторийн **85%**-ийн зорилтыг давсан. PIT-ийн эхний хоёр хэмжилтэд тус бүр 63, эцсийн хэмжилтэд 71 мутант бүртгэгдсэн. `git diff edd1369 -- src/main pom.xml` командаар үндсэн код болон PIT-ийн тохиргоог эхний хэмжилтийн commit-той тулгахад ялгаа гараагүй. [B2-ийн бүтэн PIT гаралт](results/pit-B2.txt)

![B2-ийн дараах PIT тайлан](images/pit-final.png)

## C. Гар мутацийн туршилт

`ScholarshipCalculator.java` файлын 52-р мөрөн дэх `gpa >= 3.8` нөхцөлийг түр `gpa > 3.8` болгож, `mvn test` ажиллуулсан. `scholarship_checksAwardBoundaries()` тестийн 104-р мөрөн дэх `scholarship(3.8, 15, false)` шалгалт унасан. Яг `3.8` голчтой оролт өөрчилсөн нөхцөлд 100%-ийн заагийг давахгүй тул дараагийн дүрмээр `70` буцаасан.

```text
[ERROR]   ScholarshipCalculatorTest.scholarship_checksAwardBoundaries:104 expected: <100> but was: <70>
[ERROR] Tests run: 10, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

Үндсэн кодоо анхны хувилбарт буцааж `mvn test` дахин ажиллуулахад 10 тест бүгд тэнцэж, `BUILD SUCCESS` гарсан. `git diff edd1369 -- src/main pom.xml` хоосон гарсан. [Гар мутацийн бүтэн гаралт](results/mvn-test-manual-mutant.txt)

### Equivalent мутантын жишээ

`scholarship()`-ийн 55-р мөрийн `return 0;`-ийг `return credits - credits;` болгож өөрчилж болно. `credits` нь `int` тул өөрөөс нь өөрийг нь хасах бүрд `0` гарах учраас энэ мөрөнд хүрсэн бүх оролтод хариу ижил байна.

## Дүгнэлт

JaCoCo-ийн мөрийн хамралт тест ажиллахад кодын хэдэн мөр гүйцэтгэгдсэнийг харуулдаг. PIT-ийн mutation coverage нь кодод оруулсан өөрчлөлтүүдээс хэдийг тест илрүүлснийг хэмждэг. Анхны тестүүд 25 мөрийг бүгдийг нь ажиллуулсан ч 63 мутантаас 17-г илрүүлсэн. Яг утга шалгасан B1 дээр mutation coverage 71%, заагийн оролт нэмсэн B2 дээр 94% болсон. Гар мутацийн туршилтаар яг `3.8` голчтой оюутны тэтгэлэг `100`-аас `70` болж өөрчлөгдөхөд заагийн тест энэ алдааг барьсан. AI-аар бичүүлсэн тест олон салааг ажиллуулсан атлаа гаралтыг ерөнхий шалгах эсвэл чухал заагийн оролтыг орхих боломжтой. Иймээс PIT ажиллуулж, амьд үлдсэн мутантуудыг шинжлэхэд хаана ямар оролт эсвэл шалгалт дутуу байгааг олж болно.