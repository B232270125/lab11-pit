# Лаб 11: Mutation Testing (PIT)

**Овог нэр:** А.Адъяахүү
**Оюутны код:** B232270125

## Орчин

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.12
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

## Эхний хэмжилт

JaCoCo: Line 100% (25/25), Branch 38/41.

![JaCoCo](images/jacoco-start.png)

PIT (`results/pit-start.txt`): `>> Generated 63 mutations Killed 17 (27%)`, Test strength 27%.

**Ажиглалт:** Line Coverage 100% боловч Mutation Coverage ердөө 27% байна. Энэ зөрүү нь тест кодын мөр бүрийг ажиллуулж байгаа ч үр дүнг хангалттай хатуу шалгадаггүй (assertion сул) гэдгийг харуулж байна. Line coverage нь "код ажилласан уу" гэдгийг, mutation coverage нь "код буруу болбол тест илрүүлэх үү" гэдгийг хэмждэг.

## A. Амьд мутантуудын ангилал

Starter дээр амьд үлдсэн мутантууд (PIT тайлангаас). Ижил мөр, ижил төрлийг нэгтгэсэн.

| Мөр | Код | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Үндэслэл | Арга хэмжээ |
|---|---|---|---|---|---|---|
| 20 | `if (score < 0 \|\| score > 100) {` | changed conditional boundary | 2 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 23 | `if (score >= 90) return "A";` | changed conditional boundary | 1 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 23 | `if (score >= 90) return "A";` | removed conditional - replaced comparison check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 23 | `if (score >= 90) return "A";` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 23 | `if (score >= 90) return "A";` | replaced return value with "" for mn/edu/must/sqat/ScholarshipCalculator::letterGrade | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 24 | `if (score >= 80) return "B";` | changed conditional boundary | 1 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 24 | `if (score >= 80) return "B";` | removed conditional - replaced comparison check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 24 | `if (score >= 80) return "B";` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 24 | `if (score >= 80) return "B";` | replaced return value with "" for mn/edu/must/sqat/ScholarshipCalculator::letterGrade | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 25 | `if (score >= 70) return "C";` | changed conditional boundary | 1 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 25 | `if (score >= 70) return "C";` | removed conditional - replaced comparison check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 25 | `if (score >= 70) return "C";` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 25 | `if (score >= 70) return "C";` | replaced return value with "" for mn/edu/must/sqat/ScholarshipCalculator::letterGrade | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 26 | `if (score >= 60) return "D";` | changed conditional boundary | 1 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 26 | `if (score >= 60) return "D";` | removed conditional - replaced comparison check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 26 | `if (score >= 60) return "D";` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 26 | `if (score >= 60) return "D";` | replaced return value with "" for mn/edu/must/sqat/ScholarshipCalculator::letterGrade | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 27 | `return "F";` | replaced return value with "" for mn/edu/must/sqat/ScholarshipCalculator::letterGrade | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 36 | `switch (letterGrade(s)) {` | Changed switch default to be first case | 1 | Тест дутуу | Тооцооллын үр дүн өөрчлөгддөг боловч тест яг утгыг шалгаагүй тул тест дутуу. | Яг утгын тест нэмнэ (B1/B2) |
| 38 | `case "B": total += 3; break;` | Replaced double addition with subtraction | 1 | Тест дутуу | Тооцооллын үр дүн өөрчлөгддөг боловч тест яг утгыг шалгаагүй тул тест дутуу. | Яг утгын тест нэмнэ (B1/B2) |
| 40 | `case "D": total += 1; break;` | Replaced double addition with subtraction | 1 | Тест дутуу | Тооцооллын үр дүн өөрчлөгддөг боловч тест яг утгыг шалгаагүй тул тест дутуу. | Яг утгын тест нэмнэ (B1/B2) |
| 44 | `return total / scores.length;` | replaced double return with 0.0d for mn/edu/must/sqat/ScholarshipCalculator::gpa | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 48 | `if (gpa < 0 \|\| gpa > 4 \|\| credits < 0) {` | changed conditional boundary | 2 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 48 | `if (gpa < 0 \|\| gpa > 4 \|\| credits < 0) {` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 51 | `if (hasViolation) return 0;` | removed conditional - replaced equality check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 51 | `if (hasViolation) return 0;` | removed conditional - replaced equality check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 52 | `if (gpa >= 3.8 && credits >= 15) return 100;` | changed conditional boundary | 2 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 52 | `if (gpa >= 3.8 && credits >= 15) return 100;` | removed conditional - replaced comparison check with false | 2 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 52 | `if (gpa >= 3.8 && credits >= 15) return 100;` | removed conditional - replaced comparison check with true | 2 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 52 | `if (gpa >= 3.8 && credits >= 15) return 100;` | replaced int return with 0 for mn/edu/must/sqat/ScholarshipCalculator::scholarship | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 53 | `if (gpa >= 3.4 && credits >= 12) return 70;` | changed conditional boundary | 2 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 53 | `if (gpa >= 3.4 && credits >= 12) return 70;` | removed conditional - replaced comparison check with false | 2 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 53 | `if (gpa >= 3.4 && credits >= 12) return 70;` | removed conditional - replaced comparison check with true | 2 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 53 | `if (gpa >= 3.4 && credits >= 12) return 70;` | replaced int return with 0 for mn/edu/must/sqat/ScholarshipCalculator::scholarship | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |
| 54 | `if (gpa >= 3.0) return 50;` | changed conditional boundary | 1 | Тест дутуу | Энэ өөрчлөлт зааг дээрх зан төлөвийг өөрчилдөг боловч зааг утгыг шалгасан тест байхгүй тул тест дутуу. | Зааг утгын тест нэмнэ (B2) |
| 54 | `if (gpa >= 3.0) return 50;` | removed conditional - replaced comparison check with false | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 54 | `if (gpa >= 3.0) return 50;` | removed conditional - replaced comparison check with true | 1 | Тест дутуу | Нөхцөл үргэлж үнэн эсвэл худал болоход үр дүн өөрчлөгддөг боловч тест үүнийг барьж чадаагүй тул тест дутуу. | Үр дүнг шалгах assertion нэмнэ (B1) |
| 54 | `if (gpa >= 3.0) return 50;` | replaced int return with 0 for mn/edu/must/sqat/ScholarshipCalculator::scholarship | 1 | Тест дутуу | Буцаах утга өөрчлөгдөхөд тест унасангүй, assertion сул тул тест дутуу. | assertNotNull/assertTrue-г assertEquals болгоно (B1) |

