1. VSCodeに [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) 拡張をインストールしておく  
docker-compose.ymlの修正
デバッグしたいRailsコンテナの環境変数に `RUBY_DEBUG_OPEN: true` を設定する。
1. コンソールから `docker compose up` を実行する。  
   デバッグが有効になっていると、起動時に
   ```
   DEBUGGER: Debugger can attach via UNIX domain socket (/tmp/ruby-debug-sock-0/ruby-debug-UnknownUser-13)
   ```
   というようなログが流れる。
1. Railsプロジェクトの直下に、以下の内容で `.devcontainer.json` というファイルを作成する
   ```json
   {
      "name": "container app",
      "dockerComposeFile": ["../docker-compose.yml"],
      "service": "app", // docker-compse.ymlで記載されている起動対象のサービス名
      "workspaceFolder": "/app", // 起動時に接続するディレクトリ
      "shutdownAction": "none", // 終了時にコンテナを削除しない
      "customizations": {
        "vscode": {
          "extensions": [
            "KoichiSasada.vscode-rdbg"
          ]
        }
      }
   }
   ```
1. Railsプロジェクト内に、以下の内容で .vscode/launch.json というファイルを作成する
   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "type": "rdbg",
               "name": "Debug Rails (Attach)",
               "request": "attach"
           }
       ]
   }
   ```