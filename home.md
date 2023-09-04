# PhysxMC
Minecraftの裏側で[Nvidia PhysX](https://ja.wikipedia.org/wiki/PhysX)の物理次元を生成し、Minecraftのオブジェクトに豊かな物理演算を提供します。<br>

## 導入方法
[PaperMC](https://papermc.io/downloads/paper)で1.20.1のサーバーを立ち上げて、Pluginsに[これ](https://github.com/Kamesuta/PhysxMc/releases/download/v1.0.0/physxmc.jar)と[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)を入れて下さい。<br>

## コマンドリスト
/physxmc reset: 物理オブジェクトをリセットする<br>
/physxmc debugmode: 右クリックで持っているアイテムが投げられたり掴めたりするデバッグモード(機能お試しモード)を有効/無効にする<br>
/physxmc density {float型}: 召喚する物理オブジェクトの既定の密度を設定する<br>
/physxmc updatecurrentchunk: プレイヤーが今いるチャンクの地形をリロードする<br>
/physxmc summon {縦}　{高さ}　{横}: テストオブジェクトを1個召喚する<br>
/physxmc gravity {x}　{y}　{z}: 重力の大きさを設定する<br>

## 単体での操作方法
プラグインを起動したら、/physxmc debugmodeを実行してみましょう。<br>
すると色んなブロックを手に持って右クリックすることで投げられるようになります。<br>
・投げたブロックは地形や他のブロックに当たると跳ね返りますが、水は貫通します。<br>
・素手でブロックを左クリックすることでブロックを持つことができ、もう一度左クリックすることで手放すことができます。<br>
・棒を持ってブロックを左クリックすることで弾き飛ばすことができます。<br>
・火打石と打ち金を持って左クリックすることでブロックを消すことができます。<br>
・鯖が重くなったら/physxmc resetで全てのブロックを安全に消すことができます。<br>

## 開発者向け
jitpackと連携していないので、`implementation fileTree(dir: 'libs', include: '*.jar')`とかで読み込んでください<br>
apiの実装例：https://github.com/Quarri6343/DodgeTheBlocks<br>
