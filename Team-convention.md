## commit convention
> `[#이슈 번호] Type: 커밋 내용` 형식으로 작성.

1. 50자 이내
2. 시작할 때는 대문자로 시작 (보통 Fix, Add, Change 등의 명령어로 시작)
3. 마칠 때 마침표 등의 특수문자 없이 작성
4. 개조식으로 작성

**타입 종류**
| type | 설명 |
| -- | -- |
| Feat | 새로운 기능 추가 |
| Fix | 버그 수정 |
| Env | 개발 환경 관련 설정 |
| Style | 코드 스타일 수정 (세미 콜론, 인텐트 등 스타일적인 부분) |
| Refactor | 코드 리팩토링 |
| Design | CSS 등 스타일 추가, 수정 |
| Comment | 주석 추가, 수정 |
| Docs | 내부 문서 추가, 수정 |
| Test | 테스트 코드 추가, 수정 |
| Chore | 빌드 관련 코드 추가, 수정 |
| Rename | 파일 및 폴더명 수정 |
| Remove | 파일 삭제 |

[참고 자료](https://mango-tower-9f1.notion.site/a2794e331f1a4db2a3f51c89fb094edd)

## issue template
```
## ✔️ 체크사항
- [ ] 제목은 `개발 페이지 - 개발 목적` 으로 작성해 주세요.

## 💡 개발 목적

- 개발 목적을 작성해 주세요.

## 🌐 세부 내용

- [ ] 세부 내용을 작성해 주세요.

## ⚙️ 참조

<!-- 내용이 없다면 삭제해 주세요 -->
```

## pull request template
```
## ✔️ 체크사항

- [ ] 가장 최근 merge를 pull 받고 진행하는 것이 맞나요? 👉[최근 pr 확인 링크](링크 추가)👈
- [ ] merge 하는 곳이 develop 브랜치가 맞나요?
- [ ] WBS 진행상황 및 라이브러리 업데이트를 진행했나요? 👉[FE WBS](https://docs.google.com/spreadsheets/d/1AQzrYa1IMbL9mLtnan5W2zdAc6FLdRXUBUAwxUElsLE/edit#gid=445575378)👈

## 💡 이슈 넘버

<!-- 해결한 이슈의 카데고리와 해당 이슈넘버를 나열하세요 -->
<!-- fix #{issueNumber} (~ed, ~es) -->


<!-- 간단한 설명도 추가해주세요 -->

## 🌐 변경 사항

<!-- 어떻게 해결했는지 과정을 나열하세요 -->
- 
- 
- 

## 🌐 공지 사항

<!-- Review 시 알아야 할 사항을 말씀하세요 -->
```

### issue 번호 활용법
```
- Issue #13    # 평소 커밋시 사용 - 기능에 해당하는 이슈에 연결 
- Close #14    # 이슈를 닫을 때 (일반 개발 이슈)
- Fix #15    # 이슈를 닫을 때 (버그 픽스 이슈)
- Resolve #16    # 문의나 요청 사항 대응

<!-- 해당 구문에 commit이 들어가면 자동으로 인식해 이슈를 종료합니다 -->
```

[참고 자료](https://github.com/TeamCooks/TwoSpoon/wiki/%ED%8C%80-%EC%BB%A8%EB%B2%A4%EC%85%98)

## file-tree
```
├─ public
│  └─ images (이미지)
├─ src
│  ├─ api (api 폴더)
│  ├─ assets
│  ├─ components (컴포넌트 폴더)
│  │  ├─ common (공통으로 사용 컴포넌트 폴더)
│  │  │  ├─ Button.tsx
│  │  │  └─ Input.tsx  
│  │  │ 
│  │  ├─ Footer.tsx
│  │  └─ Header.tsx 
│  │  
│  ├─ constants (공통으로 사용할 상수 폴더)
│  │  ├─ messages.ts (에러나 경고창에 띄울 메시지를 모아둔 파일)
│  │  └─ pathConst.ts (경로를 객체로 저장한 파일)
│  │
│  ├─ interfaces (인터페이스(타입스크립트) 정의 폴더)
│  │  ├─ login.ts (로그인 폼에 사용할 타입 정의)
│  │  └─ signup.ts (회원가입 폼에 사용할 타입 정의) 
│  │
│  ├─ pages (페이지들을 모아둔 폴더)
│  ├─ styles (글로벌 스타일 정의)
│  └─ utils (공통으로 사용할 함수를 모아둔 폴더)
│ 
├─ App.tsx
├─ main.tsx
└─ router.tsx
```

## code convention
### .eslintrc.js
```javascript
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 13,
    sourceType: 'module',
  },
  plugins: ['react', '@typescript-eslint'],
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'airbnb',
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  env: {
    browser: true,
    es2021: true,
  },
  rules: {
    '@typescript-eslint/interface-name-prefix': 'on',
    '@typescript-eslint/explicit-function-return-type': 'on',
    '@typescript-eslint/explicit-module-boundary-types': 'on',
    '@typescript-eslint/no-explicit-any': 'on',
  },
}
```

### .prettierrc
```
{
  "printWidth": 100,
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "typeRoots": ["./@types", "./node_modules/@types"],
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### tsconfig.node.json
```json
{
  "compilerOptions": {
    "composite": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```