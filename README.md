# Tennis Match Miyazaki（複数スポーツ対応版）

## ファイル
- index.html … アプリ本体（Supabase接続済み）。先頭の「サイト設定」ブロックでスポーツ・コート・レベルなどを定義
- schema.sql … データベース定義 v2（sports / sport_profiles を追加）。前回のテーブルは削除して作り直します

## 構成の考え方
- 1つのSupabaseプロジェクトを全スポーツサイトで共有（アカウントは共通）
- スポーツごとの情報は sport_id で分離（events.sport_id / sport_profiles.sport_id）
- サイトごとにフロントエンド（index.html）を1つずつ用意し、独自ドメインで公開

## 新しいスポーツサイトの追加手順（例：バドミントン）
1. Supabase の SQL Editor で実行:
   insert into public.sports (id, name) values ('badminton', 'バドミントン');
2. GitHub で新しいリポジトリを作り、index.html をコピー
3. 先頭の SITE（sportId / sportName / name）、COURTS、AREAS、LEVELS、色(CSSの --green/--blue)、利用規約の文言を書き換える
4. Cloudflare Pages に新しいプロジェクトを作成し、独自ドメインを接続
5. Supabase の Authentication > URL Configuration の Redirect URLs に新サイトのURLを追加
