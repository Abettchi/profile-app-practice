# profile-app-practice

## 概要
COACHTECH 教材 Tutorial 9-1「Laravel基礎ハンズオン」で作成した成果物です。
Laravel Sail（Docker）環境でコントローラー作成・ルーティング定義・ビューへのデータ渡し・Bladeでの表示までの一連のMVCフローを実装した練習記録。

## 使用技術
- **OS:** WSL (Ubuntu)
- **プロジェクトパス:** `~/laravel-practice/laravel-project`
- **実行環境:** Docker / Laravel Sail (`compose.yaml`)
- **PHP:** 8.5.13
- **Laravel:** 10.50.5

## 学んだこと
- Laravel Sailの起動** | `sail up -d` でDockerコンテナを起動（フルパスは `./vendor/bin/sail up -d`）
- コントローラーの作成** | `sail artisan make:controller` でコントローラーを生成 |
- ルーティングの定義** | `Route::get()` でURLとコントローラーを結びつける |
- ビューへのデータ渡し** | `view('profile', $data)` でデータを渡す |
- Bladeでのデータ表示** | `{{ $変数 }}` や `@foreach` でデータを表示 |
- ① 環境構築・コマンド実行まわり
コマンドのコピペ時にプロンプトごと貼り付けた

現象：-bash: pc_user@DESKTOP-...$: そのようなファイルやディレクトリはありません

対策：$ より後ろのコマンド本体だけ（例：./vendor/bin/sail up -d）をコピーして実行する。

WSLホスト側で php や composer を直接実行した

現象：コマンド 'composer' / 'php' が見つかりません

対策：Dockerコンテナ経由で動かすため、先頭に必ず ./vendor/bin/sail をつける（例：./vendor/bin/sail artisan ...）。

docker-compose.yml が見当たらなかった

原因：現在のLaravel Sailではデフォルト名が compose.yaml に変更されている。

対策：「docker-compose.yml があるディレクトリ」＝「compose.yaml がある laravel-project 直下」と読み替える。

compose.yaml のインデントずれ

現象：volumes.phpmyadmin additional properties ... not allowed

対策：phpmyadmin: を volumes: の下ではなく、services: の下（mysql: と同じインデント位置）に配置する。

② フォルダ構造・ファイル探し
生成したコントローラーをプロジェクト直下で探していた

原因：スラッシュ区切り（app/Http/Controllers/SampleController.php）はフォルダの階層を表している。

対策：app ＞ Http ＞ Controllers を順に展開して探す。VS Codeで見当たらないときは code . でプロジェクト直下を開き直すか、エクスプローラーの更新ボタンを押す。

③ PHP・Laravelの記述ミス
Target class [ProfileController] does not exist.

原因：routes/web.php でコントローラーを読み込み忘れていた。

対策：routes/web.php の先頭に use App\Http\Controllers\ProfileController; を追加する。

syntax error, unexpected single-quoted string "age", expecting "]"

原因：配列 [ ... ] の1つ前の行の末尾にカンマ , が抜けていた。

対策：エラー行の1つ上の行末に半角の , を入れる。

Class "Controller" not found

原因：コントローラー先頭の namespace が抜けている（または綴りミス）。

対策：ファイル上部に namespace App\Http\Controllers; があるか確認する。

## 動作確認
### 1. Dockerコンテナ（Laravel Sail）の起動確認
プロジェクト直下（`~/laravel-practice/laravel-project`）で以下を実行する。

```bash
./vendor/bin/sail up -d
./vendor/bin/sail ps
2. 作成したコントローラーファイルの存在確認
ls -la app/Http/Controllers/
3. ブラウザでの表示確認
ブラウザで http://localhost にアクセスし、Laravelのトップ画面が表示されることを確認する。

作成したルート（例：http://localhost/profile）にアクセスし、コントローラーから渡したデータ（名前・年齢など）がBlade経由で正しく表示されることを確認する。

(phpMyAdminを設定している場合) http://localhost:8080 にアクセスし、ログイン画面が表示されることを確認する。