## B. Тестүүдийг хүчтэй болгох

| Хэмжилт | Файл | Killed | Mutation Coverage | Test Strength |
|---|---|---|---|---|
| Эхлэл | results/pit-start.txt | 17/63 | 27% | 27% |
| B1: assertEquals | results/pit-B1.txt | 45/63 | 71% | 71% |
| B2: зааг утгууд | results/pit-B2.txt | 63/63 | 100% | 100% |

- **B1:** assertNotNull, assertTrue(муж) шалгалтуудыг яг утгын assertEquals болгосон. Score 27% -> 71%.
- **B2:** 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0, 100 заагууд, scholarship-ийн 3.8/15, 3.4/12, 3.0 заагууд, оролтын хязгаар (gpa 0 ба 4, credits 0) ба gpa-гийн switch-ийн үсэг бүрийг нэмсэн. Score 71% -> 100%.
- Starter-ийн бүх 46 амьд мутант "Тест дутуу" байсан тул equivalent гэж хассан мутант байхгүй.

![PIT эцсийн тайлан](images/pit-B2.png)

## C. Гараар нэг мутант

`scholarship()` дахь `gpa >= 3.8`-г `gpa > 3.8` болгож гараар өөрчлөөд `mvn test` ажиллуулсан (results/mvn-test-manual-mutant.txt). Унасан тест:

```
ScholarshipCalculatorTest.scholarship_100_boundaries:111 expected: <100> but was: <70>
```

gpa = 3.8, credits = 15 үед 100 буцаах ёстой байтал 70 буцсан тул `scholarship_100_boundaries` тест мутантыг барьсан. Дараа нь `git restore src/main`-ээр кодыг буцаасан.

### Өөрийн equivalent мутант

`gpa()` доторх `default:  break;` мөрийг устгасан (results/mvn-test-equivalent-mutant.txt): 15 тест бүгд тэнцсэн. F дүн голчид 0 нэмдэг бөгөөд default салаа юу ч хийдэггүй тул мөрийг устгасан ч програмын зан төлөв яг ижил хэвээр үлддэг. Иймд ямар ч тест энэ өөрчлөлтийг илрүүлж чадахгүй, энэ нь equivalent мутант юм.

## Дүгнэлт

Line coverage нь тестийн үед код ажилласан эсэхийг хэмждэг бол mutation score нь код буруу болоход тест унах эсэхийг хэмждэг. Starter багц Line 100% (25/25) байсан ч мутацийн 27%-ийг л барьсан, учир нь assertion-ууд сул байв. Assertion-уудыг яг утгаар шалгадаг болгоход score 71% болж, зааг утгын тест нэмэхэд 100% болсон. Хамралт нь тест юуг шалгаж байгааг хэлдэггүй, зөвхөн юуг дайрснаа хэлдэг тул өндөр хувь нь тестийн чанарыг батлахгүй. AI-гаар тест бичүүлбэл тэр нь ихэвчлэн бүх салааг дайрсан боловч assertion нь сул тест үүсгэж болох бөгөөд хамралт өндөр харагдана. Иймээс AI-ийн бичсэн тестийг mutation score-оор шалгаж, амьд үлдсэн мутантуудыг зааг утга, яг утгын шалгалтаар нөхөх хэрэгтэй. Гэхдээ mutation score нь equivalent мутантыг тайлбарлаагүй бол буруу харагдаж болох тул амьд мутант бүрийг өөрөө хянах нь чухал.
