<img src="docs/banner.png" width="100%" alt="My Day">

# My Day

<img src="https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/JavaScript-C9A400?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">

[日本語](#日本語) | [한국어](#한국어)

## 日本語

やること・習慣・気分を記録し、1週間を振り返るための Web アプリです。画面は日本語と韓国語を切り替えられます。

| | |
|---|---|
| **練習した技術** | JavaScript だけの SPA、多言語対応、メール送信、ログ設計 |
| **期間** | 2026.11 |
| **人数** | 個人プロジェクト |
| **技術** | Java 17, Spring Boot 4, JdbcTemplate, MySQL, JavaScript |

### 🙋 担当したこと

- 会員登録（メール認証）、ログイン、パスワード再設定
- チェックリスト、習慣、日記、集中タイマー
- 週ごとの集計とグラフ、メールレポート
- データの書き出し（JSON / CSV）、アカウント削除

### 💡 ポイント

- エラーメッセージやメールの文面も 2 言語に対応しています
- ログイン履歴を残し、短時間に失敗が続くと警告を記録します
- メールサーバーがなくても動作を確認できる開発モードがあります

### 🖼️ 画面

| 今日 | やること |
|---|---|
| ![今日](docs/today.png) | ![やること](docs/tasks.png) |

| 習慣 | 1週間の振り返り |
|---|---|
| ![習慣](docs/habits.png) | ![1週間の振り返り](docs/insights.png) |


### 🚀 動かし方

```bash
cp local.properties.example local.properties   # DB password
./mvnw spring-boot:run
```

http://localhost:8090 を開き、ログイン画面の体験アカウントから確認できます。DB とテーブルは自動で作成されます。

---

## 한국어

할 일·습관·기분을 기록하고 한 주를 돌아보는 웹 앱입니다. 화면은 한국어와 일본어로 바꿀 수 있습니다.

| | |
|---|---|
| **연습한 기술** | JavaScript만 쓴 SPA, 다국어, 메일 발송, 로그 설계 |
| **기간** | 2026.11 |
| **인원** | 개인 프로젝트 |
| **기술** | Java 17, Spring Boot 4, JdbcTemplate, MySQL, JavaScript |

### 🙋 담당한 부분

- 회원가입(이메일 인증), 로그인, 비밀번호 재설정
- 체크리스트, 습관, 일기, 집중 타이머
- 주간 집계와 그래프, 이메일 리포트
- 데이터 내보내기(JSON / CSV), 계정 삭제

### 💡 포인트

- 오류 메시지와 메일 문구까지 두 언어를 지원합니다
- 로그인 기록을 남기고, 짧은 시간에 실패가 반복되면 경고를 기록합니다
- 메일 서버가 없어도 확인할 수 있는 개발 모드가 있습니다

### 🖼️ 화면

| 오늘 | 할 일 |
|---|---|
| ![오늘](docs/today.png) | ![할 일](docs/tasks.png) |

| 습관 | 한 주 돌아보기 |
|---|---|
| ![습관](docs/habits.png) | ![한 주 돌아보기](docs/insights.png) |


### 🚀 실행 방법

```bash
cp local.properties.example local.properties   # DB password
./mvnw spring-boot:run
```

http://localhost:8090 의 로그인 화면에서 체험 계정으로 볼 수 있습니다. DB와 테이블은 자동으로 만들어집니다.
