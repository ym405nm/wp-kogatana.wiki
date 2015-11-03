# このプラグインについて

このプラグインはWordPressプラグインとして動作し、各サイトに入れると、攻撃情報を収集しサーバに送信するツールです。

# 機能概要

![ovewview](http://kogatana.ym405nm.info/overview.png)

# DB設計

## kogatana テーブル

* `id` bigint auto_increment primary
* `src_ip` varchar(64) NOT_NULL
* `url` varchar(1024) NOT_NULL
* `postdata` longtext NULL
* `status` int default=0,送信済み=1

# 機能

## インストール

![install](http://kogatana.ym405nm.info/install_02.png)

## フック（ログイン）

![login](http://kogatana.ym405nm.info/login.png)

## フック（テーマ/プラグイン）

![plugin](http://kogatana.ym405nm.info/plugin.png)

## フック（スケジュール）

![cron](http://kogatana.ym405nm.info/cron.png)
