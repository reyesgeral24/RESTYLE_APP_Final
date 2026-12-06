# RESTYLE

*Great pieces deserve a second life.*

RESTYLE is a second-hand fashion marketplace for Android. Shoppers can find pieces that go together, and sellers can give clothes a second life. **Style This Item** suggests pieces from the catalogue based on the selected listing.

## How to use RESTYLE

1. Create an account or sign in. On **Home**, search or filter by category, then tap a listing to see its details.
2. Tap the heart to save a listing, **Style This Item** to see matching pieces, or **Add to Cart** to put it in your shopping bag. Open checkout to submit a purchase request.
3. To publish an item, open **Sell**, enter its details and city, then take or choose a photo. You can also record or choose an MP4 clip. Play the preview and tap **Publish Item**.
4. To replay a locally saved clip, open the published listing on the same device while signed in as the seller. In **Item Details**, tap **Video** and play the clip.
5. Open **Map** and search for a city to see where listings are available. In **Profile → My Listings**, select one of your listings to edit or remove it.

## Course requirements

| Component | How RESTYLE implements it |
| --- | --- |
| User interface | XML layouts, Kotlin activities, and a searchable, filterable catalogue. |
| Authentication | Firebase Authentication supports sign-up, sign-in, and sign-out. |
| Maps | Google Maps shows listing markers by city and supports city search. |
| Audio | VideoView plays the audio track when the selected or recorded clip contains sound. |
| Video | Sellers can pick or record a clip, preview it in Sell, and replay a saved local clip in Item Details. |
| Sensors, camera, and microphone | Android's camera app uses the image sensor for photos and video. The device microphone records sound when capturing video with audio. |
| Database | Cloud Firestore stores listings, photos, favourites, carts, and purchase requests. SQLite stores references to video files saved on the device. |

## Run in Android Studio

1. Open the project root in Android Studio.
2. Place the project's Firebase configuration file, `google-services.json`, in `app/`.
3. Set `MAPS_API_KEY` in `local.properties` at the project root.
4. Sync Gradle, select an Android emulator or device, and click **Run**.

## Future enhancements

Future versions could let buyers play listing videos on their own devices, add payment processing to the purchase request flow, and validate message delivery between buyer and seller accounts.

Mobile Application Development, SOFE 4640U, Fall 2026  
Group 4
