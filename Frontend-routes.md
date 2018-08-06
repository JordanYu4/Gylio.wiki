
What component(s) is being displayed? For example, at /tweets, we will render the TweetsIndex.
Does the component need a specific record? Can that record be identified by a wildcard in the URL?
If search results are being displayed, is the query string in the URL bar? For the frontend, try to model your app's routes to the one you are cloning. Remember, our frontend routes are being used to dictate what components will be rendered, so make sure to consider your route params.

---

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
  * `Home`
    * `LeftSidebar` (nav to board index)
    * `RightSidebar` (recently viewed boards)
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `BoardIndex`
    * `BoardIndexItem`
* `/boards/new`
  * `BoardForm`
* `/boards/:boardId`
  * `BoardShow`
    * `BoardHeader`
      * `BoardMenu`
    * `BoardCanvas`
      * `ListShow`
        * `CardShow`
        * `CardForm`
    * `ListForm`
