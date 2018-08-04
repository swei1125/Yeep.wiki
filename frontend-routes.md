##  Frontend Routes

Components are organized as follows:
* `Root`
  * `App`
     * `NavBar`
     * (main components)
     * `FootNote`

Main components:
* `/`
     * `Home`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/search`
     * `BizIndex`
        * `BizIndexItem`
* `/biz/new`
     * `BizForm`
* `/biz/:bizId`
     * `BizShow`
     * `ReviewIndex`
        * `ReviewIndexItem`
* `/users/:userId`
     * `Profile`
     * `ReviewIndex`
        * `ReviewIndexItem`
* `/newreview/:bizId`
     * `ReviewForm`