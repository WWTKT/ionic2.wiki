# Ionic 2

---
## 선행학습
* HTML
* CSS
* JavaScript
* NodeJS
* TypeScript

---
## Ionic의 기본 개념
* Angular를 기반
  * WebApp framework: HTML, CSS, JavaScript
* Cordova (optional, 앱 만들때 필수)
* Progressive Web App

---

## CLI `Command Line Interface`
* Ionic CLI
  * Ionic을 생성하고 실행, 테스트, 디버깅, 빌드 등 앱을 관리할 수 있도록 해주는 명령어
* Ionic CLI install

  * Ionic을 설치하는 것이 아니라 Ionic CLI를 설치하는 것
  * CLI를 통해서 Ionic을 설치

```
> npm install -g ionic // -g: global install
> ionic start appName blank
> cd appName
> ionic serve
```

---
## Ionic folder 구조
* src
  * 소스 개발용 폴더   
* www
  * `main.css`: src폴더 하위의 모든 scss파일이 변환되어 저장
  * `main.js`: src폴더 하위의 모든 ts파일이 javascript로 변환되어 저장
  * 내부적으로 `Rollup.js`를 이용하여 여러 파일을 하나로 저장

---

## Import, Export
* TypeScript 구분
* Import
  * Component, Service 등을 가져와서 사용할때 사용
  * `import { HomePage } from '../pages/home/home';`
* Export
  *  `export class MyApp { ... }`
  *  다른곳에서 MyApp을 `import`해서 사용할 수 있도록 표시

---

## @component Decorator

* component
  * 버튼, 아이콘, 메뉴 등 `구성요소`나 `로직`을 나타냄
  * 하나의 페이지로 표현 되기도 하며, 하나의 페이지에 여러개의 컴포넌트가 포함되기도 함
  * component: angular에서 도입
* Decorator 
  * decorator: typescript에서 도입
  * 실험적인 구문