Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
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
    * `ListShow`
      * `CardShow`
