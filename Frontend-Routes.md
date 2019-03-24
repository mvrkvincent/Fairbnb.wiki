Components organized as follows:
* `Root`
  * `APP`
    * `NavBar`
    * rendered components
    * `Footer`

The following routes will render components, as defined in `App`, between `NavBar` and `Footer`:
* `/`
  * `Landing`
* `/signup`
  * `SessionForm`
* `/signin`
  * `SessionForm`
* `/users/:id`
  * `ProfileComponent`
* `/messages`
  * `MessagesIndex`
    * `MessagesIndexComponent`
* `/messages/new`
  * `MessageForm`
* `/spots`
  * `SpotsIndex`
    * `SpotIndexItem`
    * `MapComponent`
* `/spots/:id`
  * `SpotShow`
* `/spots/new`
  * `SpotsForm`
* `/spots/:id/edit`
  * `SpotForm`
* `/spots/:id/booking`
  * `BookingForm`
* `/bookings`
  * `BookingsIndex`
    * `BookingsIndexItem`

  
