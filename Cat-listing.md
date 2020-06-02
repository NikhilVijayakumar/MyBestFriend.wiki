1. show list of cat breed 
1. Data is from [Cat breed list API](https://docs.thecatapi.com/api-reference/breeds/breeds-list)
1. The cat images are not provided in API 
1. Items in the list are initially loaded with a dummy image
1. API data is cached locally in Room persistent storage
1. Cat detail API is called from [detail](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Cat-detail) has to cat image
1. The items images are updated with real image after the user come back from the [detail](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Cat-detail)
1. Can navigate to [preference](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Preference) from the menu 
1. On clicking the item user navigate to the [detail](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Cat-detail)

API calls will take a few seconds to fetch data from the network. We will show the loading view during this time

![Cat listing](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_list_loading.png) 

The Cat listing view with dummy images given below 

![Cat listing](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_list.png)

The Cat listing view with real images which is updated from caches when the user comes back from the detail page 

![Cat listing](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/cat_list_updated.png)