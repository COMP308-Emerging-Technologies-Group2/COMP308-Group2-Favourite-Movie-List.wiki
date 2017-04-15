
| Test # | Status | Feature tested  | Action | Expected Result | Comment |
|---|---|---|---|---|---|
| 1.1  | passed   | feature/authentication | open app | login screen shows up | |
| 1.2  | passed   | feature/authentication | login with non-existing account | error-message screen shows up | |
| 1.3  | passed   | feature/authentication | login with wrong password | error-message screen shows up | |
| 1.4  | passed   | feature/authentication | login with correct credentials | home screen shows up, user authorized | |
| 1.5  | passed   | feature/authentication | login with empty credentials | error-message screen shows up | |
| 1.6  | passed   | feature/authentication | request a password reset | email-based password reset updates password | |
| 2.1  | passed   | feature/homepage | open most popular movies screen | most popular movies screen displays scraped data | |
| 2.2  | passed   | feature/homepage | open most popular TVs screen | most popular TVs screen displays scraped data | |
| 3.1  | passed   | feature/search-service| type in real movie name into search bar | screen displays found results predictively | |
| 3.2  | passed   | feature/search-service| type in unreal movie into search bar | result screen displays no results found message | |
| 3.3  | passed   | feature/search-service| find a movie without poster '1234' | poster placeholder displayed  | |
| 4.1  | passed   | feature/favorites| open favorites screen | favorites displayed | |
| 4.2  | passed   | feature/favorites| delete favorite from favorites screen | favorites deleted, list updated| |
| 4.3  | passed   | feature/favorites| add to favorite on movie details page | movie shown on favorites screen| |
| 4.4  | passed   | feature/favorites| tap on found user on search user page | favorites of found user displayed| |
| 4.5  | passed   | feature/favorites| tap on friend on friend list page | favorites of friend displayed| |
| 4.6  | passed   | feature/favorites| tap Calendar to add release event to calendar | event gets added with native calendar app| |
| 5.1  | passed   | feature/search-user| type in existing name into search bar | screen displays found result | |
| 5.2  | passed   | feature/search-user| type in existing email into search bar | screen displays found result | |
| 5.3  | passed   | feature/search-user| type in non-existing name into search bar | no results found message displayed | |
| 5.4  | passed   | feature/search-user| type in non-existing email into search bar | no results found message displayed | |
| 6.1  | passed   | feature/friends| open friends screen | friend list displayed | |
| 6.2  | passed   | feature/friends| delete friend from friend list screen | friend deleted, list updated| |
| 6.3  | passed   | feature/friends| add to favorite on search user screen | friend shown on friend list screen| |
| 6.4  | passed   | feature/friends| add to favorite on search user twice| alert about existing friend displayed| |
| 7.1  | passed   | feature/profile| tap on profile menu item| profile gets displayed| |
| 7.2  | passed   | feature/profile| edit profile data| profile data gets updated| |
| 8.1 | passed   | feature/episodes| tap on episodes if TV| episode list gets displayed| |
| 8.2  | passed   | feature/episodes| tap on episode |episode details gets displayed| |