# Frontend Code Convention

## 목차
- [1. JavaScript/JSX 스타일 가이드](#1-javascriptjsx-스타일-가이드)
- [2. 개발 환경 설정](#2-개발-환경-설정)
- [3. Git 작업 가이드](#3-git-작업-가이드)

## 1. JavaScript/JSX 스타일 가이드

### 1.1 명명 규칙

#### 변수/함수
- 변수와 함수는 camelCase를 사용합니다.
```javascript
// Good
const userData = {};
function getUserData() {}

// Bad
const user_data = {};
function get_user_data() {}
```

#### 컴포넌트
- 컴포넌트는 PascalCase를 사용합니다.
```javascript
// Good
function UserProfile() {}
const PostCard = () => {}

// Bad
function userProfile() {}
const postCard = () => {}
```

#### 상수
- 상수는 UPPER_SNAKE_CASE를 사용합니다.
```javascript
const API_BASE_URL = 'https://api.example.com';
const MAX_ITEMS_PER_PAGE = 10;
```

### 1.2 컴포넌트 구조
```javascript
// imports
import React from 'react';
import PropTypes from 'prop-types';

// styles, constants, utils
import styles from './Component.module.css';
import { CONSTANTS } from '@/constants';
import { utilities } from '@/utils';

// component
function Component({ prop1, prop2 }) {
  // hooks
  const [state, setState] = useState();
  
  // handlers
  const handleClick = () => {};
  
  // render helpers
  const renderItem = () => {};
  
  return (
    <div>
      {/* JSX */}
    </div>
  );
}

// prop-types
Component.propTypes = {
  prop1: PropTypes.string.isRequired,
  prop2: PropTypes.number,
};

export default Component;
```

### 1.3 CSS-in-JS 규칙
- CSS Module을 사용하며, 파일명은 `[ComponentName].module.css` 형식을 따릅니다.
- class명은 camelCase를 사용합니다.
```css
.container {
  display: flex;
}

.headerTitle {
  font-size: 24px;
}
```

## 2. 개발 환경 설정

### 2.1 필수 VSCode 익스텐션
- ESLint (`dbaeumer.vscode-eslint`)
- Prettier (`esbenp.prettier-vscode`)
- GitLens (`eamodio.gitlens`)

### 2.2 Prettier 설정
`.prettierrc` 파일:
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "endOfLine": "auto"
}
```

### 2.3 VSCode 설정
`settings.json`에 추가할 설정:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## 3. Git 작업 가이드

### 3.1 브랜치 전략
- `main`: 프로덕션 브랜치
- `develop`: 개발 브랜치
- `feature/*`: 기능 개발 브랜치
- `hotfix/*`: 긴급 수정 브랜치

### 3.2 커밋 메시지 규칙
```
[gitmoji] [타입]: 제목

본문 (선택사항)

Footer (선택사항)
```

#### 커밋 타입
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 스타일 수정
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드
- `chore`: 빌드 업무 수정, 패키지 매니저 수정

### 3.3 자주 사용하는 깃모지
- ✨ (`:sparkles:`): 새 기능
- 🐛 (`:bug:`): 버그 수정
- 📝 (`:memo:`): 문서 수정
- 💄 (`:lipstick:`): UI/스타일 파일 추가/수정
- ♻️ (`:recycle:`): 코드 리팩토링
- 🔧 (`:wrench:`): 설정 파일 수정
- ✅ (`:white_check_mark:`): 테스트 추가/수정

### 3.4 커밋 메시지 예시
```
✨ feat: 게시글 작성 기능 구현

- 게시글 작성 폼 컴포넌트 추가
- 이미지 업로드 기능 구현
- API 연동

Resolves: #123
```

## 코드 리뷰
- PR은 최소 1명 이상의 승인이 필요합니다.
- 코드 리뷰 시 다음 사항을 중점적으로 확인합니다:
  - 코드 컨벤션 준수 여부
  - 성능 이슈
  - 재사용성과 유지보수성
  - 테스트 코드 작성 여부