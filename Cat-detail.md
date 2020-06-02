1. Details of a cat from a specific breed
1. Data is from [Cat details API](https://docs.thecatapi.com/example-by-breed)
1. API data is cached locally in Room persistent storage
1. Details are fetched from the cache based on user [preferences](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Preference)(ie metric or imperial)
1. The color theme is dynamic based on image fetched
1. The color theme is updated using Jetpack Palette

API calls will take a few seconds to fetch data from the network. We will show the loading view during this time

![Cat detail](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_detail_loading.png) 

The Cat detail color theme is dynamic  

![Cat detail](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_detail_brown.png)

The Cat details color is updated dynamically using Jetpack Palette. However, at times Jetpack Palette failed to fetch color. During this scenario, we will provide a default color theme

![Cat detail](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_details_blue.png)

The Cat detail cat weight is based on user preference and weight in kilograms 

![Cat detail](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_details_red.png)

The Cat detail cat weight is based on user preference and weight in pounds

![Cat detail](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_details_red_lbs.png)


