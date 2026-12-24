<div align="center">
  <h1>eUniversity NUPP API</h1>

  <p>
    <img src="https://img.shields.io/badge/STATUS-UNOFFICIAL-orange?style=for-the-badge" alt="Unofficial">
    <img src="https://img.shields.io/badge/API-portal.nupp.edu.ua-0057b7?style=for-the-badge" alt="Base URL">
    <img src="https://img.shields.io/badge/VERIFIED-2026--12--24-ffd700?style=for-the-badge" alt="Verified">
  </p>

  <p>
    Неофіційна документація REST API додатка <strong>eUniversity</strong> НУПП імені Юрія Кондратюка.<br>
    <a href="https://play.google.com/store/apps/details?id=com.nupp.euniversity">Google Play</a> ·
    <a href="https://apps.apple.com/app/id6739423337">App Store</a>
  </p>
</div>

> **Це НЕОФІЦІЙНА документація.** Проєкт не афілійований з НУПП імені Юрія Кондратюка та створений виключно з навчально-дослідницькою метою. Усі токени, паролі та персональні дані у прикладах знеособлені.

## Зміст

- [Загальне](#загальне)
- [Методи](#методи): [Вхід](#вхід) · [Профіль](#профіль) · [Фото профілю](#фото-профілю) · [Розклад студента](#розклад-студента) · [Список семестрів](#список-семестрів) · [Загальна успішність](#загальна-успішність) · [Сесія за семестр](#сесія-за-семестр)
- [Типи даних](#типи-даних): [LoginResponse](#loginresponse) · [UserInfo](#userinfo) · [Account](#account) · [AdditionalData](#additionaldata) · [ScheduleDay](#scheduleday) · [Lesson](#lesson) · [LessonPeriod](#lessonperiod) · [Semester](#semester) · [OverallPerformance](#overallperformance) · [OverallMark](#overallmark) · [Statistics](#statistics) · [SemesterStatistics](#semesterstatistics) · [SessionMark](#sessionmark)
- [Коди](#коди) · [Нюанси](#нюанси) · [Швидкий старт](#швидкий-старт) · [TODO](#todo)

---

## Загальне

| Параметр | Значення |
| :--- | :--- |
| Base URL | `https://api.portal.nupp.edu.ua` |
| Формат | JSON (`application/json; charset=UTF-8`), фото — `image/png` |
| Авторизація | `Authorization: Bearer <ACCESS_TOKEN>` (крім `/login`) |
| Заголовки | `Accept-Language: uk`, `Content-Type: application/json`, `Accept-Encoding: gzip` |
| User-Agent | `Dart/3.10 (dart:io)` |
| Бекенд | `Apache/2.4.72 (Debian)`, `X-Powered-By: ASU MKR` (на частині маршрутів) |
| Cookies | Відповіді ставлять `_csrf` (`HttpOnly; SameSite=Lax`), але Bearer-запити працюють без нього |

---

## Методи

| Метод | Шлях | Auth | Опис |
| :---: | :--- | :---: | :--- |
| `POST` | [`/login`](#вхід) | Ні | Отримати `access_token` |
| `GET` | [`/additional/user/info`](#профіль) | Так | Дані користувача та навчальних профілів |
| `GET` | [`/additional/user/photo`](#фото-профілю) | Так | Аватар у форматі `PNG` |
| `POST` | [`/time-table/student`](#розклад-студента) | Так | Розклад пар за період |
| `GET` | [`/student/semester-list`](#список-семестрів) | Так | Список семестрів |
| `POST` | [`/additional/exam/overall-performance`](#загальна-успішність) | Так | Усі оцінки та статистика |
| `POST` | [`/additional/exam/session`](#сесія-за-семестр) | Так | Відомість за конкретний семестр |

### Вхід

```http
POST /login
```

Авторизує користувача та повертає токен доступу.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `username` | `String` | Так | Логін на порталі |
| `password` | `String` | Так | Пароль |
| `app_key` | `String` | Так | Ключ мобільного клієнта (у репозиторій не включено) |

**Повертає:** [`LoginResponse`](#loginresponse)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "access_token": "<ACCESS_TOKEN>"
}
```
</details>

### Профіль

```http
GET /additional/user/info
```

Повертає дані акаунта, ролі та список прив'язаних профілів. Параметрів немає.

**Повертає:** [`UserInfo`](#userinfo)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "id": 10001,
  "username": "student_login",
  "email": "student@example.com",
  "isBlocked": false,
  "isTeacher": false,
  "isStudent": true,
  "isParent": false,
  "isGuestUser": false,
  "accounts": [
    {
      "id": 20001,
      "type": 0,
      "firstName": "Іван",
      "lastName": "Іваненко",
      "secondName": "Іванович",
      "isSelected": true,
      "additionalData": {
        "blockedByDekanat": false,
        "facultyId": 1,
        "facultyName": "ННІ ІТР",
        "facultyFullName": "Навчально-науковий інститут інформаційних технологій та робототехніки",
        "groupId": 1001,
        "groupName": "101-КІ",
        "specialityId": 215,
        "specialtyName": "Б_F7",
        "specialtyNameFull": "Комп’ютерна інженерія",
        "course": 2,
        "educationFormId": 0,
        "educationFormName": "денна",
        "educationLevelId": 1,
        "educationLevelName": "бакалавр",
        "financeType": 1,
        "studentId": null,
        "contractNumber": "00.000-00",
        "balance": 120.5,
        "semesterDebt": 0,
        "balanceDate": "24.12.2026"
      }
    }
  ]
}
```
</details>

### Фото профілю

```http
GET /additional/user/photo
```

Повертає бінарний `image/png` (`Cache-Control: private, max-age=604800`, `Vary: Authorization`, `Transfer-Encoding: chunked`). Додаток не передає `Accept-Language` та `Content-Type`.

**Повертає:** `Binary (image/png)`

### Розклад студента

```http
POST /time-table/student
```

Повертає розклад за вказаний діапазон дат.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `dateStart` | `String` | Так | Початок періоду (`YYYY-MM-DD`) |
| `dateEnd` | `String` | Так | Кінець періоду (`YYYY-MM-DD`) |
| `studentId` | `Integer` | Так | Значення `accounts[].id` із [`GET /additional/user/info`](#профіль) |

**Повертає:** `Array of` [`ScheduleDay`](#scheduleday)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "date": "2026-12-24",
    "lessons": [
      {
        "number": 1,
        "periods": [
          {
            "r1": 350001,
            "rz14": 510,
            "rz15": 590,
            "disciplineId": 225,
            "educationDisciplineId": 70001,
            "disciplineFullName": "Комп'ютерна логіка",
            "disciplineShortName": "КЛ",
            "classroom": "209Л",
            "timeStart": "08:30",
            "timeEnd": "09:50",
            "teachersName": "Петренко П.П.",
            "teachersNameFull": "Петренко Петро Петрович",
            "teacherP1": 86,
            "type": 5,
            "typeStr": "Екзамен",
            "dateUpdated": "2026-11-24 11:40:23",
            "nonstandardTime": false,
            "groups": "101-КІ",
            "chairName": "40 КтаІТіС",
            "extraText": false,
            "lessonYear": 2026,
            "semester": 0,
            "notice": "",
            "info": ""
          }
        ]
      }
    ]
  },
  {
    "date": "2026-12-27",
    "lessons": [
      {
        "number": 1,
        "periods": [
          {
            "r1": 0,
            "rz14": 510,
            "rz15": 590,
            "disciplineId": 0,
            "educationDisciplineId": 70001,
            "disciplineFullName": "",
            "disciplineShortName": "Приховано з 27.12.2026",
            "classroom": "",
            "timeStart": "",
            "timeEnd": "",
            "teachersName": "",
            "teachersNameFull": "",
            "teacherP1": 0,
            "type": 0,
            "typeStr": "",
            "dateUpdated": "2026-11-24 11:40:23",
            "nonstandardTime": false,
            "groups": "",
            "chairName": "",
            "extraText": false,
            "lessonYear": 2026,
            "semester": 0,
            "notice": "",
            "info": ""
          }
        ]
      }
    ]
  }
]
```
</details>

### Список семестрів

```http
GET /student/semester-list
```

Повертає всі семестри навчального плану, відсортовані за спаданням `number`. Параметрів немає.

**Повертає:** `Array of` [`Semester`](#semester)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  { "id": 6312, "year": 2026, "semester": 1, "course": 2, "number": 4 },
  { "id": 6311, "year": 2026, "semester": 0, "course": 2, "number": 3 },
  { "id": 6310, "year": 2025, "semester": 1, "course": 1, "number": 2 },
  { "id": 6309, "year": 2025, "semester": 0, "course": 1, "number": 1 }
]
```
</details>

### Загальна успішність

```http
POST /additional/exam/overall-performance
```

Повертає всі оцінки та статистику за весь період навчання. Тіло запиту порожнє (`Content-Length: 0`).

**Повертає:** [`OverallPerformance`](#overallperformance)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "marks": [
    {
      "discipline": "Алгоритми та методи обчислень",
      "type": 0,
      "typeName": "Екзамен",
      "color": "#ffe1e1",
      "bal5": 4,
      "bal100": 88,
      "ballEcts": "B",
      "date": "22.12.2026",
      "semesterNumber": 3,
      "bal": 4
    }
  ],
  "statistics": {
    "count": 1,
    "value": 88,
    "A": 0, "B": 1, "C": 0, "D": 0, "E": 0, "F": 0, "FX": 0
  },
  "semester_statistics": [
    {
      "number": 3,
      "count": 1,
      "value": 88,
      "A": 0, "B": 1, "C": 0, "D": 0, "E": 0, "F": 0, "FX": 0
    }
  ]
}
```
</details>

### Сесія за семестр

```http
POST /additional/exam/session
```

Повертає оцінки за конкретний семестр із годинами, кредитами та викладачами.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `semester` | `Integer` | Так | Наскрізний номер (`Semester.number` із [`GET /student/semester-list`](#список-семестрів)) |

**Повертає:** `Array of` [`SessionMark`](#sessionmark)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "type": 0,
    "typeName": "Екзамен",
    "discipline": "Алгоритми та методи обчислень",
    "date": "22.12.2026",
    "hours": 120,
    "bal5": 4,
    "bal": "4",
    "bal100": 88,
    "ects": 4,
    "ballEcts": "B",
    "teacherId": 80,
    "teacherName": "Сидоренко Іван Олексійович"
  }
]
```
</details>

---

## Типи даних

### LoginResponse

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `access_token` | `String` | Непрозорий Bearer-токен (не JWT) |

### UserInfo

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID облікового запису |
| `username` | `String` | Логін |
| `email` | `String` | Електронна пошта |
| `isBlocked` | `Boolean` | Чи заблокований акаунт |
| `isTeacher` | `Boolean` | Прапорець викладача |
| `isStudent` | `Boolean` | Прапорець студента |
| `isParent` | `Boolean` | Прапорець батьків |
| `isGuestUser` | `Boolean` | Прапорець гостя |
| `accounts` | `Array of` [`Account`](#account) | Прив'язані навчальні профілі |

### Account

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID профілю (**передавати як `studentId` у розклад**) |
| `type` | `Integer` | Тип профілю (`0` — студент) |
| `firstName` | `String` | Ім'я |
| `lastName` | `String` | Прізвище |
| `secondName` | `String` | По батькові |
| `isSelected` | `Boolean` | Чи активний профіль |
| `additionalData` | [`AdditionalData`](#additionaldata) | Навчальні та фінансові дані |

### AdditionalData

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `blockedByDekanat` | `Boolean` | Блокування деканатом |
| `facultyId` | `Integer` | ID факультету / інституту |
| `facultyName` | `String` | Коротка назва |
| `facultyFullName` | `String` | Повна назва |
| `groupId` | `Integer` | ID групи |
| `groupName` | `String` | Назва групи |
| `specialityId` | `Integer` | ID спеціальності (`speciality`) |
| `specialtyName` | `String` | Шифр спеціальності (`specialty`) |
| `specialtyNameFull` | `String` | Повна назва спеціальності |
| `course` | `Integer` | Курс |
| `educationFormId` | `Integer` | Код форми (`0` — денна) |
| `educationFormName` | `String` | Форма навчання |
| `educationLevelId` | `Integer` | Код рівня (`1` — бакалавр) |
| `educationLevelName` | `String` | Освітній рівень |
| `financeType` | `Integer` | Тип фінансування (`1` зафіксовано на контракті) |
| `studentId` | `Integer \| null` | У перевіреній відповіді — `null` |
| `contractNumber` | `String \| null` | Номер контракту |
| `balance` | `Float` | Баланс рахунку |
| `semesterDebt` | `Float` | Борг за семестр |
| `balanceDate` | `String` | Дата актуальності (`DD.MM.YYYY`) |

### ScheduleDay

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `date` | `String` | Дата (`YYYY-MM-DD`) |
| `lessons` | `Array of` [`Lesson`](#lesson) | Пари за день |

### Lesson

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `number` | `Integer` | Номер пари |
| `periods` | `Array of` [`LessonPeriod`](#lessonperiod) | Слоти / підгрупи |

### LessonPeriod

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `r1` | `Integer` | ID запису (`0` для прихованого слоту) |
| `rz14` | `Integer` | Початок у хвилинах від `00:00` (`510` = `08:30`) |
| `rz15` | `Integer` | Кінець у хвилинах від `00:00` (`590` = `09:50`) |
| `disciplineId` | `Integer` | ID дисципліни (`0` для прихованого слоту) |
| `educationDisciplineId` | `Integer` | ID навчальної дисципліни |
| `disciplineFullName` | `String` | Повна назва |
| `disciplineShortName` | `String` | Коротка назва або `"Приховано з DD.MM.YYYY"` |
| `classroom` | `String` | Аудиторія |
| `timeStart` | `String` | Початок (`HH:MM`) |
| `timeEnd` | `String` | Кінець (`HH:MM`) |
| `teachersName` | `String` | Скорочений ПІБ викладача |
| `teachersNameFull` | `String` | Повний ПІБ викладача |
| `teacherP1` | `Integer` | ID викладача (`= SessionMark.teacherId`) |
| `type` | `Integer` | Код типу пари (див. [Коди](#коди)) |
| `typeStr` | `String` | Назва типу пари |
| `dateUpdated` | `String` | Час зміни (`YYYY-MM-DD HH:MM:SS`) |
| `nonstandardTime` | `Boolean` | Нестандартні дзвінки |
| `groups` | `String` | Група / групи |
| `chairName` | `String` | Кафедра |
| `extraText` | `Boolean` | Наявність додаткового тексту |
| `lessonYear` | `Integer` | Рік |
| `semester` | `Integer` | Півріччя (`0` — осіннє) |
| `notice` | `String` | Примітка |
| `info` | `String` | Додаткова інформація |

### Semester

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | Внутрішній ID |
| `year` | `Integer` | Рік початку навчального року |
| `semester` | `Integer` | Півріччя (`0` — осінь, `1` — весна) |
| `course` | `Integer` | Курс (`1`–`4`) |
| `number` | `Integer` | Наскрізний номер (передається в `/additional/exam/session`) |

### OverallPerformance

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `marks` | `Array of` [`OverallMark`](#overallmark) | Усі виставлені оцінки |
| `statistics` | [`Statistics`](#statistics) | Загальна статистика |
| `semester_statistics` | `Array of` [`SemesterStatistics`](#semesterstatistics) | Розбивка по семестрах |

### OverallMark

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `discipline` | `String` | Назва дисципліни |
| `type` | `Integer` | Код виду контролю (див. [Коди](#коди)) |
| `typeName` | `String` | Назва виду контролю |
| `color` | `String` | HEX-колір |
| `bal5` | `Integer` | Оцінка (5-бальна) |
| `bal100` | `Integer` | Оцінка (100-бальна) |
| `ballEcts` | `String` | Літера ECTS (`ballEcts`, дві `l`) |
| `date` | `String` | Дата (`DD.MM.YYYY`) |
| `semesterNumber` | `Integer` | Наскрізний номер семестру |
| `bal` | `Integer` | Дублює `bal5` (**тут число**) |

### Statistics

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `count` | `Integer` | Кількість оцінок |
| `value` | `Integer` | Сума `bal100` (середнє = `value / count`) |
| `A` `B` `C` `D` `E` `F` `FX` | `Integer` | Кількість оцінок відповідної літери |

### SemesterStatistics

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `number` | `Integer` | Наскрізний номер семестру |
| `count` | `Integer` | Кількість оцінок |
| `value` | `Integer` | Сума `bal100` |
| `A` `B` `C` `D` `E` `F` `FX` | `Integer` | Кількість оцінок відповідної літери |

### SessionMark

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `type` | `Integer` | Код виду контролю (див. [Коди](#коди)) |
| `typeName` | `String` | Назва виду контролю |
| `discipline` | `String` | Назва дисципліни |
| `date` | `String` | Дата (`DD.MM.YYYY`) |
| `hours` | `Integer` | Години (може бути `0`) |
| `bal5` | `Integer` | Оцінка (5-бальна) |
| `bal` | `String` | Дублює `bal5` (**тут рядок**) |
| `bal100` | `Integer` | Оцінка (100-бальна) |
| `ects` | `Integer` | Кредити ECTS (може бути `0`) |
| `ballEcts` | `String` | Літера ECTS |
| `teacherId` | `Integer` | ID викладача (`= LessonPeriod.teacherP1`) |
| `teacherName` | `String` | Повний ПІБ викладача |

---

## Коди

**Види контролю (`OverallMark.type`, `SessionMark.type`)**

| `type` | `typeName` | `color` |
| :---: | :--- | :--- |
| `0` | Екзамен | `#ffe1e1` |
| `2` | Диф.залік | `#d6d6bd` |
| `3` | Курсова | `#d3ffff` |

**Типи занять (`LessonPeriod.type`)**

| `type` | `typeStr` | Примітка |
| :---: | :--- | :--- |
| `0` | `""` | Прихований слот (`r1: 0`) |
| `5` | `Екзамен` | — |

---

## Нюанси

- **`studentId`:** поле `additionalData.studentId` може бути `null`; у `/time-table/student` передається `accounts[].id`.
- **Тип `bal`:** `Integer` у `OverallMark`, але `String` у `SessionMark` — безпечніше читати `bal5`.
- **Неймінг:** змішані `camelCase` і `snake_case` (`app_key`, `access_token`, `semester_statistics`), а також `specialityId` поруч із `specialtyName` та `ballEcts`.
- **Дати:** розклад — `YYYY-MM-DD` (і `YYYY-MM-DD HH:MM:SS` для `dateUpdated`), профіль та оцінки — `DD.MM.YYYY`.
- **Приховані пари:** фільтрувати за `r1 !== 0 && disciplineId !== 0`.
- **Статистика:** `statistics.value` — сума `bal100`, а не середній бал.
- **Порожній `POST`:** `/additional/exam/overall-performance` надсилається без тіла (`Content-Length: 0`).
- **Різні заголовки відповіді:** `/login`, `/time-table/student` і `/student/semester-list` віддають `X-Powered-By: ASU MKR` та security-заголовки, маршрути `/additional/*` — скорочений набір.

---

## Швидкий старт

Node.js 22+ (нативний `fetch`):

```js
const BASE_URL = 'https://api.portal.nupp.edu.ua';

async function request(path, { method = 'GET', token, body } = {}) {
  const res = await fetch(`${BASE_URL}${path}`, { method, headers: { 'Accept-Language': 'uk', 'Content-Type': 'application/json', ...(token && { Authorization: `Bearer ${token}` }),
    },
    body: body ? JSON.stringify(body) : undefined,
  });

  if (!res.ok) throw new Error(`HTTP ${res.status} on${path}`);
  return res.json();
}

const { access_token: token } = await request('/login', {
  method: 'POST',
  body: {
    username: process.env.NUPP_USERNAME,
    password: process.env.NUPP_PASSWORD,
    app_key: process.env.NUPP_APP_KEY,
  },
});

const user = await request('/additional/user/info', { token });
const studentId = (user.accounts.find((a) => a.isSelected) ?? user.accounts[0]).id;

const schedule = await request('/time-table/student', {
  method: 'POST',
  token,
  body: {
    dateStart: '2026-12-24',
    dateEnd: '2026-12-31',
    studentId,
  },
});
```

---

## TODO на майбутнє

- [ ] Коди й формат помилок (`401`, `403`, `422`, `500`)
- [ ] Час життя `access_token`, refresh / `logout`
- [ ] Решта кодів `LessonPeriod.type` (лекція, практика, лабораторна) і `type` оцінок
- [ ] Інші розділи додатка (новини, сповіщення, борги, пошук по групі/викладачу)
