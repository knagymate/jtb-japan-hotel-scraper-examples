# Input and output fields of the JTB Japan Hotel Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `searchType` | string | `hotel` | Hotel only, flight + hotel package, or train (Shinkansen / JR) + hotel package. One of `hotel`, `air_hotel`, `train_hotel`. |
| `search` | string | required | Prefecture, city, onsen town or area in Japan. Type it in Japanese for the most precise match, exactly as on jtb.co.jp, e.g. 京都, 箱根, 金沢, 沖縄 or 新宿. English names of prefectures and about 200 popular places (Kyoto, Hakone, Kanazawa, Niseko ...) also work. |
| `maxItems` | integer | `100` | Maximum number of properties to scrape. |
| `checkIn` | string | – | Check-in date (and outbound travel date for packages), YYYY-MM-DD. Leave both dates empty to search a 1-night stay 7 days from today. |
| `checkOut` | string | – | Check-out date (and return travel date for packages), YYYY-MM-DD, later than the check-in date. |
| `rooms` | integer | `1` | Number of rooms. Guests are spread evenly over the rooms. From 1 to 10. |
| `adults` | integer | `2` | Number of adults, at least one per room. From 1 to 40. |
| `children` | integer | `0` | Number of children (elementary school age, with their own bed). From 0 to 20. |
| `departureAirport` | string | `HND` | Airport you fly from. Used only with `searchType` `air_hotel`; the arrival airport is picked from the destination. One of 61 values, such as `TYO`, `HND`, `NRT`, `OSA`. |
| `departurePrefecture` | string | `13` | Prefecture you travel from by Shinkansen / JR. Two-digit prefecture code: `13` is Tokyo, `27` is Osaka. Used only with `searchType` `train_hotel`. One of 47 values, such as `01`, `02`, `03`, `04`. |
| `sortBy` | string | `recommended` | Order of the results, as on JTB's search page. Price order is by the price per adult. One of `recommended`, `review_score`, `price_low_to_high`, `price_high_to_low`. |
| `minPrice` | integer | – | Lowest price per adult in Japanese yen, tax included. |
| `maxPrice` | integer | – | Highest price per adult in Japanese yen, tax included. |
| `mealTypes` | array | – | Only properties with plans that include any of these meal options. Any of `breakfast_and_dinner`, `breakfast_only`, `dinner_only`, `no_meals`. |
| `roomTypes` | array | – | Only properties with any of these room types. Leave empty for all. Any of `single`, `twin`, `double`, `triple`, `four_beds`, `japanese_style`, `japanese_western_style`, `western_style`, `suite`, `special_room`, `maisonette`, `villa`, `cottage`, `shared_room`, `other`. |
| `reviewScores` | array | – | Only properties whose JTB guest score (0–100) is in any of these ranges. JTB also returns some properties without a JTB guest score that have a matching Rakuten Travel rating; their reviewScore is null. Any of `90_plus`, `80_89`, `70_79`. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
A value the site does not show is `null` or empty.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | JTB ID of the property. | `8413030` |
| `name` | string | Property name in Japanese. | `草庵秋桜` |
| `nameKana` | string | Reading of the name in kana. | `ソウアンコスモス` |
| `url` | string | JTB page of the property with your dates and guests. | `https://www.jtb.co.jp/kokunai-hotel/htl/8413030/?godate=2027…` |
| `searchType` | string | Search type of the run: hotel, air_hotel or train_hotel. | `hotel` |
| `image` | string | URL of the main photo. | `https://dom.jtb.co.jp/yado/photo2/LL/8/8413030/8413030130000…` |
| `images` | array | URLs of all photos in the search results. | `https://dom.jtb.co.jp/yado/photo2/LL/8/8413030/8413030130000…` |
| `prefecture` | string | Prefecture in Japanese, e.g. 京都府. | `大分県` |
| `area` | string | Area within the prefecture, in Japanese. | `湯布院` |
| `subArea` | string | Smaller area within the area, in Japanese. | `湯布院` |
| `address` | string | Address in Japanese. | `大分県由布市湯布院町大字川上１５００` |
| `zipCode` | string | Postal code. | `879-5102` |
| `city` | string | City or municipality in Japanese. | `由布市` |
| `location` | object | GPS coordinates of the property. |  |
| `location.latitude` | number | Latitude. | `33.266605` |
| `location.longitude` | number | Longitude. | `131.365573` |
| `accessInfo` | string | How to get to the property, in Japanese. | `ＪＲ久大線由布院駅→徒歩約１５分またはタクシー約５分` |
| `description` | string | JTB's description of the property, in Japanese. | `身体にやさしいを目指して地場野菜・自家米を使った季節の懐石料理と、また来るねと言っていただけるような温かなおもてなしを目…` |
| `reviewScore` | integer | JTB guest score, 0-100. Null if JTB shows no score. | `94` |
| `reviewCount` | integer | Number of JTB guest reviews. Null if there is no JTB guest score. | `19` |
| `reviewSubScores` | object | JTB guest scores by topic, 0-100. Null if JTB shows none. |  |
| `reviewSubScores.service` | integer | JTB guest score for service, 0-100. | `94` |
| `reviewSubScores.room` | integer | JTB guest score for the room, 0-100. | `87` |
| `reviewSubScores.dinner` | integer | JTB guest score for dinner, 0-100. | `95` |
| `reviewSubScores.breakfast` | integer | JTB guest score for breakfast, 0-100. | `95` |
| `reviewSubScores.bath` | integer | JTB guest score for the bath, 0-100. | `88` |
| `rakutenReviewScore` | number | Rakuten Travel rating of the property, 1-5. Null if JTB shows none. | `4.6` |
| `rakutenReviewCount` | integer | Number of Rakuten Travel reviews. Null if there is no Rakuten Travel rating. | `35` |
| `rakutenReviewSubScores` | object | Rakuten Travel ratings by topic, 1-5. Null if JTB shows none. |  |
| `rakutenReviewSubScores.facilities` | number | Rakuten Travel rating for facilities, 1-5. | `4.3` |
| `rakutenReviewSubScores.meals` | number | Rakuten Travel rating for meals, 1-5. | `4.4` |
| `rakutenReviewSubScores.bath` | number | Rakuten Travel rating for the bath, 1-5. | `4.1` |
| `rakutenReviewSubScores.room` | number | Rakuten Travel rating for the room, 1-5. | `4.6` |
| `rakutenReviewSubScores.service` | number | Rakuten Travel rating for service, 1-5. | `4.4` |
| `rakutenReviewSubScores.location` | number | Rakuten Travel rating for location, 1-5. | `4.6` |
| `facilities` | object | Bath, parking, Wi-Fi and station facilities shown by JTB. |  |
| `facilities.hasLargeBath` | boolean | Has a large shared bath. | `true` |
| `facilities.hasOnsen` | boolean | Has a hot spring (onsen). | `true` |
| `facilities.hasOpenAirBath` | boolean | Has an open-air bath. | `true` |
| `facilities.hasFreeFlowingHotSpring` | boolean | Has a free-flowing hot spring. | `true` |
| `facilities.nearStation` | boolean | Within 5 minutes of a station. | `false` |
| `facilities.hasParking` | boolean | Has parking. | `true` |
| `facilities.hasWifi` | boolean | Has Wi-Fi. | `false` |
| `isJtbPremium` | boolean | True if the property is in JTB's premium selection. | `false` |
| `pricePerAdult` | number | Lowest price per adult for the whole stay in JPY, tax included. Package prices include the transport. Null if no plan is free. | `42556` |
| `maxPricePerAdult` | number | Highest plan price per adult for the whole stay in JPY, tax included. Package prices include the transport. | `54769` |
| `totalPrice` | number | Lowest price for all guests for the whole stay in JPY. Only in hotel searches, null for packages. | `85112` |
| `priceCurrency` | string | Currency of the prices, always JPY. | `JPY` |
| `isAvailable` | boolean | False if no plan is free for these dates and guests. | `true` |
| `cheapestPlan` | object | Plan behind the lowest price of a package. Null in hotel searches. |  |
| `cheapestPlan.planId` | string | JTB plan ID. | `X4.DPPF_TOUR2.OC2.20.LA` |
| `cheapestPlan.roomType` | string | Room type in Japanese. | `ツイン 禁煙` |
| `cheapestPlan.roomSize` | string | Room size, e.g. 54平米. | `38平米` |
| `cheapestPlan.mealType` | string | Meals included, in Japanese. | `朝食のみ` |
| `outboundFlight` | object | Outbound flight of the package. Only in air_hotel searches. |  |
| `outboundFlight.flightNumber` | string | Flight number, e.g. JAL919. | `JAL901` |
| `outboundFlight.airline` | string | Airline as given by JTB. | `JAL` |
| `outboundFlight.date` | string | Flight date, YYYY-MM-DD. | `2027-02-18` |
| `outboundFlight.departureAirport` | string | Departure airport code. | `HND` |
| `outboundFlight.departureAirportName` | string | Departure airport name in Japanese. | `東京/羽田空港` |
| `outboundFlight.departureTime` | string | Local departure time, HH:MM. | `06:20` |
| `outboundFlight.arrivalAirport` | string | Arrival airport code. | `OKA` |
| `outboundFlight.arrivalAirportName` | string | Arrival airport name in Japanese. | `沖縄/那覇空港` |
| `outboundFlight.arrivalTime` | string | Local arrival time, HH:MM. | `09:20` |
| `outboundFlight.seatClass` | string | Seat class in Japanese. | `普通席` |
| `outboundFlight.hasTransfer` | boolean | True if the trip has a transfer. | `false` |
| `returnFlight` | object | Return flight of the package. Only in air_hotel searches. |  |
| `returnFlight.flightNumber` | string | Flight number, e.g. JAL919. | `JAL906` |
| `returnFlight.airline` | string | Airline as given by JTB. | `JAL` |
| `returnFlight.date` | string | Flight date, YYYY-MM-DD. | `2027-02-20` |
| `returnFlight.departureAirport` | string | Departure airport code. | `OKA` |
| `returnFlight.departureAirportName` | string | Departure airport name in Japanese. | `沖縄/那覇空港` |
| `returnFlight.departureTime` | string | Local departure time, HH:MM. | `11:40` |
| `returnFlight.arrivalAirport` | string | Arrival airport code. | `HND` |
| `returnFlight.arrivalAirportName` | string | Arrival airport name in Japanese. | `東京/羽田空港` |
| `returnFlight.arrivalTime` | string | Local arrival time, HH:MM. | `13:55` |
| `returnFlight.seatClass` | string | Seat class in Japanese. | `普通席` |
| `returnFlight.hasTransfer` | boolean | True if the trip has a transfer. | `false` |
| `trainRoute` | object | Train stations of the package. Only in train_hotel searches. |  |
| `trainRoute.departureStation` | string | Departure station in Japanese. | `東京` |
| `trainRoute.arrivalStation` | string | Arrival station in Japanese. | `京都` |
| `departureAirport` | string | Departure airport code from the input. Only in air_hotel searches. | `HND` |
| `departurePrefecture` | string | Name of the departure prefecture in English. Only in train_hotel searches. | `Tokyo` |
| `checkIn` | string | Check-in date, YYYY-MM-DD. | `2027-02-16` |
| `checkOut` | string | Check-out date, YYYY-MM-DD. | `2027-02-17` |
| `nights` | integer | Number of nights. | `1` |
| `rooms` | integer | Number of rooms searched. | `1` |
| `adults` | integer | Number of adults searched. | `2` |
| `children` | integer | Number of children searched. | `0` |
| `scrapedAt` | string | Time of scraping, ISO 8601 UTC. | `2026-12-23T22:37:09Z` |
