# よくある質問

- [Unity の iOS アプリで、Xcode プロジェクトをビルドすると「'Lobi○○.h' file not found」エラーが発生する](#1)
- [Unity の iOS アプリのファイルサイズを減らしたい](#2)

<a name="1"></a>
#### Q. Unity の iOS アプリで、Xcode プロジェクトをビルドすると「'Lobi○○.h' file not found」エラーが発生する

#### A. Unity にインポートした Lobi SDK に対応する framework ファイルが Xcode プロジェクトに追加されていない可能性があります

Xcode プロジェクトに、各 SDK の動作に必要なファイルを追加してください。

| SDK | 必要なファイル |
|:-----------|:------------|
| 全て | LobiCore.framework、LobiCore.bundle |
| チャット | LobiChat.framework、LobiChat.bundle |
| REC | LobiRec.framework、LobiRec.bundle |
| ランキング | LobiRanking.framework、LobiRanking.bundle |

Xcode プロジェクトの自動設定を利用する場合は、 Unity プロジェクトの"Assets/Plugins/Lobi/iOS"へ必要な bundle ファイルと framework ファイルをインポートする必要があります。
もし使用しない SDK がある場合は、Unity プロジェクトから関連ファイルを削除してください。

| 使用しない SDK | 削除するファイル |
|:-----------|:------------|
| チャット | ファイル名に"LobiChat"が含まれるファイル |
| REC | ファイル名に"LobiRec"が含まれるファイル |
| ランキング | ファイル名に"LobiRanking"が含まれるファイル |

<a name="2"></a>
#### Q. Unity の iOS アプリのファイルサイズを減らしたい
#### A. bundle ファイルを Unity プロジェクトにインポートしないことで、ファイルサイズを削減することが可能です
 Lobi SDK 5.3.4以降、導入ページの [Xcodeプロジェクトの自動設定] では、Unity プロジェクトに bundle ファイルをインポートすることで Xcode のプロジェクト設定を自動的に行う手順をご案内しています。

しかし、Unity プロジェクトに bundle ファイルをインポートすると、bundle ファイル内の画像のテクスチャが生成され、その分アプリサイズが増加してしまいます（約0.1MB）。bundle ファイルは Unity プロジェクトにインポートせず Xcode プロジェクトに手動で追加することで、この増加を防ぐことが可能です。