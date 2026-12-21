# Genealogy Tools (족보 연구 도구)

[English](README.md) · **한국어**

동아시아 기록을 다루는 족보 연구자를 위한 무료 도구입니다.

**이 저장소에 대하여:** 이곳은 다운로드 전용 사이트입니다. 바로 설치할 수 있는 앱과 다운로드 안내 페이지만 있으며,
소스 코드는 없습니다. 소스는 비공개로 보관하며, 새 버전은 관리자만 이곳에 올립니다. 문제나 제안은
[이슈](https://github.com/chulkeesung/gentools-bin/issues)로 남겨 주세요.

## 족보읽기 Reading Jokbo

족보를 읽기 위한 도구를 하나로 모은 앱입니다:

- **CJK-Year-Calculator (동양연도계산기)** - 한국·중국·일본의 재위 연도와 간지(육십갑자)를 서기 연도로 바꿉니다
- **Hanja→Hangul (한자→한글)** - 한자(漢字) 이름과 글을 한글로 바꾸고, 원하면 로마자까지 바꿉니다
- **Hangul→Roman (한글→로마자)** - 한글을 로마자로 바꿉니다 (국어의 로마자 표기법, 성씨는 관용 표기)
- **Korean-Chess (장기)** - 쉬어 가며 한 판

광고가 없고 계정도 필요 없습니다. 정보를 수집하지 않습니다. 다만 Name-Search는 검색 내용을 FamilySearch로 보냅니다.

| | Android 휴대폰 (`.apk`) | iPhone (웹 페이지) | 컴퓨터 (`.jar`) |
|---|---|---|---|
| 실행 환경 | Android 7.0 이상 | iPhone, iPad의 Safari | Java 26 이상이 설치된 Mac, Windows, Linux |
| 인터넷 없이 사용 | 모두 가능 | 처음 한 번 연 뒤 가능 | 가능 (Name-Search 제외) |
| 추가 기능 | | | FamilySearch 한국 족보 컬렉션에서 찾는 **Name-Search (이름 검색)** (인터넷과 FamilySearch 로그인 필요) |
| 모양 | 아이콘이 있는 앱 | 홈 화면 아이콘으로 여는 전체 화면 앱 | 컴퓨터에서 실행되는 프로그램이 보여 주는 웹 브라우저 페이지 |

## 다운로드

다운로드 링크를 누르면 바로 다운로드가 시작됩니다.

<!-- downloads:start -->
| | Windows | Android | iPhone | 컴퓨터 (Java) |
|---|---|---|---|---|
| **[족보읽기 Reading Jokbo](#족보읽기-reading-jokbo)** <br><sub>v1.1.0</sub> | 준비 중 | [.apk 다운로드](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.1.0-android.apk) | [Safari에서 열기](https://chulkeesung.github.io/gentools-run/) | [.jar 다운로드](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.1.0-desktop.jar) |

이전 버전: [족보읽기 Reading Jokbo 1.0.52 .apk](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.0.52-android.apk) · [족보읽기 Reading Jokbo 1.0.52 .jar](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.0.52-desktop.jar)
<!-- downloads:end -->

[`bin`](bin/) 폴더에는 현재 버전과 바로 이전 버전이 보관됩니다. Windows 설치 파일(`.exe`)이 나오기 전까지
Windows에서는 `.jar` 를 쓰세요.

- **Android 휴대폰:** [Android 휴대폰: `.apk` 설치와 사용](#android-휴대폰-apk-설치와-사용) 참고
- **iPhone:** [iPhone: Safari에서 사용](#iphone-safari에서-사용) 참고
- **컴퓨터:** [컴퓨터: `.jar` 설치와 실행](#컴퓨터-jar-설치와-실행) 참고

### 다운로드 확인 (선택)

`bin` 폴더에 [`SHA256SUMS.txt`](bin/SHA256SUMS.txt) 파일이 있습니다. 받은 파일을 확인하려면
`shasum -a 256 <받은-파일>` (Mac, Linux) 또는 `Get-FileHash <받은-파일>` (Windows PowerShell, 같은 숫자를 대문자로
보여 줌)을 실행하여 해당 줄과 비교하세요.

---

## Android 휴대폰: `.apk` 설치와 사용

화면에 나오는 버튼 이름은 휴대폰 제조사와 Android 버전에 따라 조금씩 다를 수 있습니다. 괄호 안은 영어로 설정된
휴대폰에서의 이름입니다.

### 설치 (약 2분)

1. **휴대폰에서** Chrome으로 **github.com/chulkeesung/gentools-bin** 를 엽니다 (또는 받은 링크를 엽니다).
2. **다운로드** 표에서 **.apk 다운로드** 를 누릅니다. 바로 다운로드가 시작됩니다. Chrome이 파일을 다운로드할지
   묻거나 위험할 수 있다고 경고하면 **다운로드** (Download) 또는 **무시하고 다운로드** (Download anyway)를 누릅니다.
   - 대신 GitHub의 파일 페이지가 열렸다면 (파일이 커서 보여 줄 수 없다고 나옵니다) **View raw** 를 누릅니다.
3. 다운로드가 끝나면 **열기** (Open)를 누릅니다 (또는 **Files** 앱 ▸ **다운로드** 에서 파일을 누릅니다).
4. **처음 한 번만**, Android가 이 출처의 알 수 없는 앱은 설치할 수 없다고 알립니다: **설정** (Settings)을 누르고
   **이 출처 허용** (Allow from this source)을 켠 다음 뒤로(◁) 돌아갑니다.
   - 삼성: **설정 ▸ 애플리케이션 ▸ ⋮ ▸ 특별한 접근 ▸ 출처를 알 수 없는 앱 설치 ▸ Chrome** (또는 **내 파일**) ▸ **허용**.
5. **설치** (Install)를 누릅니다. **Google Play 프로텍트** 가 모르는 앱이라고 알리면 (Google Play에서 받은 앱이
   아니기 때문입니다) **세부정보 더보기 ▸ 무시하고 설치** (More details ▸ Install anyway)를 누릅니다. 앱을
   검사할지 물으면 어느 쪽을 골라도 괜찮습니다.
6. **열기** (Open)를 누릅니다. 다음부터는 홈 화면이나 앱 목록의 **족보읽기 Reading Jokbo** 아이콘으로 엽니다.

설치가 끝나면 **이 출처 허용** 을 다시 꺼도 됩니다. 설치할 때만 필요합니다.

### 사용

아래쪽 메뉴에 **Hanja→Hangul**, **Hangul→Roman**, **CJK-Year-Calculator** (처음 열리는 화면), **Korean-Chess**,
**About** 이 있고, 맨 끝의 **EN ▾** 에서 화면 언어를 고릅니다: English 또는 한국어를 고르면 모든 화면에 적용되고,
앱이 기억합니다. **About** 에 앱 버전이 나옵니다.

- **CJK-Year-Calculator:** **Region** (한국, 중국, 일본)을 고른 뒤 왕조, 왕 또는 연호, 재위 연도를 목록에서
  고르거나 직접 입력합니다. 간지는 저절로 채워지며, 다른 간지를 고를 수도 있습니다 (재위 연도와 맞지 않으면 경고가
  나옵니다). 대한제국의 연호 (건양, 광무, 융희)는 목록에 해당 왕이 나오고, 변환하면 왕의 재위 연도도 알려 줍니다
  (광무 3년 = 고종 36년).
- **Hanja→Hangul** 과 **Hangul→Roman:** 한 줄에 이름 하나씩 입력하고 **Names** (성씨를 바르게 읽고 표기:
  金 → 김 → Kim) 또는 **Running text** 를 고릅니다. 읽는 법이 둘 이상인 글자는 확인하도록 목록으로 나오며,
  **Auto-resolve ambiguous** 를 고르면 하나를 골라 줍니다. 읽을 수 없는 한자는 **✍ Write a Hanja by hand** 를 눌러
  칸에 쓰고, 추천 글자(읽는 법과 함께 나옵니다) 가운데 맞는 것을 누르면 글에 들어갑니다. 찾는 글자가 없으면
  추천 글자 끝의 **More ›** (한국어 화면에서는 **다음 ›**)를 눌러 다음 글자들을 보고, 그 옆의 **‹ Back**
  (**‹ 이전**)으로 앞 쪽에 돌아갑니다.
- **Korean-Chess:** 컴퓨터나 다른 사람과 둡니다. 다른 메뉴를 쓰는 동안에도 판은 그대로 남습니다.
  **Background** (한국어 화면에서는 **배경색**)로 화면 색을 바꿀 수 있습니다(예: 눈이 덜 피로한 더 어둡거나 따뜻한 색).
  **Custom…** (한국어 화면에서는 **직접 고르기…**)로 원하는 색을 고를 수도 있습니다.

모든 기능이 인터넷 없이 작동하며, 고른 지역과 장기 기록은 휴대폰에 남습니다.

### 새 버전으로 업데이트

새 `.apk` 를 내려받아(1-3단계) **설치** 또는 **업데이트** (Update)를 누릅니다. 앱이 새 버전으로 바뀌고, 설정과
장기 기록은 그대로 남습니다. 새 버전 위에 이전 버전을 설치할 수는 없습니다.

### 삭제

앱 아이콘을 길게 누름 ▸ **앱 정보** (App info, 또는 ⓘ) ▸ **삭제** (Uninstall).

### 문제가 생기면

| 보이는 내용 | 해결 방법 |
|---|---|
| "앱이 설치되지 않았습니다" 또는 "패키지가 기존 패키지와 충돌합니다" (App not installed / package conflicts) | 다른 곳에서 받은 사본(시험판)이 이미 설치되어 있습니다. 그것을 삭제한 뒤 다시 설치하세요. |
| "패키지를 파싱하는 중 문제가 발생했습니다" (There was a problem parsing the package) | 다운로드가 중간에 끊겼거나 Android가 7.0보다 오래되었습니다. 파일을 다시 내려받으세요. |
| 다운로드 폴더에 파일이 없음 | Chrome ▸ ⋮ ▸ **다운로드**, 또는 **Files** 앱 ▸ **다운로드** 를 엽니다. |
| Play 프로텍트가 막음 | **세부정보 더보기 ▸ 무시하고 설치**. |

---

## iPhone: Safari에서 사용

iPhone에서는 앱처럼 작동하는 웹 페이지로 씁니다. 내려받을 파일도 없고 App Store도 필요 없습니다.

### 홈 화면에 추가 (한 번만)

1. **iPhone에서** **Safari** 로 **https://chulkeesung.github.io/gentools-run/** 을 엽니다 (또는 **다운로드** 표에서 **Safari에서 열기** 를 누릅니다).
2. 공유 버튼(화살표가 있는 네모) ▸ **홈 화면에 추가** (Add to Home Screen) ▸ **추가** (Add)를 누릅니다.
   **홈 화면에 추가** 가 보이지 않으면 목록을 아래로 내립니다.
3. 다음부터는 홈 화면의 **족보읽기** 아이콘으로 엽니다.

처음 한 번 연 뒤에는 인터넷 없이 작동합니다.

### 사용

Android 휴대폰과 같습니다: [사용](#사용) 참고. 화면 언어, 고른 지역과 장기 기록은 iPhone에 남습니다.

### 새 버전으로 업데이트

저절로 업데이트됩니다: iPhone이 인터넷에 연결되어 있을 때 앱을 열면 새 버전을 받아 두고, 다음에 열 때 새 버전이
나옵니다. 버전은 **About** 에 나옵니다.

### 삭제

홈 화면에서 아이콘을 길게 눌러 삭제합니다. 설정과 장기 기록도 함께 지워집니다.

---

## 컴퓨터: `.jar` 설치와 실행

`.jar` 는 Java 프로그램입니다. 컴퓨터에서 작은 서버를 실행하고, 웹 브라우저에서 사용합니다.

### 1. Java 설치 (한 번만)

**Java 26 이상** 이 필요합니다. 무료인 Temurin을 [adoptium.net](https://adoptium.net/temurin/releases/)에서 받을 수
있습니다 (설치 프로그램은 영어로 나옵니다). 처음에 보일 수 있는 25 LTS가 아니라 가장 새 버전(27 이상)을 고르세요:

- **Windows:** Windows, x64, **JDK**, **.msi** 파일을 골라 실행하고 안내대로 설치합니다 (**Add to PATH** 는 이미 켜져 있습니다).
- **Mac:** macOS, Apple 칩(M1 이후)이면 **aarch64**, Intel이면 **x64**, **JDK**, **.pkg** 파일을 골라 열고 안내대로
  설치합니다. (Homebrew가 있으면 `brew install --cask temurin`.)
- **Linux:** Temurin의 `.tar.gz`, 또는 배포판에 26 이상의 버전이 있으면 그 패키지.

그런 다음 **새** 터미널 창에서 확인합니다 - Windows: 시작 ▸ **PowerShell**; Mac: ⌘-스페이스, **터미널**
(Terminal) 입력, Return:

```
java -version
```

버전이 **26** 이상으로 나와야 합니다.

### 2. `.jar` 다운로드 (버전마다 한 번)

위 **다운로드** 표에서 **.jar 다운로드** 를 누릅니다. 바로 다운로드가 시작되어 **다운로드** (Downloads) 폴더에
저장됩니다. 브라우저가 파일을 유지할지 물으면 **유지** (Keep)를 고릅니다. (GitHub의 파일 페이지가 열렸다면 **Raw** 를
누릅니다.) 다운로드를 확인하려면 [다운로드 확인](#다운로드-확인-선택)을 참고하세요.

### 3. 실행 (사용할 때마다)

터미널 창에서 파일이 있는 폴더로 가서 **`web` 이라는 단어를 붙여** 실행합니다 (파일의 버전에 맞게):

| Mac (터미널) | Windows (PowerShell) |
|---|---|
| `cd ~/Downloads` | `cd $HOME\Downloads` |
| `java -jar reading-jokbo-1.1.0-desktop.jar web` | `java -jar reading-jokbo-1.1.0-desktop.jar web` |

도움말: `java -jar reading` 까지 입력하고 **Tab** 키를 누르면 파일 이름이 자동으로 완성됩니다. `.jar` 파일을
더블클릭하지 마세요: 눈에 보이는 일이 아무것도 일어나지 않습니다.

프로그램은 자신을 `GenealogyTool` 이라고 부릅니다. 다음과 같이 나오면 실행 중입니다:

```
GenealogyTool web app running (v<버전>). Open:
  on this Mac:  http://localhost:8080/
  ...
Press Ctrl+C to stop.
```

컴퓨터가 Java의 들어오는 연결을 허용할지 묻거나(Mac) Windows Defender 방화벽 창이 나오면 **거부** (Deny)를
골라도 됩니다: 같은 Wi-Fi의 휴대폰에서 쓸 때만 필요합니다. **허용** (Allow, Windows에서는 개인 네트워크만)은 믿을 수
있는 네트워크에서만 고르세요. 공용 Wi-Fi(도서관, 카페)에서는 `--host 127.0.0.1` 을 붙여 실행하세요 (5단계 참고).
Name-Search에서 FamilySearch에 로그인하기 전에는 특히 그렇습니다.

### 4. 열기

웹 브라우저에서 **http://localhost:8080/** 으로 갑니다. 아래쪽 메뉴에 **Hanja→Hangul**, **Hangul→Roman**,
**Name-Search**, **CJK-Year-Calculator**, **Korean-Chess** 와 화면 언어 (**EN ▾**)가 있습니다. 메뉴는 휴대폰과
같이 작동하며 ([사용](#사용) 참고), Name-Search는 컴퓨터에만 있습니다 ([Name-Search](#name-search-컴퓨터에서만) 참고).
버전은 페이지 맨 아래에 나옵니다.

같은 Wi-Fi에 있는 휴대폰이나 태블릿에서도 쓸 수 있습니다: 실행할 때 나온 다른 `http://…:8080/` 주소를 엽니다.

### 5. 끝내기

터미널 창에서 **Ctrl+C** 를 누릅니다 (창을 닫아도 끝납니다). 다음에는 3, 4단계를 다시 하면 됩니다.

옵션은 `web` 뒤에 붙입니다: `--port 8081` 은 다른 포트를 씁니다 (그때는 http://localhost:8081/ 을 엽니다);
`--host 127.0.0.1` 은 이 컴퓨터에서만 쓸 수 있게 합니다.

### Name-Search (컴퓨터에서만)

FamilySearch의 **Korea, Collection of Genealogies, 1200-2014** (한국 족보 컬렉션)에서 가족을 찾습니다. 휴대폰이
아니라 컴퓨터에서 하세요.

1. **FamilySearch 로그인 연결** (브라우저 탭마다 한 번): Name-Search 화면의 **족보 도우미 ⇠ FamilySearch** 단추를
   브라우저의 북마크 막대로 끌어다 놓고, familysearch.org에 로그인한 다음 그곳에서 그 북마크를 누릅니다. 앱이 다시
   열리며 **✓ Connected** 가 나옵니다. 또는 **Why a bookmark? / paste the session id instead** 를 열어
   `fssessionid` 를 붙여 넣습니다. FamilySearch가 세션을 받아들여 **✓ Connected** 가 나올 때까지
   **Search FamilySearch** 는 눌리지 않습니다. 세션은 그 브라우저 탭에만 남고 FamilySearch로만 보내집니다.
2. **이름 입력:** 본인의 이름, 성별, 언어(필수)와, 원하면 부모와 친조부모의 이름을 한글이나 한자로 입력합니다.
   언어 태그는 FamilySearch 사이트와 검색할 글자를 정합니다: `ko` 는 입력한 그대로, `ko-Hang` 은 한글, `ko-Latn` 은
   로마자.
3. **일치 방식:** 이름은 모두 정확히 일치해야 합니다. 이름 옆의 **Loose** 를 켜면 그 이름만 비슷한 표기도 찾습니다.
   **Jokbo only** (기본으로 켜짐)는 족보 컬렉션만 찾고, 끄면 FamilySearch의 모든 Genealogies 컬렉션을 찾습니다.
4. **Search FamilySearch** 는 보이는 그대로 검색하며, 옆에 검색어가 나옵니다. 결과에는 이름, 본관, 족보 스캔
   페이지 링크, 날짜와 가족이 나옵니다. 아무것도 찾지 못하면 검색을 넓히는 방법(이름 하나를 Loose로, 이름 하나를
   빼고, 모든 컬렉션)을 보여 주며, 누를 때만 실행합니다.

### 문제가 생기면

터미널의 메시지는 영어로 나옵니다.

| 보이는 내용 | 해결 방법 |
|---|---|
| `java` is not recognized / command not found | Java가 설치되지 않았거나, 설치 전에 연 터미널입니다: 새 터미널을 여세요. Windows: **Add to PATH** 를 켜고 `.msi` 를 다시 실행하세요. |
| `UnsupportedClassVersionError ... class file version 70.0` | Java가 26보다 오래되었습니다: 가장 새 Java를 설치하세요 (1단계). |
| `Unable to access jarfile` | 폴더나 파일 이름이 틀렸습니다: 먼저 `cd` 로 다운로드 폴더로 가고, Tab 키로 이름을 완성하세요. |
| `Address already in use` | 다른 창에서 이미 실행 중입니다 (그 창을 쓰거나 끝내세요). 또는 `--port 8081` 을 붙이세요. |
| 페이지가 열리지 않음 | 터미널에 아직 "running" 이 보이나요? 주소를 정확히 입력하세요: `http://localhost:8080/` (https가 아니라 http). |
| Name-Search에 **Not connected** 가 나옴 | FamilySearch 세션이 만료되었거나 로그인하지 않았습니다: familysearch.org에 다시 로그인한 다음 북마크를 누르거나 새 `fssessionid` 를 붙여 넣으세요. |

---

## 문제 신고

[이슈](https://github.com/chulkeesung/gentools-bin/issues)를 열고 앱 버전, 사용 기기와 그 시스템 버전,
입력한 내용과 기대한 결과, 실제 결과를 적어 주세요.

## 라이선스

[MIT](LICENSE) © Chulkee Sung
