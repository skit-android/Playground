# Android 번역 가이드

이 문서는 Playground 앱의 다국어(i18n) 지원을 위한 번역 가이드입니다.

## 목차

1. [개요](#개요)
2. [Android 리소스 시스템](#android-리소스-시스템)
3. [strings.xml 사용법](#stringsxml-사용법)
4. [언어별 리소스 폴더 구조](#언어별-리소스-폴더-구조)
5. [문자열 리소스 참조 방법](#문자열-리소스-참조-방법)
6. [동적 문자열 포맷팅](#동적-문자열-포맷팅)
7. [복수형 처리](#복수형-처리)
8. [번역 작업 가이드라인](#번역-작업-가이드라인)
9. [테스트 방법](#테스트-방법)

---

## 개요

Android는 리소스 시스템을 통해 다국어를 지원합니다. 앱의 모든 사용자 대면 문자열을 `strings.xml` 파일에 정의하고, 언어별로 별도의 리소스 폴더를 만들어 번역된 문자열을 제공합니다.

### 현재 프로젝트 상태

현재 프로젝트에는 다음과 같은 문자열들이 코드에 하드코딩되어 있습니다:

| 현재 위치 | 문자열 (한국어) | 권장 리소스 이름 |
|-----------|-----------------|------------------|
| MainActivity.kt | "선택" | `btn_select` |
| MainActivity.kt | "최대 20개까지 선택할 수 있습니다." | `msg_max_selection` |
| MainActivity.kt | "미디어 선택 (이미지 + 동영상)" | `title_select_media` |
| MainActivity.kt | "선택된 동영상" | `label_selected_video` |
| MainActivity.kt | "선택된 이미지" | `label_selected_image` |
| MainActivity.kt | "선택된 미디어가 없습니다." | `msg_no_selected_media` |
| MainActivity.kt | "동영상 재생" | `btn_play_video` |

---

## Android 리소스 시스템

Android는 디바이스 설정에 따라 자동으로 적절한 리소스를 선택합니다.

```
app/src/main/res/
├── values/                    # 기본 리소스 (폴백)
│   └── strings.xml
├── values-ko/                 # 한국어
│   └── strings.xml
├── values-en/                 # 영어
│   └── strings.xml
├── values-ja/                 # 일본어
│   └── strings.xml
├── values-zh/                 # 중국어 (간체)
│   └── strings.xml
├── values-zh-rTW/             # 중국어 (번체, 대만)
│   └── strings.xml
└── values-es/                 # 스페인어
    └── strings.xml
```

### 리소스 선택 우선순위

1. 디바이스 언어와 정확히 일치하는 리소스
2. 언어만 일치하는 리소스 (지역 무시)
3. 기본 `values/` 폴더의 리소스

---

## strings.xml 사용법

### 기본 문자열 정의

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- 앱 기본 정보 -->
    <string name="app_name">Playground</string>

    <!-- 버튼 텍스트 -->
    <string name="btn_select">선택</string>
    <string name="btn_play_video">동영상 재생</string>
    <string name="btn_cancel">취소</string>
    <string name="btn_confirm">확인</string>

    <!-- 메시지 -->
    <string name="msg_max_selection">최대 20개까지 선택할 수 있습니다.</string>
    <string name="msg_no_selected_media">선택된 미디어가 없습니다.</string>

    <!-- 라벨/제목 -->
    <string name="title_select_media">미디어 선택 (이미지 + 동영상)</string>
    <string name="label_selected_video">선택된 동영상</string>
    <string name="label_selected_image">선택된 이미지</string>
</resources>
```

### 문자열 이름 규칙

| 접두사 | 용도 | 예시 |
|--------|------|------|
| `app_` | 앱 관련 | `app_name`, `app_version` |
| `btn_` | 버튼 텍스트 | `btn_select`, `btn_cancel` |
| `msg_` | 메시지/알림 | `msg_error`, `msg_success` |
| `title_` | 화면/다이얼로그 제목 | `title_settings`, `title_select_media` |
| `label_` | 라벨/설명 | `label_email`, `label_password` |
| `hint_` | 입력 힌트 | `hint_search`, `hint_enter_name` |
| `error_` | 에러 메시지 | `error_network`, `error_invalid_input` |
| `action_` | 액션 메뉴 | `action_share`, `action_delete` |

---

## 언어별 리소스 폴더 구조

### 새 언어 추가 방법

1. `app/src/main/res/` 디렉토리에 새 폴더 생성
2. 폴더명: `values-{언어코드}` 또는 `values-{언어코드}-r{지역코드}`
3. 해당 폴더에 `strings.xml` 파일 생성

### 주요 언어 코드

| 언어 | 폴더명 | 언어 코드 |
|------|--------|-----------|
| 한국어 | `values-ko` | ko |
| 영어 | `values-en` | en |
| 영어 (미국) | `values-en-rUS` | en-US |
| 영어 (영국) | `values-en-rGB` | en-GB |
| 일본어 | `values-ja` | ja |
| 중국어 (간체) | `values-zh` | zh |
| 중국어 (번체) | `values-zh-rTW` | zh-TW |
| 스페인어 | `values-es` | es |
| 프랑스어 | `values-fr` | fr |
| 독일어 | `values-de` | de |
| 포르투갈어 (브라질) | `values-pt-rBR` | pt-BR |
| 베트남어 | `values-vi` | vi |
| 태국어 | `values-th` | th |
| 인도네시아어 | `values-in` | in |

### 예시: 영어 strings.xml

`app/src/main/res/values-en/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Playground</string>

    <string name="btn_select">Select</string>
    <string name="btn_play_video">Play Video</string>
    <string name="btn_cancel">Cancel</string>
    <string name="btn_confirm">Confirm</string>

    <string name="msg_max_selection">You can select up to 20 items.</string>
    <string name="msg_no_selected_media">No media selected.</string>

    <string name="title_select_media">Select Media (Images + Videos)</string>
    <string name="label_selected_video">Selected Video</string>
    <string name="label_selected_image">Selected Image</string>
</resources>
```

---

## 문자열 리소스 참조 방법

### XML에서 참조

```xml
<!-- 레이아웃 XML -->
<TextView
    android:text="@string/btn_select" />

<Button
    android:text="@string/btn_confirm"
    android:contentDescription="@string/btn_confirm" />
```

### Kotlin 코드에서 참조

```kotlin
// Activity/Fragment에서
val text = getString(R.string.btn_select)

// Context가 있는 곳에서
val text = context.getString(R.string.btn_select)

// Resources에서 직접
val text = resources.getString(R.string.btn_select)
```

### Jetpack Compose에서 참조

```kotlin
import androidx.compose.ui.res.stringResource

@Composable
fun MyScreen() {
    // 기본 사용법
    Text(text = stringResource(R.string.btn_select))

    // 포맷 인자와 함께
    Text(text = stringResource(R.string.msg_item_count, 5))

    // 버튼에서
    Button(onClick = { }) {
        Text(text = stringResource(R.string.btn_confirm))
    }
}
```

---

## 동적 문자열 포맷팅

### 위치 기반 인자

```xml
<!-- strings.xml -->
<string name="msg_welcome">안녕하세요, %1$s님!</string>
<string name="msg_item_count">%1$d개의 항목이 선택되었습니다.</string>
<string name="msg_file_info">파일명: %1$s, 크기: %2$d MB</string>
```

```kotlin
// Kotlin에서 사용
val welcome = getString(R.string.msg_welcome, userName)
val count = getString(R.string.msg_item_count, selectedCount)
val fileInfo = getString(R.string.msg_file_info, fileName, fileSize)

// Compose에서 사용
Text(text = stringResource(R.string.msg_welcome, userName))
Text(text = stringResource(R.string.msg_item_count, selectedCount))
```

### 포맷 지정자

| 지정자 | 타입 | 예시 |
|--------|------|------|
| `%s` | 문자열 | `"Hello, %s!"` |
| `%d` | 정수 | `"%d items"` |
| `%f` | 실수 | `"%.2f points"` |
| `%1$s` | 위치 지정 문자열 | `"%1$s and %2$s"` |
| `%1$d` | 위치 지정 정수 | `"%1$d of %2$d"` |

> **주의**: 번역 시 언어마다 어순이 다를 수 있으므로 항상 위치 기반 인자(`%1$s`, `%2$s`)를 사용하세요.

---

## 복수형 처리

Android는 `plurals` 리소스를 통해 숫자에 따른 문자열 변형을 지원합니다.

### 정의

```xml
<plurals name="items_selected">
    <item quantity="zero">선택된 항목 없음</item>
    <item quantity="one">%d개 항목 선택됨</item>
    <item quantity="other">%d개 항목 선택됨</item>
</plurals>
```

### 영어 버전

```xml
<plurals name="items_selected">
    <item quantity="zero">No items selected</item>
    <item quantity="one">%d item selected</item>
    <item quantity="other">%d items selected</item>
</plurals>
```

### 사용법

```kotlin
// Kotlin
val text = resources.getQuantityString(R.plurals.items_selected, count, count)

// Compose
val text = pluralStringResource(R.plurals.items_selected, count, count)
```

### quantity 값

| 값 | 설명 |
|----|------|
| `zero` | 0인 경우 |
| `one` | 1인 경우 (언어에 따라 다름) |
| `two` | 2인 경우 (아랍어 등) |
| `few` | 소수 (러시아어, 폴란드어 등) |
| `many` | 다수 (러시아어, 폴란드어 등) |
| `other` | 기본값 (필수) |

---

## 번역 작업 가이드라인

### Do's (권장사항)

1. **모든 문자열을 strings.xml에 정의**
   - 하드코딩된 문자열은 번역할 수 없습니다

2. **의미 있는 리소스 이름 사용**
   - `string1` ❌
   - `btn_submit` ✅

3. **문맥 정보 제공**
   ```xml
   <!-- 사진 앨범에서 미디어 선택 화면의 제목 -->
   <string name="title_select_media">미디어 선택</string>
   ```

4. **위치 기반 포맷 인자 사용**
   - `Hello, %s!` ❌
   - `Hello, %1$s!` ✅

5. **기본 언어 파일에 모든 문자열 유지**
   - 번역이 없는 경우 폴백으로 사용됩니다

### Don'ts (주의사항)

1. **문자열 연결 피하기**
   ```kotlin
   // ❌ 잘못된 방법
   val text = getString(R.string.hello) + " " + userName

   // ✅ 올바른 방법
   val text = getString(R.string.hello_user, userName)
   ```

2. **HTML 태그 남용 피하기**
   - 필요한 경우에만 제한적으로 사용

3. **번역 불필요한 문자열 분리**
   ```xml
   <!-- 번역이 필요 없는 문자열 -->
   <string name="url_privacy_policy" translatable="false">https://example.com/privacy</string>
   ```

4. **특수문자 이스케이프 주의**
   ```xml
   <!-- 아포스트로피 -->
   <string name="msg_dont">Don\'t forget!</string>

   <!-- 앰퍼샌드 -->
   <string name="label_terms">Terms &amp; Conditions</string>
   ```

---

## 테스트 방법

### 1. 에뮬레이터/디바이스 언어 변경

1. 설정(Settings) > 시스템(System) > 언어(Language) 이동
2. 테스트할 언어 추가 및 최상위로 이동
3. 앱 재시작

### 2. Android Studio에서 미리보기

```kotlin
@Preview(locale = "en")
@Preview(locale = "ko")
@Preview(locale = "ja")
@Composable
fun MyScreenPreview() {
    MyScreen()
}
```

### 3. ADB 명령어로 언어 변경

```bash
# 한국어로 변경
adb shell "setprop persist.sys.locale ko-KR; stop; start"

# 영어(미국)로 변경
adb shell "setprop persist.sys.locale en-US; stop; start"

# 일본어로 변경
adb shell "setprop persist.sys.locale ja-JP; stop; start"
```

### 4. 의사 로케일 (Pseudolocale) 테스트

`app/build.gradle.kts`에 추가:

```kotlin
android {
    buildTypes {
        debug {
            pseudoLocalesEnabled = true
        }
    }
}
```

의사 로케일 종류:
- **en-XA**: 악센트 추가 (텍스트 확장 테스트)
- **ar-XB**: RTL 레이아웃 테스트

### 5. 누락된 번역 확인

Android Studio의 **Translations Editor** 사용:
1. `strings.xml` 파일 열기
2. 우측 상단 **Open editor** 클릭
3. 빨간색으로 표시된 누락 항목 확인

또는 Lint 검사 실행:
```bash
./gradlew lint
```

---

## 다음 단계

1. [ ] `MainActivity.kt`의 하드코딩된 문자열을 `strings.xml`로 이동
2. [ ] 기본 언어(한국어) `values/strings.xml` 완성
3. [ ] 영어 번역 `values-en/strings.xml` 생성
4. [ ] 필요한 추가 언어 리소스 생성
5. [ ] 앱에서 언어 전환 기능 구현 (선택사항)

---

## 참고 자료

- [Android 개발자 문서 - 앱 리소스 현지화](https://developer.android.com/guide/topics/resources/localization)
- [Android 개발자 문서 - 문자열 리소스](https://developer.android.com/guide/topics/resources/string-resource)
- [Material Design - 국제화](https://material.io/design/communication/writing.html)
