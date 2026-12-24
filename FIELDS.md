# Output fields of the JTB Japan Hotel Scraper

Generated from the dataset schema of the Actor and from real results. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | JTB property ID | `8413030` |
| `name` | string | Property name | `草庵秋桜` |
| `nameKana` | string | Kana reading of the name | `ソウアンコスモス` |
| `url` | string | Property page on JTB with your dates and guests | `https://www.jtb.co.jp/kokunai-hotel/htl/8413030/?godate=2027…` |
| `searchType` | string | `hotel`, `air_hotel` or `train_hotel` | `hotel` |
| `image` | string | Main photo | `https://dom.jtb.co.jp/yado/photo2/LL/8/8413030/8413030130000…` |
| `images` | array | All photo links | `https://dom.jtb.co.jp/yado/photo2/LL/8/8413030/8413030130000…` |
| `prefecture` | string | Prefecture | `大分県` |
| `area` | string | JTB area within the prefecture | `湯布院` |
| `subArea` | string | JTB sub-area, such as a city district or hot spring town | `湯布院` |
| `address` | string | Full address | `大分県由布市湯布院町大字川上１５００` |
| `zipCode` | string | Postal code | `879-5102` |
| `city` | string | City, town or village | `由布市` |
| `location` | object | Coordinates |  |
| `location.latitude` | number | Latitude | `33.266605` |
| `location.longitude` | number | Longitude | `131.365573` |
| `accessInfo` | string | How to get there | `ＪＲ久大線由布院駅→徒歩約１５分またはタクシー約５分` |
| `description` | string | JTB's description of the property | `身体にやさしいを目指して地場野菜・自家米を使った季節の懐石料理と、また来るねと言っていただけるような温かなおもてなしを目…` |
| `reviewScore` | integer | JTB guest score, 0-100 | `94` |
| `reviewCount` | integer | Number of JTB guest reviews | `19` |
| `reviewSubScores` | object | JTB sub-scores, 0-100 |  |
| `reviewSubScores.service` | integer | JTB guest score for service, 0-100 | `94` |
| `reviewSubScores.room` | integer | JTB guest score for the room, 0-100 | `87` |
| `reviewSubScores.dinner` | integer | JTB guest score for dinner, 0-100 | `95` |
| `reviewSubScores.breakfast` | integer | JTB guest score for breakfast, 0-100 | `95` |
| `reviewSubScores.bath` | integer | JTB guest score for the bath, 0-100 | `88` |
| `rakutenReviewScore` | number | Rakuten Travel rating, 1-5 | `4.6` |
| `rakutenReviewCount` | integer | Number of Rakuten Travel reviews | `35` |
| `rakutenReviewSubScores` | object | Rakuten Travel sub-ratings, 1-5 |  |
| `rakutenReviewSubScores.facilities` | number | Rakuten Travel rating for facilities, 1-5 | `4.3` |
| `rakutenReviewSubScores.meals` | number | Rakuten Travel rating for meals, 1-5 | `4.4` |
| `rakutenReviewSubScores.bath` | number | Rakuten Travel rating for the bath, 1-5 | `4.1` |
| `rakutenReviewSubScores.room` | number | Rakuten Travel rating for the room, 1-5 | `4.6` |
| `rakutenReviewSubScores.service` | number | Rakuten Travel rating for service, 1-5 | `4.4` |
| `rakutenReviewSubScores.location` | number | Rakuten Travel rating for location, 1-5 | `4.6` |
| `facilities` | object | Facility flags |  |
| `facilities.hasLargeBath` | boolean | Large bath | `true` |
| `facilities.hasOnsen` | boolean | Hot spring (onsen) | `true` |
| `facilities.hasOpenAirBath` | boolean | Open-air bath (rotenburo) | `true` |
| `facilities.hasFreeFlowingHotSpring` | boolean | Free-flowing hot spring (kakenagashi) | `true` |
| `facilities.nearStation` | boolean | Near a station | `false` |
| `facilities.hasParking` | boolean | Parking | `true` |
| `facilities.hasWifi` | boolean | Wi-Fi | `false` |
| `isJtbPremium` | boolean | In JTB's premium selection | `false` |
| `pricePerAdult` | number | Lowest price per adult for the whole stay, tax included; packages include the transport | `42556` |
| `maxPricePerAdult` | number | Highest plan price per adult for the whole stay | `54769` |
| `totalPrice` | number | Lowest price for all guests and the whole stay, hotel-only searches | `85112` |
| `priceCurrency` | string | Always `JPY` | `JPY` |
| `isAvailable` | boolean | `false` if no plan can be booked; prices are then empty | `true` |
| `cheapestPlan` | object | Plan behind the lowest price of a package |  |
| `cheapestPlan.planId` | string | JTB plan ID | `X4.DPPF_TOUR2.OC2.20.LA` |
| `cheapestPlan.roomType` | string | Room type | `ツイン 禁煙` |
| `cheapestPlan.roomSize` | string | Room size | `38平米` |
| `cheapestPlan.mealType` | string | Meals included | `朝食のみ` |
| `outboundFlight` | object | Outbound flight of a flight + hotel package |  |
| `outboundFlight.flightNumber` | string | Flight number | `JAL901` |
| `outboundFlight.airline` | string | Airline | `JAL` |
| `outboundFlight.date` | string | Flight date, YYYY-MM-DD | `2027-02-18` |
| `outboundFlight.departureAirport` | string | Departure airport code | `HND` |
| `outboundFlight.departureAirportName` | string | Departure airport name | `東京/羽田空港` |
| `outboundFlight.departureTime` | string | Departure time | `06:20` |
| `outboundFlight.arrivalAirport` | string | Arrival airport code | `OKA` |
| `outboundFlight.arrivalAirportName` | string | Arrival airport name | `沖縄/那覇空港` |
| `outboundFlight.arrivalTime` | string | Arrival time | `09:20` |
| `outboundFlight.seatClass` | string | Seat class | `普通席` |
| `outboundFlight.hasTransfer` | boolean | Flight with a transfer | `false` |
| `returnFlight` | object | Return flight of a flight + hotel package |  |
| `returnFlight.flightNumber` | string | Flight number | `JAL906` |
| `returnFlight.airline` | string | Airline | `JAL` |
| `returnFlight.date` | string | Flight date, YYYY-MM-DD | `2027-02-20` |
| `returnFlight.departureAirport` | string | Departure airport code | `OKA` |
| `returnFlight.departureAirportName` | string | Departure airport name | `沖縄/那覇空港` |
| `returnFlight.departureTime` | string | Departure time | `11:40` |
| `returnFlight.arrivalAirport` | string | Arrival airport code | `HND` |
| `returnFlight.arrivalAirportName` | string | Arrival airport name | `東京/羽田空港` |
| `returnFlight.arrivalTime` | string | Arrival time | `13:55` |
| `returnFlight.seatClass` | string | Seat class | `普通席` |
| `returnFlight.hasTransfer` | boolean | Flight with a transfer | `false` |
| `trainRoute` | object | Train route of a train + hotel package |  |
| `trainRoute.departureStation` | string | Departure station | `東京` |
| `trainRoute.arrivalStation` | string | Arrival station | `京都` |
| `departureAirport` | string | Departure airport you searched with, flight + hotel only | `HND` |
| `departurePrefecture` | string | Departure prefecture you searched with, train + hotel only | `Tokyo` |
| `checkIn` | string | Check-in date, YYYY-MM-DD | `2027-02-16` |
| `checkOut` | string | Check-out date, YYYY-MM-DD | `2027-02-17` |
| `nights` | integer | Number of nights | `1` |
| `rooms` | integer | Number of rooms searched | `1` |
| `adults` | integer | Number of adults searched | `2` |
| `children` | integer | Number of children searched | `0` |
| `scrapedAt` | string | Time of the run, UTC | `2026-12-23T22:37:09Z` |
