# FastAPI Mini Project Convention Guide

## 1. VSCode Extensions Guide

### 필수 익스텐션
- **Python** - Python 언어 지원
- **Pylint** - Python 코드 분석
- **Black Formatter** - 코드 포매팅 (주 사용 포매터)
- **Python Docstring Generator** - 독스트링 자동 생성
- **Thunder Client** - API 테스트 (Postman 대신)

### 추천 익스텐션
- **GitLens** - Git 히스토리 및 정보 표시
- **Material Icon Theme** - 파일 아이콘 테마
- **Bracket Pair Colorizer** - 괄호 색상 구분
- **Auto Rename Tag** - HTML 태그 자동 리네이밍

### VSCode 설정 (settings.json)
```json
{
    "python.defaultInterpreterPath": "./venv/bin/python",
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": ["--line-length=88"],
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    },
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true
}
```

## 2. Python Coding Style Guide

### 기본 규칙
- **PEP 8** 스타일 가이드 준수
- **Black Formatter** 사용으로 자동 포매팅
- 라인 길이: **88자** (Black 기본값)
- 들여쓰기: **4개 공백**

### 네이밍 컨벤션
```python
# 변수, 함수: snake_case
user_name = "john"
def get_user_data():
    pass

# 클래스: PascalCase
class UserService:
    pass

# 상수: UPPER_SNAKE_CASE
MAX_RETRY_COUNT = 3

# Private 변수/함수: 앞에 underscore
_private_var = "secret"
def _private_function():
    pass
```

### FastAPI 특화 스타일
```python
# Router 파일 구조
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel

router = APIRouter(prefix="/users", tags=["users"])

# Pydantic 모델: PascalCase
class UserCreate(BaseModel):
    username: str
    email: str

class UserResponse(BaseModel):
    id: int
    username: str
    email: str

# API 엔드포인트: RESTful 패턴
@router.post("/", response_model=UserResponse)
async def create_user(user: UserCreate):
    """사용자 생성 API"""
    pass

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    """사용자 조회 API"""
    pass
```

### 독스트링 규칙
```python
def calculate_total_price(price: float, tax_rate: float) -> float:
    """
    총 가격을 계산합니다.
    
    Args:
        price (float): 상품 가격
        tax_rate (float): 세율 (0.0 ~ 1.0)
    
    Returns:
        float: 세금 포함 총 가격
    
    Raises:
        ValueError: 가격이나 세율이 음수인 경우
    """
    if price < 0 or tax_rate < 0:
        raise ValueError("가격과 세율은 음수가 될 수 없습니다")
    
    return price * (1 + tax_rate)
```

## 3. Git 관리 & 커밋 가이드

### 브랜치 전략
```
main (배포용)
├── develop (개발용)
    ├── feature/user-auth (기능 개발)
    ├── feature/api-docs (기능 개발)
    └── hotfix/critical-bug (긴급 수정)
```

### Gitmoji 커밋 컨벤션

#### 주요 Gitmoji
| 이모지 | 코드 | 설명 |
|-------|------|------|
| ✨ | `:sparkles:` | 새로운 기능 추가 |
| 🐛 | `:bug:` | 버그 수정 |
| 📝 | `:memo:` | 문서 추가/수정 |
| 💄 | `:lipstick:` | UI/스타일 수정 |
| ♻️ | `:recycle:` | 코드 리팩토링 |
| ⚡️ | `:zap:` | 성능 개선 |
| 🔥 | `:fire:` | 코드/파일 삭제 |
| 🚀 | `:rocket:` | 배포 |
| 🔧 | `:wrench:` | 설정 파일 수정 |
| 📦 | `:package:` | 패키지/의존성 추가 |

#### 커밋 메시지 형식
```
<gitmoji> <type>: <subject>

<body>

<footer>
```

#### 예시
```bash
git commit -m "✨ feat: 사용자 회원가입 API 구현

- 이메일 중복 체크 기능 추가
- 비밀번호 암호화 처리
- JWT 토큰 발급 기능

Closes #12"

git commit -m "🐛 fix: 로그인 시 토큰 만료 에러 수정"

git commit -m "📝 docs: API 문서 Swagger 주석 추가"

git commit -m "♻️ refactor: 데이터베이스 연결 로직 분리"
```

### Git 워크플로우
```bash
# 1. 새로운 기능 브랜치 생성
git checkout -b feature/user-profile

# 2. 작업 후 커밋
git add .
git commit -m "✨ feat: 사용자 프로필 조회 API 구현"

# 3. 원격 저장소에 푸시
git push origin feature/user-profile

# 4. Pull Request 생성 후 코드 리뷰

# 5. develop 브랜치로 머지
git checkout develop
git merge feature/user-profile
git branch -d feature/user-profile
```

### .gitignore 예시
```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/

# FastAPI
.env
.env.local
.env.production

# Database
*.db
*.sqlite3

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Testing
.pytest_cache/
.coverage
htmlcov/
```

### Pre-commit Hook 설정
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/psf/black
    rev: 22.3.0
    hooks:
      - id: black
        language_version: python3.9

  - repo: https://github.com/pycqa/isort
    rev: 5.10.1
    hooks:
      - id: isort
        args: ["--profile", "black"]

  - repo: https://github.com/pycqa/flake8
    rev: 4.0.1
    hooks:
      - id: flake8
```

---

## 추가 팁

### 개발 환경 설정
```bash
# 가상환경 생성 및 활성화
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 의존성 설치
pip install fastapi uvicorn python-multipart
pip install black pylint pre-commit

# 개발 서버 실행
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 프로젝트 구조 예시
```
fastapi-project/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── routers/
│   ├── models/
│   ├── schemas/
│   └── utils/
├── tests/
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```