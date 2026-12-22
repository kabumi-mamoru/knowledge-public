# Python開発の必須ルール・ベストプラクティス集

最終確認: 2026-12

## 1. 仮想環境とパッケージ管理

- プロジェクトごとに `.venv` を作り、使うパッケージを `requirements.txt` に記録する
- 手順は [Python の仮想環境(venv)とパッケージ管理](venv.md) を見る

## 2. pyproject.toml

パッケージとして配布するときの設定ファイル。ruff や pytest などのツールの設定も書ける。以前使われていた `setup.py` は、新しいプロジェクトでは使わない。

## 3. コード品質

### PEP 8（コーディング規約）
```python
# 悪い例
def my_function(x,y):
    return x+y

# 良い例
def my_function(x, y):
    return x + y
```

### ruff(書式と静的解析)
PEP 8 に沿っているかを自動で確認し、整形する。
```powershell
python -m pip install ruff
ruff check .
ruff format .
```

### 型ヒント
```python
def calculate_total(prices: list[float]) -> float:
    return sum(prices)

def greet_user(name: str, age: int) -> str:
    return f"こんにちは、{name}さん（{age}歳）"
```

## 4. プロジェクト構造

### 推奨ディレクトリ構造
```
my_project/
├── src/
│   └── my_package/
│       ├── __init__.py
│       └── main.py
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── pyproject.toml
├── requirements.txt
├── README.md
└── .gitignore
```

### __init__.py
フォルダを通常のパッケージとして扱うためのファイル(中身は空でもよい)

## 5. バージョン管理

基本の操作は [Git と GitHub の使い方](../github/github-guide.md) を見る。

### .gitignore（Python用）
```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# 秘密情報
.env

# ツールのキャッシュ
.pytest_cache/
.ruff_cache/

# Virtual Environment
.venv/
venv/
env/
ENV/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

## 6. テスト

### 単体テスト（pytest）
```python
# test_calculator.py
def add(x, y):
    return x + y

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    assert add(0, 0) == 0
```

### テスト実行
```powershell
python -m pip install pytest
pytest
```

## 7. 環境管理

### 環境変数の使用
```python
import os

# 設定情報をコードに直書きしない
API_KEY = os.getenv('API_KEY')
DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///default.db')

if not API_KEY:
    raise ValueError("API_KEY environment variable is required")
```

### .env ファイル（python-dotenv使用）
`.env` には秘密情報が入るので、必ず `.gitignore` に入れる。`python -m pip install python-dotenv` で導入する。

```bash
# .env ファイル
API_KEY=your_api_key_here
DATABASE_URL=postgresql://user:pass@localhost/db
DEBUG=True
```

```python
# Python コード
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv('API_KEY')
```

## 8. ドキュメント

### README.md テンプレート
````markdown
# プロジェクト名

## 概要
プロジェクトの簡単な説明

## インストール
```powershell
git clone <repository-url>
cd project-name
python -m venv .venv
.venv\Scripts\Activate.ps1   # macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 使用方法
```python
from my_package import main
result = main.function()
```

## テスト
```powershell
pytest
```
````

### docstring
```python
def calculate_discount(price: float, discount_rate: float) -> float:
    """
    価格に割引率を適用して割引後の価格を計算する
    
    Args:
        price (float): 元の価格
        discount_rate (float): 割引率（0.0-1.0）
        
    Returns:
        float: 割引後の価格
        
    Raises:
        ValueError: 価格が負の値の場合
        ValueError: 割引率が0-1の範囲外の場合
        
    Examples:
        >>> calculate_discount(1000, 0.1)
        900.0
        >>> calculate_discount(500, 0.2)
        400.0
    """
    if price < 0:
        raise ValueError("価格は0以上である必要があります")
    if not 0 <= discount_rate <= 1:
        raise ValueError("割引率は0-1の範囲で指定してください")
    
    return price * (1 - discount_rate)
```

## 9. ログ出力

### logging モジュール
```python
import logging

# ログ設定
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

def main():
    logger.info("アプリケーションを開始します")
    try:
        # 処理
        result = some_function()
        logger.info(f"処理が完了しました: {result}")
    except Exception as e:
        logger.error(f"エラーが発生しました: {e}")
        raise
```

## 10. セキュリティ

### 機密情報の管理
コードに直書きせず、環境変数から読む(「7. 環境管理」を参照)。ログにも出力しない。

### SQLインジェクション対策
```python
# 悪い例
query = f"SELECT * FROM users WHERE name = '{user_input}'"

# 良い例（値を分けて渡す。%s は psycopg などの書き方で、sqlite3 では ?）
query = "SELECT * FROM users WHERE name = %s"
cursor.execute(query, (user_input,))
```

## まとめ

これらのルールは以下の重要度で分類されます：

### 必須レベル（チーム開発では絶対）
- venv（仮想環境）と requirements.txt
- Git + .gitignore
- 機密情報をコードに書かない
- PEP 8準拠

### 強く推奨（プロフェッショナル開発では必須）
- 型ヒント
- 単体テスト
- 適切なプロジェクト構造
- 環境変数の使用

### 推奨（品質向上のため）
- docstring
- ログ出力
- README.md

早い段階でこれらの習慣を身につけることで、保守性が高く、チーム開発に適したPythonコードを書けるようになります。