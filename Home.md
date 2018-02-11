# ハンズオンを始める前に

このハンズオンは、VirtualBox でハンズオン用仮想マシン(VM) を起動し、VM 上でおこなう前提で用意されています。
VirtualBox をインストールしていない場合は、ダウンロード・インストールを行ってください。

[VirtualBox ダウンロード](http://www.oracle.com/technetwork/jp/server-storage/virtualbox/downloads/index.html)

ハンズオン用の環境を自分で構築したい、ハンズオン用 VM の内部構成を確認したい場合は、[環境準備](https://github.com/net-tester/hands-on/wiki/%E7%92%B0%E5%A2%83%E6%BA%96%E5%82%99) に VM の構築手順があります。

# ハンズオンを始める

こちらから開始してください。

* [ハンズオンの流れ](https://github.com/net-tester/hands-on/wiki/%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C)

# 参考資料

このハンズオンは NetTester をつかった企業ネットワークのテストシナリオの実証実験をもとに、一部、構成や機能を簡略化したものとなっています。PoC では、架空の企業ネットワークを題材に、多数の要件のテストや、ハンズオンでは含められていない物理ネットワークの構成操作(リンクダウン試験)なども試しています。興味のある方は下記のリンクを参照してください。

* [NetTester用のサンプルテストコード](https://github.com/net-tester/examples)
* [2016年度 ネットワークテストシステムプロジェクト 報告書](https://github.com/net-tester/2016-nwtestsyspj-report)

ハンズオンおよび上記の PoC では、単体の NetTester を使ったネットワークのテストを行っていました。実際には NetTester に REST API を実装し、複数の NetTester を操作することも可能です。NetTester を複数の拠点に配置して、拠点間の通信試験をおこなう実証実験については、下記リンクを参照してください。

* [net\-tester/multisite\-examples](https://github.com/net-tester/multisite-examples)
* [NetTester API](https://github.com/net-tester/hands-on/wiki/NetTester-API)