
| Test # | Status | Feature tested  | Action | Expected Result | Comment |
|---|---|---|---|---|---|
| 1.1  | passed   | feature/authentication | open app | login screen shows up | |
| 1.2  | passed   | feature/authentication | login with non-existing account | error-message screen shows up | |
| 1.3  | passed   | feature/authentication | login with wrong password | error-message screen shows up | |
| 1.4  | passed   | feature/authentication | login with correct credentials | home screen shows up, user authrized | |
| 2.1  | passed   | feature/homepage | open most popular movies screen | most popular movies screen displays scraped data | |
| 2.2  | passed   | feature/homepage | open most popular TVs screen | most popular TVs screen displays scraped data | |
| 3.1  | passed   | feature/search-service| type in real movie name into search bar | screen displays found results predictively | |
| 3.2  | passed   | feature/search-service| type in unreal movie into search bar | result screen displays no results found message | |