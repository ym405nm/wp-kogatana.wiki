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
* `created` datetime NOT_NULL DEFAULT=CURRENT_TIMESTAMP

# 機能

## インストール

![install](http://kogatana.ym405nm.info/install_02.png)

## フック（ログイン）

![login](http://kogatana.ym405nm.info/login.png)

## フック（テーマ/プラグイン）

![plugin](http://kogatana.ym405nm.info/plugin.png)

## フック（スケジュール）

![cron](http://kogatana.ym405nm.info/cron.png)

# 参考文献

wp_authenticate
https://codex.wordpress.org/Function_Reference/wp_authenticate

WordPressでオリジナルのデータベース（テーブル）を作成する [プラグイン開発中級編]
https://codex.wordpress.org/Function_Reference/wp_authenticate)

定期的（１日おきに）に、自動で新しい記事を投稿する(wp_cron)
http://www.paka3.net/wpplugin84/

関数リファレンス/wp schedule event
https://wpdocs.osdn.jp/%E9%96%A2%E6%95%B0%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9/wp_schedule_event