```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'ron@verygoodbuilding.co',
        fname: 'Ronald',
        lname: 'Swanson',
        img_url: 'http://host.com/fairbnb/users/1'
      },
      2: {
        id: 2,
        email: 'emailislame@gmail.com',
        fname: 'April',
        lname: 'Lovegate',
        img_url: 'http://host.com/fairbnb/users/2'
      },
      3: {
        id: 3,
        email: 'jerrygergich@netscape.net',
        fname: 'Jerry',
        lname: 'Gergich',
        img_url: 'http://host.com/fairbnb/users/3'
      }
    },
    spots: {
      1: {
        id: 1,
        name: 'Lakeside Highrise', 
        type: 'Apartment',
        description: 'Steps from beer, bbq, and breakfast tacos',
        city: 'Austin',
        lat: 30.266207,
        lng: -97.7503212,
        rate: 2,
        num_guests: 4,   
        num_beds: 2,
        num_baths: 1,
        amenity_id: [1,2,3]
      },
      2: {
        id: 2,
        name: 'Bushwick Couch',   
        type: 'Couch',
        description: 'Its a couch. In Bushwick!',
        city: 'Brooklyn',
        lat: 40.705504,
        lng: -73.9393297,        
        rate: 4,
        num_guests: 1,   
        num_beds: 0,
        num_baths: 1,
        amenity_id: [1]
      }
    },
    amenities: {      
      1: {
        id: 1,
        type: 'wifi',
        img_url: 'http://host.com/fairbnb/amenities/1'
      },
      2: {
        id: 2,
        type: 'kitchen'
        img_url: 'http://host.com/fairbnb/amenities/2'
      },
      3: {
        id: 3,
        type: 'laundry'
        img_url: 'http://host.com/fairbnb/amenities/3'
      },
      4: {
        id: 4,
        type: 'tv'
        img_url: 'http://host.com/fairbnb/amenities/4'
      }  
    },
    bookings: {
      1: {
        id: 1,
        spot_id: 2,
        guest_id: 1,
        host_id: 56,
        check_in: '2019-02-04T09:00:00+05:00',
        check_out: '2019-04-26T16:00:00+05:00',
        num_guests: 1,
        total_rate: 382
      },
      2: {
        id: 2,
        spot_id: 1,
        guest_id: 2,
        host_id: 45,
        check_in: '2019-03-25T13:30:00+05:00',
        check_out: '2019-04-05T16:12:15+05:00',
        num_guests: 4,
        total_rate: 10
      }
    },
    Reviews: {
      1: {
        id: 1,
        spot_id: 2,
        guest_id: 1,
        body: 'Just as advertised. A couch located in Bushwick',
        rating: 4
      },
      2: {
        id: 2,
        spot_id: 1,
        guest_id: 2,
        body: 'The bed was too soft and too hard. Sad.',
        rating: 1
      }
    },
    photos: {      
      128: {
        id: 128,
        spot_id: 19,
        img_url: 'http://host.com/fairbnb/spots/128'
      },
      287: {
        id: 287,
        spot_id: 100,
        img_url: 'http://host.com/fairbnb/spots/287'
      }
    },
    messages: {
      10987: {
        id: 10987,
        booking_id: 45,
        sender_id: 3,
        body: 'I cant find the key, are you sure its under the mat?'
      },
      11789: {
        id: 11789,
        booking_id: 45,
        sender_id: 2,
        body: 'No, not the mat. The cat'
      },
      12458: {
        id: 12458,
        booking_id: 45,
        sender_id: 3,
        body: 'oh...'
      }
    }
  },
  ui: {
    loading: true/false
    }
  },
  errors: {
    auth: [invalid email/password],
    booking: [please select a check-out date],
    reviews: [reviews require ratings]
  },
  session: {
    currentUser: 45
  }
}


```