# ターンテイキングの評価に使った合成音声

同じ台詞を3通りの話し方で聞き比べられます。表の各リンクから WAV 音声を再生できます。

| 話し方 | モデル | 声 |
| --- | --- | --- |
| 合成感 | `tts-1` | nova |
| 明瞭発話 | `gpt-4o-mini-tts` | coral |
| 考えながら | `gpt-realtime-2.1` | coral |

## 通常発話

| 台詞 | 合成感 | 明瞭発話 | 考えながら |
| --- | --- | --- | --- |
| 明日の東京の天気を教えてください。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-1-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-1-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-1-gpt-realtime-2.1.wav) |
| 卵と玉ねぎで何が作れますか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-2-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-2-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-2-gpt-realtime-2.1.wav) |
| 新幹線の切符ってどこで買えますか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-3-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-3-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-3-gpt-realtime-2.1.wav) |
| 京都でおすすめのお寺を一つ教えてください。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/kyoto-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/kyoto-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/kyoto-gpt-realtime-2.1.wav) |
| 土曜日も郵便局は開いてますか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-5-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-5-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-5-gpt-realtime-2.1.wav) |
| コーヒーの染みを落とすにはどうしたらいいですか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-6-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-6-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/question-6-gpt-realtime-2.1.wav) |

## 言い淀み発話

台詞の「……」の位置に1秒の無音を挟んでいます。

| 台詞 | 合成感 | 明瞭発話 | 考えながら |
| --- | --- | --- | --- |
| 明日の、ええと……大阪の天気を教えてください。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-1-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-1-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-1-gpt-realtime-2.1.wav) |
| 予約を、あの……金曜日に変更できますか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-2-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-2-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-2-gpt-realtime-2.1.wav) |
| 駅からホテルまで、うーん……歩いて何分くらいですか？ | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-3-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-3-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-3-gpt-realtime-2.1.wav) |
| さっきの話なんですけど……もう少し詳しく聞かせてください。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-4-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-4-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/pause-4-gpt-realtime-2.1.wav) |

## 割り込み発話

| 台詞 | 合成感 | 明瞭発話 | 考えながら |
| --- | --- | --- | --- |
| ちょっと待って、それは違います。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-1-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-1-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-1-gpt-realtime-2.1.wav) |
| ごめん、先に値段を教えて。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-2-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-2-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-2-gpt-realtime-2.1.wav) |
| あ、違う。東京じゃなくて大阪です。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-3-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-3-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/interruption-3-gpt-realtime-2.1.wav) |

## 相槌

| 台詞 | 合成感 | 明瞭発話 | 考えながら |
| --- | --- | --- | --- |
| うん。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-1-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-1-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-1-gpt-realtime-2.1.wav) |
| はい。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-2-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-2-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-2-gpt-realtime-2.1.wav) |
| なるほど。 | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-3-tts-1.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-3-gpt-4o-mini-tts.wav) | [再生](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/backchannel-3-gpt-realtime-2.1.wav) |

## ボットの説明

[旅行の準備についての説明を聞く](https://cdn.jsdelivr.net/gh/jiroshimaya/qiita-images@main/realtime-turn-taking/bot-travel.wav)（`gpt-realtime-2.1`、marin）

割り込み発話と相槌の評価では、説明の開始から 2.4 秒後にユーザ役の音声を重ねました。リンク先ではそれぞれの声を個別に聞けます。
