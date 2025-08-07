# Django + Tailwind CSS Project

モダンなWebアプリケーションを構築するためのDjango + Tailwind CSSプロジェクトです。

## 技術スタック

- **Backend**: Django 4.2+
- **Frontend**: Tailwind CSS
- **Database**: SQLite (開発環境)
- **Python**: 3.8+

## セットアップ

### 1. 仮想環境の作成
```bash
python -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate  # Windows
```

### 2. 依存関係のインストール
```bash
pip install -r requirements.txt
```

### 3. データベースのマイグレーション
```bash
python manage.py migrate
```

### 4. 開発サーバーの起動
```bash
python manage.py runserver
```

### 5. Tailwind CSSのビルド
```bash
npm install
npm run build:css
```

## プロジェクト構造

```
├── manage.py
├── requirements.txt
├── package.json
├── tailwind.config.js
├── static/
│   ├── css/
│   └── js/
├── templates/
└── core/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

## 開発

- Django開発サーバー: http://localhost:8000
- Tailwind CSSビルド: `npm run build:css`
- Tailwind CSS監視: `npm run watch:css` 