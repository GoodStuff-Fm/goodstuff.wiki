## Import an Existing Show Into Transistor

1) Use the current Goodstuff RSS feed, i.e. `https://goodstuff.network/morningshow/feed.xml`, and add a new show to Transistor.

Make sure to **import an existing podcast** and **entering your RSS feed manually**. **Don't** search for your show in Apple Podcasts.

When you import, it will take a few minutes (or an hour) depending on how many episodes you have.

2) Check the new show in Transistor and make sure the show's settings transferred. i.e. `https://dashboard.transistor.fm/shows/25-a-video-game-review-podcast/edit`

- Season or episodic
- keywords
- publishing timezone

3) Check a few episodes to make sure episode numbering, show notes, and other episode specific details imported properly.

4) Use the new RSS feed URL (found under **Distribution**) and replace it in `_data/shows.yml`

i.e. `rss: https://goodstuff.network/25c/feed.xml` becomes `rss: https://feeds.transistor.fm/25-a-video-game-review-podcast`

5) Update [_redirects](https://github.com/GoodStuff-Fm/goodstuff/blob/master/_redirects) to point to new RSS feed URL.

i.e. on a new line put `/25c/feed.xml https://feeds.transistor.fm/25-a-video-game-review-podcast` with your correct info.

6) Update [shows.yml](https://github.com/GoodStuff-Fm/goodstuff/blob/master/_data/shows.yml) with the **latest** embed code from Transistor.

i.e. `latest: https://share.transistor.fm/e/25c-an-apple-arcade-review-podcast/latest` became `https://share.transistor.fm/e/25-a-video-game-review-podcast/latest`

You can find this in the Transistor dashboard and look for **Embeds**. You'll have to strip out the URL from the embed code that will look like this by grabbing everything after `...src="` up to `...">`

`<iframe width="100%" height="180" frameborder="no" scrolling="no" seamless src="https://share.transistor.fm/e/25-a-video-game-review-podcast/latest"></iframe>`

6) Optional for now but eventually we'll have to replace each episodes MP3 url in the episode page's HTML metadata. 

We don't have to delete the old "show" in Transistor but eventually it'd be good to have consistency for tracking download numbers.