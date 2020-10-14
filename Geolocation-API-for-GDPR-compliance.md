In order to comply with [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation), we use an IP Geolocation API, [ip-api.com](https://ip-api.com). Every time an application like openstax.org (aka. "osweb") uses our `/user` API endpoint, as part of the logged in user's information is included whether or not he/she is inside or outside a country where GDPR is applies. 

How we use the API is very straightforward. We simply make a JSON GET request to `uri = URI("https://pro.ip-api.com/json/")` with the user's IP address as a parameter and our unique key, ie. 

```https://pro.ip-api.com/json/#{ip}?key=#{Rails.application.secrets.ip_api_key})```

The `User` model has an attribute `is_not_gdpr_location` where we store that info.

The relevant pieces of code are: 
- The user API action [Api::V1::UsersController#show](https://github.com/openstax/accounts/blob/660711e8985fa40e0fddc531f0115d7746048eac/app/controllers/api/v1/users_controller.rb#L117-L119) 
- The service object [SetGdprData](https://github.com/openstax/accounts/blob/660711e8985fa40e0fddc531f0115d7746048eac/lib/set_gdpr_data.rb#L3-L5) and [here](https://github.com/openstax/accounts/blob/660711e8985fa40e0fddc531f0115d7746048eac/lib/set_gdpr_data.rb#L66-L74) is where the actual API request is made.