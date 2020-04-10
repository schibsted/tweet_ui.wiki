From version 1.2.0 you can pass a `createdDateDisplayFormat` parameter that is a DateFormat class. If you don't set it it will default to DateFormat("HH:mm • MM.dd.yyyy", 'en_US'). 
For more information on how to create a Date format please check this [DateFormat documentation](https://pub.dev/documentation/intl/latest/intl/DateFormat-class.html)

```dart

TweetView.fromTweet(
  Tweet.fromRawJson(
    snapshot.data,
  ),
  createdDateDisplayFormat: DateFormat("EEE, MMM d, ''yy"),
);
```

| Custom date tweet                                                               |
|:-----------------------------------------------------------------------------:|
| ![img](https://raw.githubusercontent.com/schibsted/tweet_ui/master/screenshots/custom_date_example.jpg) |
