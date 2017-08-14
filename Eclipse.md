Eclipse를 설치한 뒤, 프로젝트를 import 및 build하기 위해선 몇 가지 사전 작업이 필요하다. <br>
이 문서는 이를 기술한다.
1. [sts 설치](#sts-설치)
2. [gradle support 설치](#gradle-support-설치)
3. [gradle editor 설치](#gradle-editor-설치)
4. [build시 알아야 할 것](#build시-알아야-할-것)
5. [그 외 tip들](#그-외-tip들)

## sts 설치
우리 프로젝트는 Spring Boot 프레임워크 기반이기에 설치해야한다.
* eclipse 상단에 `Help`> `Eclipse Marketplaces...` > "STS" 검색 > Install

## gradle support 설치
우리 프로젝트는 gradle 빌드 툴을 사용하기에 설치해야한다.
* eclipse 상단에 `Help` > `Dashboard` > `IDE EXTENSIONS` 클릭 > "Gradle" 검색 > Install

## gradle editor 설치
Eclipse는 기본적으로 gradle파일에 대한 편집기 제공을 하지 않는다.
* eclipse 상단에 `Help` > `Eclipse Marketplaces...` > "Gradle editor" 검색 > "Minimalist Gradle Editor" Install
* 기본 테마에 맞춰진 text color를 사용하고 있으므로, Dark Theme을 사용한다면 `환경 설정` > `Gradle Editor` 항목에서 수정하도록 하자.

## build시 알아야 할 것
* `application-local.properties`의 설정대로 mysql의 user와 database를 생성하자.
* 개인 database를 쓴다면 수정하고 [Stashing](https://git-scm.com/book/ko/v1/Git-%EB%8F%84%EA%B5%AC-Stashing)을 하면된다.
* 우측 상단 아이콘 중에 `Open Perspective`가 있는데, 이 중 `Spring`을 선택하면 알맞는 화면구성으로 전환된다.
* 전환된 구성에서 좌측 하단의 `Boot Dashboard`에서 프로세스를 Run하거나 Debug할 수 있다.

## 그 외 tip들
### 단축키
> `환경 설정` > `General` > `keys` 에서 검색
* **Format**: 들여쓰기 등의 형식 맞춰줌 (mac은 `⇧⌘F`)
* **Content Assist**: 자동 완성 기능 (mac은 `⌥Space` 또는 `⌃Space`)
* **Quick Fix**: 에러 수정하는 데 도와줌 (mac은 `⌘1`)
* **Open Declaration**: 정의된 부분 찾아가기 (mac은 `F3`)
* **Rename - Refactoring**: 문서 내 해당 문자열 일괄 이름 수정 (mac은 `⌥⌘R`)
* **Debug**: 디버그 실행 (mac은 `⌘F11`)