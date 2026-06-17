[Facebook Games Scraper](https://apify.com/apify/facebook-games-scraper?fpr=data)

## What is Facebook Games Scraper?

It's a simple and powerful tool that allows you to **extract data from Facebook games**. To get that data, just **insert the search query** (usually the name of the game) **and click "Save & Start" button**. See [more Facebook scraping tools](https://apify.com/store/categories/social-media-scrapers?search=facebook) if you need to scrape [Facebook ads](https://apify.com/apify/facebook-ads-scraper), [comments](https://apify.com/apify/facebook-comments-scraper), [groups](https://apify.com/apify/facebook-groups-scraper), [marketplace](https://apify.com/apify/facebook-marketplace-scraper) or [page reviews](https://apify.com/apify/facebook-reviews-scraper).

## What Facebook games data can I extract?

With this Facebook API, you will be able to extract the following data from Facebook gaming:

| 🎮 Facebook game name | 🔗 Facebook gaming live channel name |
| --- | --- |
| 🔗 URL for Facebook game | 🖇️ URL for Facebook gaming live channe |
| 👥 Facebook follower count | 🧮 Concurrent viewer count |
| 📷 Cover image | 👀 Creator name |

## Why scrape all Facebook games?

You can scrape Facebook gaming for live channels and games information. That allows you to:

🕵️ Do market research or analysis

📈 Monitor trends

🥸 Identify hot spots for new popular Facebook games opportunites

## How do I use Facebook Games Scraper?

Facebook Games Scraper was designed to be easy to start with even if you've never extracted data from the web before. Here's how you can scrape all Facebook games data with this tool:

1. [Create](https://console.apify.com/sign-up) a free Apify account using your email.
2. Open [F](https://apify.com/apify/facebook-pages-scraper)[acebook Games Scraper.](https://apify.com/apify/facebook-games-scraper)
3. Add one Facebook game query to scrape its info. You can also choose gaming section and the maximum number of videos.
4. Click "Start" and wait for the data to be extracted.
5. Download your data in JSON, XML, CSV, Excel, or HTML.

That’s it. You’ve just scraped games on Facebook and have the data ready, congrats!

## 💸 How much will scraping Facebook Games cost you?

This scraper uses the Pay-per-result pricing model, so your costs can be easily calculated: it will cost you $5 to scrape 1,000 Facebook games, so $0.005 per game. Apify provides you with **$5 free usage credits** every month on the Apify Free plan, so you can scrape 1,000 games on Facebook gaming for free for those credits.

But if you need to extract data regularly, you should get an Apify subscription. We recommend our $49/month Starter plan — that one could get you up to 9,800 Facebook games every month.

## ⬇️ Input

To start the Facebook Games Scraper you only need to fill in the **game search query** aka which game you’re looking for. Additionaly, you might select the gaming section - whether you want to scrape live streams or you’re happy with Facebook games list, and the maximum number of videos.

In this example, we are about to scrape the best 20 fifa Facebook games.

```
{
    "dataType": "games",
    "resultsLimit": 20,
    "searchTerm": "fifa"
}
```

Click on the [input tab](https://apify.com/apify/facebook-games-scraper/input-schema) for a full explanation of an input example in JSON.

## ⬆️ Output sample

The results will be wrapped into a dataset which you can find in the **Storage** tab. Here's an excerpt from the dataset you'd get if you apply the input parameters above:
![Scrape Facebook games and streams](https://images.apifyusercontent.com/Zb_-LoM1_xX8AoTacWrtWRquKNOGH8r5x_i7C0bYQ28/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL2FwaWZ5LXByb2plY3RzL2FjdG9yLXJlYWRtZS1pbWFnZXMvNDQwYmE1ZDBmZTBhMmQ3MzAyNDA5MTdkODBiZGVjMjc3ZmIyZTJlMC9GYWNlYm9va19nYW1lc19maW5hbC5wbmc.webp)
And here is the same data but in JSON. You can choose in which format to download your Facebook games data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "facebookUrl": "https://www.facebook.com/gaming",
        "id": "418624150298799",
        "can_viewer_follow": false,
        "cover_image": {
            "uri": "https://scontent.fric1-1.fna.fbcdn.net/m1/v/t0.53032-6/An8It-RqtYa9NXtJ5xs1-Jv03xcKSlBBRcmfihZ8m2_LNlV_DL3MvIUcf5jjKO_KMwhvSoXfn0MfUXA4KIVKb_yJ30KHh2swW01z3fGQoDI?ccb=10-5&oh=00_AYBCQA-DVpz9QsW4fGRikiktKRz9QY0q2bbOrcg3Y37dkA&oe=6672AAA0&_nc_sid=cae86a"
        },
        "cvc": 3,
        "follower_count": 95849,
        "game_social_context": {
            "actors": {
                "nodes": []
            }
        },
        "name": "FIFA 23",
        "vanity": "fifa23",
        "url": "https://www.facebook.com/gaming/fifa23/",
        "does_viewer_follow": false,
        "__typename": "Game"
    }
]
```

## Do I need proxies to scrape Facebook Pages?

If you run the scraper on the Apify platform, for successful Facebook scraping you will need [residential proxies](https://apify.com/proxy?pricing=residential-ip#pricing) which are included in Apify's monthly Starter plan **($49)**.

For more details about how our pricing works, platform credits, proxies and usage, see the [platform pricing page](https://apify.com/pricing/actors) or this video guide on ▷ [how to choose the right subscription plan](https://www.youtube.com/watch?v=s_89WpOsKRI).

## What is the best Facebook scraper?

You can use any of the dedicated scrapers below if you want to scrape specific Facebook data. Each of them is built particularly for the relevant Facebook scraping case be it a group, reviews, comments or ads. Feel free to browse them:

| 🕵️‍♀️ [Facebook Search Scraper](https://apify.com/apify/facebook-search-scraper) | 🗓 [Facebook Events Scraper](https://apify.com/apify/facebook-events-scraper) |
| --- | --- |
| 🌟 [Facebook Reviews Scraper](https://apify.com/apify/facebook-reviews-scraper) | 📝 [Facebook Posts Scraper](https://apify.com/apify/facebook-posts-scraper) |
| 💬 [Facebook Comments Scraper](https://apify.com/apify/facebook-comments-scraper) | 👍 [Facebook Likes and Reactions Scraper](https://apify.com/apify/facebook-likes-scraper) |
| 👥 [Facebook Groups Scraper](https://apify.com/apify/facebook-groups-scraper) | 🏞 [Facebook Photos Scraper](https://apify.com/apify/facebook-photos-scraper) |
| 📢 [Facebook Ads Scraper](https://apify.com/apify/facebook-ads-scraper) | 📱 [Facebook Pages Info Scraper](https://apify.com/apify/facebook-page-contact-information) |
| #️⃣ [Facebook Hashtag Scraper](https://apify.com/apify/facebook-hashtag-scraper) |

## ❓FAQ

### Can I integrate Facebook Games Scraper with other apps?

Yes. This Facebook Games Scraper can be connected with almost any cloud service or web app thanks to integrations on the Apify platform. You can **integrate your Facebook Games data with Zapier, Slack, Make, Airbyte, GitHub, Google Sheets, Asana, LangChain** [and more](https://docs.apify.com/integrations).

You can also use [webhooks](https://docs.apify.com/integrations/webhooks) to carry out an action whenever an event occurs, e.g., get a notification whenever Facebook Games Scraper successfully finishes a run.

### Can I use Facebook Games Scraper as its own API?

Yes, you can use the Apify API to access Facebook Games Scraper programmatically. The API allows you to manage, schedule, and run Apify Actors, access datasets, monitor performance, get results, create and update Actor versions, and more.

To access the API using Node.js, you can use the `apify-client` [NPM package](https://apify.com/apify/facebook-games-scraper/api/client/nodejs). To access the API using Python, you can use the `apify-client` [PyPI package](https://apify.com/apify/facebook-games-scraper/api/client/python).

For detailed information and code examples, see the [API tab](https://apify.com/apify/facebook-games-scraper/api) or refer to the [Apify API documentation](https://docs.apify.com/api/v2).

### Can I use this Facebook Games API in Python?

Yes, you can use the Apify API with Python. To access the Facebook Games [API with Python](https://apify.com/apify/facebook-games-scraper/api/client/python), use the `apify-client` PyPI package. You can find more details about the client in our [Python Client documentation](https://docs.apify.com/api/client/python/).

### Is it legal to scrape Facebook Games data?

Our [Facebook scrapers](https://apify.com/store?search=facebook) are ethical and **do not extract any private user data**. They only extract what the user has chosen to share publicly. However, you should be aware that your results could contain personal data. You should not scrape personal data unless you have a legitimate reason to do so.

If you're unsure whether your reason is legitimate, consult your lawyers. You can also read our blog post on the [legality of web scraping](https://blog.apify.com/is-web-scraping-legal/) and [ethical scraping](https://blog.apify.com/what-is-ethical-web-scraping-and-how-do-you-do-it/).

### Not your cup of tea? Build your own games scraper.

Facebook Gaming scraper doesn’t exactly do what you need? You can always build your own! We have various [web scraping templates](https://apify.com/templates) in Python, JavaScript, and TypeScript to get you started. Alternatively, you can write it from scratch using our [open-source library Crawlee](https://crawlee.dev/). You can keep the scraper to yourself or make it public by adding it to Apify Store (and [find users](https://apify.com/partners/actor-developers) for it to make money).

### Your feedback

We’re always working on improving the performance of our Actors. So if you’ve got any technical feedback for Facebook Games Scraper or simply found a bug, please create an issue on the Actor’s [Issues tab](https://apify.com/apify/facebook-games-scraper/issues).