使用例
=====

ユーザ認証
-------------
```kotlin
val client = PenicillinClient.build {
    // ConsumerKey = XXXXX, ConsumerSecret = YYYYY
    application("XXXXX", "YYYYY")
    // 公式クライアントのConsumerKey, ConsumerSecretは定義済みです
    // application(OfficialClient.TwitterForiPhone)
    
    // AccessToken = xxxxx-xxxxx, AccessTokenSecret = yyyyy
    token("xxxxx-xxxxx", "yyyyy")
    // BearerToken = ZZZZZ
    token("ZZZZZ")
    
    option {
        maxRetries(5)  // APIエラー発生時のリトライを最大で5回まで行う
        retryInterval(1, TimeUnit.SECONDS)  // APIエラー発生時のリトライに1秒間隔をあける
        emulate(EmulationMode.TwitterForiPhone)  // Twitter for iPhone準拠のリクエストを送る
    }
}
```

API実行
-------------
@Twitterのお気に入りを表示する. (現在のスレッドで実行; ブロッキング)
```kotlin
try {
    client.favorite.list(screenName = "Twitter").complete()
} catch (e: PenicillinException) {
    logger.error(e) { "APIリクエスト中にエラーが発生しました." }
    return
}.result.forEach {
    println("${it.user.name} @${it.user.screenName}\n${it.fullText}")
    // XXX @YYY
    // TWEET TEXT
}
```


ホームタイムラインを表示する. (非同期で実行)
```kotlin
client.timeline.home().queue {
    it.result.forEach {
        println("${it.user.name} @${it.user.screenName}\n${it.fullText}")
        // XXX @YYY
        // TWEET TEXT
    }
}
```


フォロワー一覧を全件取得する. (カーソル操作)
```kotlin
val firstResponse = client.follower.list().complete()
val secondResponse = firstResponse.next()  // 次のカーソルオブジェクト
secondResponse.previous()  // 最初のレスポンスと同様

firstResponse.untilLast().allUsers.forEach {
    println(it.name)
}
```


画像付きツイートを投稿する.
```kotlin
client.status.updateWithMediaFile(
    status = "this is a media tweet.",
    media = listOf(
        MediaFileComponent(
            file = Paths.get("/path/to/file.png").toFile(),
            type = MediaType.PNG
        )
    )
).complete()
```


動画ツイートを投稿する.
```kotlin
client.status.updateWithMediaFile(
    status = "this is a video tweet.",
    media = listOf(
        MediaFileComponent(
            file = Paths.get("/path/to/file.mp4").toFile(),
            type = MediaType.MP4,
            category = MediaCategory.TweetVideo
        )
    ),
    wait = 5  // Twitterの仕様で数秒待たないと動画が利用可能になりません
).complete()
```


投票ツイートを投稿する. (公式クライアントのエミュレーションが必要です！)
```kotlin
client.status.createPollTweet(
    status = "どのSNSが一番好き？",
    choices = listOf("Twitter", "Facebook", "Mastodon", "Weibo"),
    minutes = 60 * 24 * 5 // 5 days
).complete()
```


UserStreamに接続し, ツイートを表示する.
```kotlin
val api = client.stream.userStream().complete()
val listener = api.listen(object: UserStreamListener {
    override fun onConnect() {
        println("UserStreamに接続しました.")
    }
    override fun onDisconnect() {
        println("UserStreamから切断されました.")
    }

    override fun onStatus(status: Status) {
        println(status.fullText)
    }
}).start(wait = false, autoReconnect = true)

// wait = falseで非同期でストリームを処理します

TimeUnit.SECONDS.sleep(10)
listener.terminate() // UserStreamを切断
```