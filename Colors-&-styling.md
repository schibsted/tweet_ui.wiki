### TweetEmbed
For TweetEmbed you can set a custom background color and if it should use darkMode colors.

```dart
TweetEmbed.fromTweet(
    Tweet.fromRawJson(
        snapshot.data,
    ),
    backgroundColor: (darkMode) ? Colors.grey[800] : Colors.white,
    darkMode: darkMode,
    createdDateDisplayFormat: DateFormat("EEE, MMM d, ''yy"), // more on custom date format in another wiki
)
```
<img width="400" src="https://raw.githubusercontent.com/schibsted/tweet_ui/master/screenshots/embedded_1_photo_dark_mode.png">

### TweetView & CompactTweetView
All texts are customizable. You can copy from the `defaultxxx`, `defaultCompactxxx` and `defaultQuotexxx`styles like in the example below.

```dart
Card(
    color: Colors.grey,
    child: Padding(
      padding: const EdgeInsets.all(8.0),
      child: CompactTweetView.fromTweet(
        Tweet.fromRawJson(
          snapshot.data,
        ),
        useVideoPlayer: false,
        userNameStyle: defaultUserNameStyle.copyWith(fontWeight: FontWeight.w200),
        userScreenNameStyle: defaultUserScreenNameStyle.copyWith(fontWeight: FontWeight.w600),
        textStyle: defaultTextStyle.copyWith(
          fontWeight: FontWeight.w200,
          fontStyle: FontStyle.italic,
          shadows: [Shadow(color: Colors.white30)],
        ),
        clickableTextStyle: defaultClickableTextStyle.copyWith(color: Colors.white),
        retweetInformationTextStyle: defaultRetweetInformationStyle.copyWith(color: Colors.red),
        backgroundColor: Colors.grey,
        quoteUserNameStyle: defaultQuoteUserNameStyle.copyWith(fontWeight: FontWeight.w800),
        quoteUserScreenNameStyle: defaultQuoteUserScreenNameStyle.copyWith(fontWeight: FontWeight.w100),
        quoteTextStyle: defaultQuoteTextStyle.copyWith(fontStyle: FontStyle.italic),
        quoteClickableTextStyle: defaultQuoteClickableTextStyle.copyWith(color: Colors.cyanAccent),
        quoteBorderColor: Colors.blueAccent,
        quoteBackgroundColor: Colors.blueGrey,
      ),
    ),
  );
```

|    Variant    | Standard tweet                                                               | Compact tweet                                                               |
|:-------------:|:-----------------------------------------------------------------------------:|:----------------------------------------------------------------------------:|
| Custom styles | <img width="300" src="https://raw.githubusercontent.com/schibsted/tweet_ui/master/screenshots/standard_quote_custom.png"> | <img width="300" src="https://raw.githubusercontent.com/schibsted/tweet_ui/master/screenshots/compact_quote_custom.png"> |

<img width="800" src="https://raw.githubusercontent.com/schibsted/tweet_ui/master/screenshots/diagram.jpg">