<div align="center">
  <h1>eUniversity NUPP API</h1>

  <p>
    <img src="https://img.shields.io/badge/STATUS-UNOFFICIAL-orange?style=for-the-badge" alt="Unofficial">
    <img src="https://img.shields.io/badge/API-portal.nupp.edu.ua-0057b7?style=for-the-badge" alt="Base URL">
    <img src="https://img.shields.io/badge/VERIFIED-2027--01--02-ffd700?style=for-the-badge" alt="Verified">
  </p>

  <p>
    Неофіційна документація REST API додатка <strong>eUniversity</strong> НУПП імені Юрія Кондратюка.<br>
    <a href="https://play.google.com/store/apps/details?id=com.nupp.euniversity">Google Play</a> ·
    <a href="https://apps.apple.com/app/id6739423337">App Store</a>
  </p>
</div>

> [!WARNING]
> **Це НЕОФІЦІЙНА документація.** Проєкт не афілійований з НУПП імені Юрія Кондратюка та створений виключно з навчально-дослідницькою метою. Усі токени, паролі, персональні та фінансові дані у прикладах знеособлені.


## Зміст

- [Загальне](#загальне)
- [Методи](#методи): [Вхід](#вхід) · [Профіль](#профіль) · [Фото профілю](#фото-профілю) · [Фінанси](#фінанси) · [Розклад студента](#розклад-студента) · [Розклад викладача](#розклад-викладача) · [Розклад кабінету](#розклад-кабінету) · [Список семестрів](#список-семестрів) · [Список груп](#список-груп) · [Студенти групи](#студенти-групи) · [Список кабінетів](#список-кабінетів) · [Індивідуальний план](#індивідуальний-план) · [Загальна успішність](#загальна-успішність) · [Сесія за семестр](#сесія-за-семестр) · [Атестація](#атестація) · [Пошук викладачів](#пошук-викладачів) · [Фото викладача](#фото-викладача) · [Сезонні теми](#сезонні-теми)
- [Типи даних](#типи-даних): [LoginResponse](#loginresponse) · [UserInfo](#userinfo) · [Account](#account) · [AdditionalData](#additionaldata) · [FinanceInfo](#financeinfo) · [ScheduleDay](#scheduleday) · [Lesson](#lesson) · [LessonPeriod](#lessonperiod) · [Semester](#semester) · [Group](#group) · [GroupStudent](#groupstudent) · [Classroom](#classroom) · [PlanDiscipline](#plandiscipline) · [TeacherModel](#teachermodel) · [OverallPerformance](#overallperformance) · [OverallMark](#overallmark) · [Statistics](#statistics) · [SemesterStatistics](#semesterstatistics) · [SessionMark](#sessionmark) · [AttestationResponse](#attestationresponse) · [AttestationDiscipline](#attestationdiscipline) · [AttestationMark](#attestationmark) · [AttestationTeacher](#attestationteacher) · [Attestation](#attestation) · [TeacherSearchResult](#teachersearchresult) · [SeasonalThemesResponse](#seasonalthemesresponse) · [SeasonalTheme](#seasonaltheme)
- [Коди](#коди) · [Нюанси](#нюанси) · [TODO](#todo)

<br><br>

## Загальне

| Параметр | Значення |
| :--- | :--- |
| Base URL | `https://api.portal.nupp.edu.ua` |
| Формат | JSON (`application/json; charset=UTF-8`), фото профілю та викладача — `image/png` |
| Авторизація | `Authorization: Bearer <ACCESS_TOKEN>` (крім `/login`, `/additional/app/seasonal-themes`, `/time-table/teacher`, `/time-table/classroom`, `/list/groups`, `/list/students-by-group` і `/list/classrooms`) |
| Заголовки | `Accept-Language: uk`, `Content-Type: application/json`, `Accept-Encoding: gzip` |
| User-Agent | `Dart/3.10 (dart:io)` – `Dart/3.12 (dart:io)` (залежно від версії додатка) |
| Бекенд | `Apache/2.4.72 (Debian)`, `X-Powered-By: ASU MKR` (на частині маршрутів) |
| Cookies | Відповіді ставлять `_csrf` (`HttpOnly; SameSite=Lax`), але Bearer-запити працюють без нього |

<br><br>

## Методи

| Метод | Шлях | Auth | Опис |
| :---: | :--- | :---: | :--- |
| `POST` | [`/login`](#вхід) | Ні | Отримати `access_token` |
| `GET` | [`/additional/user/info`](#профіль) | Так | Дані користувача та навчальних профілів |
| `GET` | [`/additional/user/photo`](#фото-профілю) | Так | Аватар студента (`PNG`) |
| `GET` | [`/additional/user/finance`](#фінанси) | Так | Контракт, вартість семестру, борг і остання оплата |
| `POST` | [`/time-table/student`](#розклад-студента) | Так | Розклад пар за період |
| `POST` | [`/time-table/teacher`](#розклад-викладача) | Ні | Розклад пар викладача за період |
| `POST` | [`/time-table/classroom`](#розклад-кабінету) | Ні | Розклад пар кабінету за період |
| `GET` | [`/student/semester-list`](#список-семестрів) | Так | Список семестрів |
| `POST` | [`/list/groups`](#список-груп) | Ні | Список груп факультету |
| `POST` | [`/list/students-by-group`](#студенти-групи) | Ні | Список студентів групи |
| `POST` | [`/list/classrooms`](#список-кабінетів) | Ні | Список усіх кабінетів |
| `POST` | [`/additional/plan/individual`](#індивідуальний-план) | Так | Індивідуальний навчальний план за семестр |
| `POST` | [`/additional/exam/overall-performance`](#загальна-успішність) | Так | Усі оцінки та статистика |
| `POST` | [`/additional/exam/session`](#сесія-за-семестр) | Так | Відомість за конкретний семестр |
| `POST` | [`/additional/attestation/my-marks`](#атестація) | Так | Атестаційні оцінки за семестр |
| `POST` | [`/other/search-teachers`](#пошук-викладачів) | Так | Пошук викладачів за ПІБ |
| `GET` | [`/additional/teacher-photo/{teacherId}`](#фото-викладача) | Так | Фото викладача (`PNG`) |
| `GET` | [`/additional/app/seasonal-themes`](#сезонні-теми) | Ні | Активна сезонна тема та її декорації |

<br>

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

<br>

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

<br>

### Фото профілю

```http
GET /additional/user/photo
```

Повертає бінарний `image/png` (`Cache-Control: private, max-age=604800`, `Vary: Authorization`, `Transfer-Encoding: chunked`). Додаток не передає `Accept-Language` та `Content-Type`.

**Повертає:** `Binary (image/png)`

<br>

### Фінанси

```http
GET /additional/user/finance
```

Повертає дані про контракт, вартість семестру, заборгованість та останній платіж. Параметрів немає.

**Повертає:** [`FinanceInfo`](#financeinfo)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "contractNumber": "00.000-00",
  "date": "24.12.2026",
  "facultyName": "ННІІТтР",
  "semesterCost": 15000,
  "debt": 0.0,
  "semesterDebt": 0,
  "paymentType": "Семестрова",
  "lastPaymentAmount": 15000,
  "lastPaymentDate": "01.09.2026"
}
```
</details>

<br>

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
            "chairName": "Кафедра інформатики",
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

<br>

### Розклад викладача

```http
POST /time-table/teacher
```

Повертає розклад занять викладача за вказаний діапазон дат. Формат відповіді ідентичний [`POST /time-table/student`](#розклад-студента). Авторизація не потрібна.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `dateStart` | `String` | Так | Початок періоду (`YYYY-MM-DD`) |
| `dateEnd` | `String` | Так | Кінець періоду (`YYYY-MM-DD`; приймається й без провідних нулів, напр. `2027-1-5`) |
| `teacherId` | `Integer` | Так | ID викладача (`TeacherSearchResult.id`, `TeacherModel.id`, `SessionMark.teacherId` або `LessonPeriod.teacherP1`) |

**Повертає:** `Array of` [`ScheduleDay`](#scheduleday)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "date": "2026-01-20",
    "lessons": [
      {
        "number": 1,
        "periods": [
          {
            "r1": 342776,
            "rz14": 510,
            "rz15": 590,
            "disciplineId": 3228,
            "educationDisciplineId": 85231,
            "disciplineFullName": "Основи програмування",
            "disciplineShortName": "ОП",
            "classroom": "101Л",
            "timeStart": "08:30",
            "timeEnd": "09:50",
            "teachersName": "Петренко П.П., Іваненко І.І.",
            "teachersNameFull": "Петренко Петро Петрович, Іваненко Іван Іванович",
            "teacherP1": 86,
            "type": 13,
            "typeStr": "Дод",
            "dateUpdated": "2026-01-05 10:26:27",
            "nonstandardTime": false,
            "groups": "101-КІ, д1КІ",
            "chairName": "Кафедра інформатики",
            "extraText": false,
            "lessonYear": 2025,
            "semester": 0,
            "notice": "",
            "info": ""
          }
        ]
      },
      {
        "number": 2,
        "periods": [
          {
            "r1": 342776,
            "rz14": 600,
            "rz15": 680,
            "disciplineId": 3228,
            "educationDisciplineId": 85231,
            "disciplineFullName": "Основи програмування",
            "disciplineShortName": "ОП",
            "classroom": "101Л",
            "timeStart": "10:00",
            "timeEnd": "11:20",
            "teachersName": "Петренко П.П., Іваненко І.І.",
            "teachersNameFull": "Петренко Петро Петрович, Іваненко Іван Іванович",
            "teacherP1": 86,
            "type": 13,
            "typeStr": "Дод",
            "dateUpdated": "2026-01-05 10:26:35",
            "nonstandardTime": false,
            "groups": "101-КІ, д1КІ",
            "chairName": "Кафедра інформатики",
            "extraText": false,
            "lessonYear": 2025,
            "semester": 0,
            "notice": "",
            "info": ""
          }
        ]
      },
      {
        "number": 3,
        "periods": [
          {
            "r1": 342776,
            "rz14": 690,
            "rz15": 770,
            "disciplineId": 3228,
            "educationDisciplineId": 85231,
            "disciplineFullName": "Основи програмування",
            "disciplineShortName": "ОП",
            "classroom": "101Л",
            "timeStart": "11:30",
            "timeEnd": "12:50",
            "teachersName": "Петренко П.П., Іваненко І.І.",
            "teachersNameFull": "Петренко Петро Петрович, Іваненко Іван Іванович",
            "teacherP1": 86,
            "type": 13,
            "typeStr": "Дод",
            "dateUpdated": "2026-01-05 10:26:43",
            "nonstandardTime": false,
            "groups": "101-КІ, д1КІ",
            "chairName": "Кафедра інформатики",
            "extraText": false,
            "lessonYear": 2025,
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

<br>

### Розклад кабінету

```http
POST /time-table/classroom
```

Повертає розклад занять у вказаному кабінеті за вказаний діапазон дат. Формат відповіді ідентичний [`POST /time-table/student`](#розклад-студента). Авторизація не потрібна.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `dateStart` | `String` | Так | Початок періоду (`YYYY-MM-DD`) |
| `dateEnd` | `String` | Так | Кінець періоду (`YYYY-MM-DD`) |
| `classroomId` | `Integer` | Так | ID кабінету (`Classroom.id` із [`POST /list/classrooms`](#список-кабінетів)) |

**Повертає:** `Array of` [`ScheduleDay`](#scheduleday)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "date": "2026-11-20",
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
            "disciplineFullName": "Основи програмування",
            "disciplineShortName": "ОП",
            "classroom": "Ауд. 101",
            "timeStart": "08:30",
            "timeEnd": "09:50",
            "teachersName": "Петренко П.П.",
            "teachersNameFull": "Петренко Петро Петрович",
            "teacherP1": 86,
            "type": 1,
            "typeStr": "Лк",
            "dateUpdated": "2026-11-16 16:11:53",
            "nonstandardTime": false,
            "groups": "101-КІ",
            "chairName": "Кафедра інформатики",
            "extraText": false,
            "lessonYear": 2026,
            "semester": 0,
            "notice": "",
            "info": ""
          }
        ]
      },
      {
        "number": 2,
        "periods": [
          {
            "r1": 350002,
            "rz14": 600,
            "rz15": 680,
            "disciplineId": 225,
            "educationDisciplineId": 70001,
            "disciplineFullName": "Основи програмування",
            "disciplineShortName": "ОП",
            "classroom": "Ауд. 101",
            "timeStart": "10:00",
            "timeEnd": "11:20",
            "teachersName": "Петренко П.П.",
            "teachersNameFull": "Петренко Петро Петрович",
            "teacherP1": 86,
            "type": 2,
            "typeStr": "Пз",
            "dateUpdated": "2026-11-16 16:12:07",
            "nonstandardTime": false,
            "groups": "101-КІ",
            "chairName": "Кафедра інформатики",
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

<br>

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

<br>

### Список груп

```http
POST /list/groups
```

Повертає список груп вказаного факультету / інституту. Авторизація не потрібна.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `facultyId` | `Integer` | Так | ID факультету / інституту (`AdditionalData.facultyId` із [`GET /additional/user/info`](#профіль)) |

**Повертає:** `Array of` [`Group`](#group)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "id": 5001,
    "name": "101-КІ",
    "course": 1,
    "priority": 0,
    "educationForm": 0
  },
  {
    "id": 5002,
    "name": "102-КІ",
    "course": 1,
    "priority": 0,
    "educationForm": 0
  },
  {
    "id": 5003,
    "name": "201-ПМ",
    "course": 2,
    "priority": 0,
    "educationForm": 0
  },
  {
    "id": 5004,
    "name": "д1-КІ",
    "course": 1,
    "priority": 0,
    "educationForm": 2
  }
]
```
</details>

<br>

### Студенти групи

```http
POST /list/students-by-group
```

Повертає список студентів вказаної групи. Авторизація не потрібна.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `groupId` | `Integer` | Так | ID групи (`Group.id` із [`POST /list/groups`](#список-груп)) |

**Повертає:** `Array of` [`GroupStudent`](#groupstudent)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "id": 90001,
    "firstName": "Іван",
    "secondName": "Іванович",
    "lastName": "Іваненко"
  },
  {
    "id": 90002,
    "firstName": "Петро",
    "secondName": "Петрович",
    "lastName": "Петренко"
  },
  {
    "id": 90003,
    "firstName": "Олена",
    "secondName": "",
    "lastName": "Сидоренко"
  }
]
```
</details>

<br>

### Список кабінетів

```http
POST /list/classrooms
```

Повертає список усіх кабінетів (аудиторій, лабораторій, онлайн-майданчиків тощо). Авторизація не потрібна; тіло запиту не обов'язкове (можна надіслати порожній `POST`).

**Повертає:** `Array of` [`Classroom`](#classroom)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "id": 7001,
    "name": "Ауд. 101",
    "countPlace": 30,
    "type": 0,
    "note": "Лекційна"
  },
  {
    "id": 7002,
    "name": "Ауд. 202",
    "countPlace": 24,
    "type": 0,
    "note": "Лабораторія"
  },
  {
    "id": 7003,
    "name": "Ауд. 305",
    "countPlace": 16,
    "type": 0,
    "note": "Практична"
  },
  {
    "id": 7004,
    "name": "Дистанційно",
    "countPlace": 999,
    "type": 1,
    "note": "Онлайн"
  }
]
```
</details>

<br>

### Індивідуальний план

```http
POST /additional/plan/individual
```

Повертає дисципліни індивідуального навчального плану за обраний семестр.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `year` | `Integer` | Так | Рік початку навчального року (`Semester.year`) |
| `semester` | `Integer` | Так | Півріччя (`Semester.semester`: `0` — осінь, `1` — весна) |
| `semesterId` | `Integer` | Так | Внутрішній ID семестру (`Semester.id`) |

**Повертає:** `Array of` [`PlanDiscipline`](#plandiscipline)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "uo1": 80001,
    "uo28": 0,
    "disciplineName": "Web-дизайн та Web-програмування",
    "departmentName": "20 ЕПтаМ",
    "departmentFullName": "Кафедра економіки, підприємництва та маркетингу",
    "ucx5": 3,
    "annotations": [],
    "group": null,
    "hours": 120,
    "credit": 4,
    "type1": 20,
    "type2": 20,
    "type3": null,
    "type4": null,
    "control": [
      "Диф.залік"
    ]
  },
  {
    "uo1": 70001,
    "uo28": 0,
    "disciplineName": "Комп'ютерна логіка",
    "departmentName": "Кафедра інформатики",
    "departmentFullName": "Кафедра комп’ютерних та інформаційних технологій і систем",
    "ucx5": 0,
    "annotations": [],
    "group": null,
    "hours": 90,
    "credit": 3,
    "type1": 20,
    "type2": null,
    "type3": null,
    "type4": 16,
    "control": [
      "Курсова робота",
      "Екзамен"
    ],
    "teachers": [
      "Петренко Петро Петрович"
    ],
    "teacher_models": [
      {
        "id": 86,
        "name": "Петренко Петро Петрович"
      }
    ]
  }
]
```
</details>

<br>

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

<br>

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

<br>

### Атестація

```http
POST /additional/attestation/my-marks
```

Повертає атестаційні оцінки студента за вказаний семестр. Без Bearer-токена повертає `401 Unauthorized`.

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `semester` | `Integer` | Так | ID семестру (`Semester.id` із [`GET /student/semester-list`](#список-семестрів)) |

**Повертає:** [`AttestationResponse`](#attestationresponse)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "data": [
    {
      "discipline": "Основи програмування",
      "type": 1,
      "marks": [
        {
          "index": 1,
          "mark": 3,
          "teacher": {
            "id": 86,
            "lastName": "Петренко",
            "firstName": "Петро",
            "secondName": "Петрович"
          },
          "issetMarks": true
        }
      ]
    },
    {
      "discipline": "Комп'ютерна логіка",
      "type": 1,
      "marks": [
        {
          "index": 1,
          "mark": 4,
          "teacher": {
            "id": 80,
            "lastName": "Сидоренко",
            "firstName": "Іван",
            "secondName": "Олексійович"
          },
          "issetMarks": true
        }
      ]
    },
    {
      "discipline": "Вебтехнології",
      "type": 1,
      "marks": [
        {
          "index": 1,
          "mark": null,
          "teacher": {
            "id": 11,
            "lastName": "Петренко",
            "firstName": "Ірина",
            "secondName": "Петрівна"
          },
          "issetMarks": false
        }
      ]
    }
  ],
  "attestations": [
    {
      "index": 1,
      "name": "Міжсесійний контроль знань"
    }
  ]
}
```
</details>

<br>

### Пошук викладачів

```http
POST /other/search-teachers
```

Шукає викладачів за запитом (підтримується нижній регістр).

| Параметр | Тип | Обов'язковий | Опис |
| :--- | :--- | :---: | :--- |
| `name` | `String` | Так | Прізвище або частина імені |

**Повертає:** `Array of` [`TeacherSearchResult`](#teachersearchresult)

<details><summary>Приклад <code>200 OK</code></summary>

```json
[
  {
    "id": 29,
    "firstName": "Ірина",
    "secondName": "Іванівна",
    "lastName": "Петренко",
    "chairName": "Кафедра економіки, підприємництва та маркетингу"
  },
  {
    "id": 86,
    "firstName": "Петро",
    "secondName": "Петрович",
    "lastName": "Петренко",
    "chairName": "Кафедра комп’ютерних та інформаційних технологій і систем"
  }
]
```
</details>

<br>

### Фото викладача

```http
GET /additional/teacher-photo/{teacherId}
```

Завантажує фото викладача за його ID. Повертає бінарний `image/png` із заголовками `Content-Type: image/png` та `Content-Transfer-Encoding: binary`.

| Параметр | Розташування | Тип | Обов'язковий | Опис |
| :--- | :--- | :--- | :---: | :--- |
| `teacherId` | path | `Integer` | Так | ID викладача (`TeacherSearchResult.id`, `TeacherModel.id`, `SessionMark.teacherId` або `LessonPeriod.teacherP1`) |

**Повертає:** `Binary (image/png)`

<br>

### Сезонні теми

```http
GET /additional/app/seasonal-themes
```

Повертає поточний час сервера та список активних сезонних тем (оформлення, іконки, декорації). Параметрів немає. Авторизація не потрібна; відповідь кешується (`Cache-Control: public, max-age=3600`, `Vary: Accept-Language`).

**Повертає:** [`SeasonalThemesResponse`](#seasonalthemesresponse)

<details><summary>Приклад <code>200 OK</code></summary>

```json
{
  "serverTime": 1798560853,
  "themes": [
    {
      "code": "new_year",
      "start": 1796076000,
      "end": 1799964000,
      "icon": true,
      "decorations": true
    }
  ]
}
```
</details>

<br><br>

## Типи даних

<br>

### LoginResponse

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `access_token` | `String` | Непрозорий Bearer-токен (не JWT) |

<br>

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

<br>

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

<br>

### AdditionalData

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `blockedByDekanat` | `Boolean` | Блокування деканатом |
| `facultyId` | `Integer` | ID факультету / інституту |
| `facultyName` | `String` | Коротка назва (`"ННІ ІТР"`) |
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

<br>

### FinanceInfo

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `contractNumber` | `String` | Номер контракту |
| `date` | `String` | Дата актуальності (`DD.MM.YYYY`) |
| `facultyName` | `String` | Скорочена назва інституту (у перевіреній відповіді `"ННІІТтР"`) |
| `semesterCost` | `Float` | Вартість навчання за семестр |
| `debt` | `Float` | Загальна заборгованість |
| `semesterDebt` | `Float` | Заборгованість за семестр |
| `paymentType` | `String` | Тип оплати (напр., `"Семестрова"`) |
| `lastPaymentAmount` | `Float` | Сума останнього платежу (числове поле, перевірено за маскою) |
| `lastPaymentDate` | `String` | Дата останнього платежу (рядкове поле, імовірно `DD.MM.YYYY`) |

<br>

### ScheduleDay

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `date` | `String` | Дата (`YYYY-MM-DD`) |
| `lessons` | `Array of` [`Lesson`](#lesson) | Пари за день |

<br>

### Lesson

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `number` | `Integer` | Номер пари |
| `periods` | `Array of` [`LessonPeriod`](#lessonperiod) | Слоти / підгрупи |

<br>

### LessonPeriod

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `r1` | `Integer` | ID запису (`0` для прихованого слоту) |
| `rz14` | `Integer` | Початок у хвилинах від `00:00` (`510` = `08:30`) |
| `rz15` | `Integer` | Кінець у хвилинах від `00:00` (`590` = `09:50`) |
| `disciplineId` | `Integer` | ID дисципліни (`0` для прихованого слоту) |
| `educationDisciplineId` | `Integer` | ID навчальної дисципліни (`= PlanDiscipline.uo1`) |
| `disciplineFullName` | `String` | Повна назва |
| `disciplineShortName` | `String` | Коротка назва або `"Приховано з DD.MM.YYYY"` |
| `classroom` | `String` | Аудиторія |
| `timeStart` | `String` | Початок (`HH:MM`) |
| `timeEnd` | `String` | Кінець (`HH:MM`) |
| `teachersName` | `String` | Скорочений ПІБ викладача |
| `teachersNameFull` | `String` | Повний ПІБ викладача |
| `teacherP1` | `Integer` | ID викладача (`= SessionMark.teacherId`, `TeacherModel.id`, `TeacherSearchResult.id`) |
| `type` | `Integer` | Код типу пари (див. [Коди](#коди)) |
| `typeStr` | `String` | Назва типу пари |
| `dateUpdated` | `String` | Час зміни (`YYYY-MM-DD HH:MM:SS`) |
| `nonstandardTime` | `Boolean` | Нестандартні дзвінки |
| `groups` | `String` | Група / групи |
| `chairName` | `String` | Кафедра (`= PlanDiscipline.departmentName`) |
| `extraText` | `Boolean` | Чи є додатковий текст у `notice` |
| `lessonYear` | `Integer` | Рік |
| `semester` | `Integer` | Півріччя (`0` — осіннє) |
| `notice` | `String` | Примітка (може містити HTML, напр. посилання на Zoom) |
| `info` | `String` | Додаткова інформація |

<br>

### Semester

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | Внутрішній ID (передається як `semesterId` у `/additional/plan/individual`) |
| `year` | `Integer` | Рік початку навчального року |
| `semester` | `Integer` | Півріччя (`0` — осінь, `1` — весна) |
| `course` | `Integer` | Курс (`1`–`4`) |
| `number` | `Integer` | Наскрізний номер (передається як `semester` у `/additional/exam/session`) |

<br>

### Group

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID групи |
| `name` | `String` | Назва групи |
| `course` | `Integer` | Курс (`1`–`4`) |
| `priority` | `Integer` | Пріоритет (у вибірці завжди `0`) |
| `educationForm` | `Integer` | Код форми навчання (`0` — денна; у вибірці також `1` і `2`) |

<br>

### GroupStudent

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID студента |
| `firstName` | `String` | Ім'я |
| `secondName` | `String` | По батькові (може бути порожнім) |
| `lastName` | `String` | Прізвище |

<br>

### Classroom

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID кабінету |
| `name` | `String` | Назва кабінету |
| `countPlace` | `Integer` | Кількість місць (трапляються `0` і `999`, напр. для онлайн-майданчиків) |
| `type` | `Integer` | Код типу (у вибірці `0` і `1`; призначення не підтверджено) |
| `note` | `String` | Примітка / призначення (напр., `"Лекційна"`, `"Лабораторія"`, `"Онлайн"`) або порожній рядок |

<br>

### PlanDiscipline

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `uo1` | `Integer` | ID навчальної дисципліни (`= LessonPeriod.educationDisciplineId`) |
| `uo28` | `Integer` | Службовий прапорець (`0` у перевіреній вибірці) |
| `disciplineName` | `String` | Назва дисципліни |
| `departmentName` | `String` | Коротка назва кафедри (`= LessonPeriod.chairName`) |
| `departmentFullName` | `String` | Повна назва кафедри |
| `ucx5` | `Integer` | Категорія/код (у вибірці `0`, `2`, `3`; призначення не підтверджено) |
| `annotations` | `Array` | У вибірці порожній масив `[]` |
| `group` | `null \| String` | У вибірці завжди `null` |
| `hours` | `Integer` | Загальна кількість годин |
| `credit` | `Float` | Кількість кредитів ECTS |
| `type1` `type2` `type3` `type4` | `Integer \| null` | Імовірно розподіл аудиторних годин за видами занять (не підтверджено) |
| `control` | `Array of String` | Форми контролю (напр., `"Екзамен"`, `"Диф.залік"`, `"РГР"`, `"Курсова робота"`) |
| `teachers` | `Array of String` | *Опціональне.* Повні ПІБ викладачів |
| `teacher_models` | `Array of` [`TeacherModel`](#teachermodel) | *Опціональне.* Викладачі з ID |

<br>

### TeacherModel

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID викладача |
| `name` | `String` | Повний ПІБ |

<br>

### OverallPerformance

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `marks` | `Array of` [`OverallMark`](#overallmark) | Усі виставлені оцінки |
| `statistics` | [`Statistics`](#statistics) | Загальна статистика |
| `semester_statistics` | `Array of` [`SemesterStatistics`](#semesterstatistics) | Розбивка по семестрах |

<br>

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

<br>

### Statistics

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `count` | `Integer` | Кількість оцінок |
| `value` | `Integer` | Сума `bal100` (середнє = `value / count`) |
| `A` `B` `C` `D` `E` `F` `FX` | `Integer` | Кількість оцінок відповідної літери |

<br>

### SemesterStatistics

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `number` | `Integer` | Наскрізний номер семестру |
| `count` | `Integer` | Кількість оцінок |
| `value` | `Integer` | Сума `bal100` |
| `A` `B` `C` `D` `E` `F` `FX` | `Integer` | Кількість оцінок відповідної літери |

<br>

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

<br>

### AttestationResponse

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `data` | `Array of` [`AttestationDiscipline`](#attestationdiscipline) | Оцінки за дисциплінами |
| `attestations` | `Array of` [`Attestation`](#attestation) | Типи атестацій (відповідність за `index`) |

<br>

### AttestationDiscipline

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `discipline` | `String` | Назва дисципліни |
| `type` | `Integer` | Код типу (у вибірці завжди `1`, призначення не підтверджено) |
| `marks` | `Array of` [`AttestationMark`](#attestationmark) | Оцінки за атестаціями |

<br>

### AttestationMark

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `index` | `Integer` | Номер атестації (`= Attestation.index`) |
| `mark` | `Integer \| null` | Оцінка (5-бальна) або `null`, якщо не виставлена |
| `teacher` | [`AttestationTeacher`](#attestationteacher) | Викладач |
| `issetMarks` | `Boolean` | Чи виставлена оцінка (`false`, якщо `mark: null`) |

<br>

### AttestationTeacher

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID викладача |
| `lastName` | `String` | Прізвище |
| `firstName` | `String` | Ім'я |
| `secondName` | `String` | По батькові |

<br>

### Attestation

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `index` | `Integer` | Номер атестації (`1` у перевіреній вибірці) |
| `name` | `String` | Назва атестації (напр., `"Міжсесійний контроль знань"`) |

<br>

### TeacherSearchResult

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `id` | `Integer` | ID викладача (використовується в `/additional/teacher-photo/{teacherId}`) |
| `firstName` | `String` | Ім'я |
| `secondName` | `String` | По батькові |
| `lastName` | `String` | Прізвище |
| `chairName` | `String` | Повна назва кафедри |

<br>

### SeasonalThemesResponse

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `serverTime` | `Integer` | Поточний час сервера (Unix-час у секундах) |
| `themes` | `Array of` [`SeasonalTheme`](#seasonaltheme) | Активні сезонні теми |

<br>

### SeasonalTheme

| Поле | Тип | Опис |
| :--- | :--- | :--- |
| `code` | `String` | Код теми (напр., `"new_year"`) |
| `start` | `Integer` | Початок дії теми (Unix-час у секундах; у прикладі — `2026-12-01 00:00` за Києвом) |
| `end` | `Integer` | Кінець дії теми (Unix-час у секундах; у прикладі — `2027-01-15 00:00` за Києвом) |
| `icon` | `Boolean` | Чи показувати сезонну іконку |
| `decorations` | `Boolean` | Чи показувати сезонні декорації |

<br><br>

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
| `0` | `""` / `Конс` | Прихований слот (`r1: 0`) або консультація |
| `1` | `Лк` | Лекція |
| `2` | `Пз` | Практичне заняття |
| `4` | `Лб` | Лабораторна робота |
| `5` | `Екзамен` |  |
| `6` | `Зал` | Залік |
| `9` | `УЛк` | Призначення не підтверджено |
| `10` | `УПз` | Призначення не підтверджено |
| `13` | `Дод` | Додаткове заняття |
| `20` | `КонсЕкз` | Екзаменаційна консультація |

> У `typeStr` після типу можуть додаватися суфікси на кшталт `т.2/з.1` (наприклад, `"Пз  т.2/з.1"`) — числовий код `type` при цьому не змінюється.

<br><br>

## Нюанси

- **`studentId`:** поле `additionalData.studentId` може бути `null`; у `/time-table/student` передається `accounts[].id`.
- **Різне значення поля `semester`:** `/additional/exam/session` приймає `Semester.number` (наскрізний `1`–`8`), `/additional/attestation/my-marks` — `Semester.id`, а `/additional/plan/individual` — пару `Semester.semester` (`0`/`1`) + `Semester.id` (`semesterId`) + `Semester.year`.
- **Єдиний ID викладача:** `LessonPeriod.teacherP1`, `SessionMark.teacherId`, `TeacherModel.id`, `TeacherSearchResult.id` і `{teacherId}` у `/additional/teacher-photo/{teacherId}` — той самий ідентифікатор.
- **Опціональні поля в плані:** `teachers` і `teacher_models` можуть бути відсутні в елементах `PlanDiscipline` (наприклад, для вибіркових дисциплін без закріпленого викладача).
- **Різне форматування `facultyName`:** `"ННІ ІТР"` у `/additional/user/info`, але `"ННІІТтР"` у `/additional/user/finance`.
- **Тип `bal`:** `Integer` у `OverallMark`, але `String` у `SessionMark` — безпечніше читати `bal5`.
- **Неймінг:** змішані `camelCase` і `snake_case` (`app_key`, `access_token`, `semester_statistics`, `teacher_models`), а також `specialityId` поруч із `specialtyName` та `ballEcts`.
- **Дати:** розклад — `YYYY-MM-DD` (і `YYYY-MM-DD HH:MM:SS` для `dateUpdated`), профіль, фінанси та оцінки — `DD.MM.YYYY`.
- **Приховані пари:** фільтрувати за `r1 !== 0 && disciplineId !== 0`.
- **Онлайн-консультації:** у парах `type: 0` із `typeStr: "Конс"` зазвичай `classroom: "Дистанційно"`, `extraText: true`, а `notice` містить HTML із посиланням на Zoom, ідентифікатором конференції та кодом доступу.
- **Статистика:** `statistics.value` — сума `bal100`, а не середній бал.
- **Порожній `POST`:** `/additional/exam/overall-performance` надсилається без тіла (`Content-Length: 0`).
- **Різні заголовки відповіді:** `/login`, `/time-table/student`, `/student/semester-list` і `/other/search-teachers` віддають `X-Powered-By: ASU MKR` та security-заголовки, маршрути `/additional/*` — скорочений набір.

<br><br>

## TODO

- [ ] Коди й формат помилок (`401`, `403`, `422`, `500`)
- [ ] Час життя `access_token`, refresh / `logout`
- [x] Точні заголовки та тип відповіді `GET /additional/teacher-photo/{teacherId}`
- [ ] Підтвердити регістр ключів `TeacherSearchResult` із сирого JSON
- [ ] Розшифрувати `ucx5`, `type1`–`type4`, `uo28` і непусті `annotations` / `group` у `PlanDiscipline`
- [ ] Інші можливі коди `LessonPeriod.type` та решта `type` оцінок
