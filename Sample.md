使用例
=====

ユーザ認証
-------------
```kotlin
val client = PenicillinClient {
    account {
        application("ConsumerKey", "ConsumerSecret")
        // 公式クライアントの ConsumerKey, ConsumerSecret は定義済みです
        // application(OfficialClient.OAuth1a.TwitterForiPhone)
    
        token("AccessToken", "AccessTokenSecret")
        // token("BearerToken")
    }
    
    emulationMode = EmulationMode.TwitterForiPhone  // Twitter for iPhone 準拠のリクエストを送る

    maxRetries = 5  // API エラー発生時のリトライを最大で5回まで行う
    retryInterval(1, TimeUnit.SECONDS)  // API エラー発生時のリトライに1秒間隔をあける
}
```

API 実行
-------------
[@Twitter](https://twitter.com/Twitter) のお気に入りを　10件取得する。(同期実行; 現在のスレッドで実行)
```kotlin
runCatching {
    client.favorites.list("Twitter", count = 10).complete()
}.onFailure { e ->
    logger.error(e) { "API　リクエスト中にエラーが発生しました。" }
}.onSuccess { response ->
    response.forEach {
        println("${it.user.name} @${it.user.screenName}\n${it.fullText()}")
    }

    // XXX @YYY
    // TWEET TEXT
}
```


ホームタイムラインを取得する。(非同期実行; コールバックスタイル)
```kotlin
client.timeline.home().queue { timeline ->
    timeline.forEach {
        println("${it.user.name} @${it.user.screenName}\n${it.fullText()}")

        // XXX @YYY
        // TWEET TEXT
    }
}
```


フォロワー一覧を全件取得する。(同期実行; カーソル操作)
```kotlin
client.followers.list().complete().untilLast().allUsers.forEach {
    println("${it.name} @${it.screenName}")

    // XXX @YYY
}
```


画像付きツイートを投稿する。(中断関数として実行)
```kotlin
client.statuses.updateWithMediaFile(
    status = "this is a media tweet.",
    media = listOf(
        MediaFileComponent(
            file = Paths.get("/path/to/image.png").toFile(),
            type = MediaType.PNG,
            category = MediaCategory.TweetImage
        )
    )
).await()
```


動画ツイートを投稿する。(同期実行)
```kotlin
client.statuses.updateWithMediaFile(
    status = "this is a video tweet.",
    media = listOf(
        MediaFileComponent(
            file = Paths.get("/path/to/file.mp4").toFile(),
            type = MediaType.MP4,
            category = MediaCategory.TweetVideo
        )
    ),
    waitSec = 5  // Twitterの仕様で数秒待たないと動画が利用可能になりません。
).complete()
```


投票ツイートを投稿する。(PenicillinClient でエミュレーションが必要です！)
```kotlin
client.statuses.createPollTweet(
    status = "Which SNSs do you like?",
    choices = listOf("Twitter", "Facebook", "Mastodon", "Weibo"),
    minutes = 60 * 24 * 5 // 5 days
).complete()
```


UserStream (Tweetstorm) に接続し, ツイートを表示する。(同期実行)
```kotlin
val stream = client.stream.user().await()
val listener = stream.listen(object: UserStreamListener {
    override suspend fun onConnect() {
        println("UserStream に接続しました。")
    }

    override suspend fun onDisconnect() {
        println("UserStream から切断されました。")
    }

    override suspend fun onStatus(status: Status) {
        println(status.fullText())
    }
}).startBlocking(true)

// startAwait() で中断関数としてストリームを処理します。

delay(10000)
listener.close() // UserStream から切断する
```