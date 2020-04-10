#### onTapImage

function called when user clicks on a image in a TweetView, CompactTweetView or QuoteTweetView.
`typedef OnTapImage = void Function(List<String> allPhotos, int photoIndex, String hashcode);`

```dart

TweetView.fromTweet(
  Tweet.fromRawJson(
    snapshot.data,
  ),
  onTapImage: openImage,
);

void openImage(List<String> allPhotos, int photoIndex, String hashcode) {
  print("Opened ${allPhotos[photoIndex]}");
}
```