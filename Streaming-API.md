We use the Salesforce streaming API to receive real-time updates from Salesforce when a contact changes, so we can display faculty status and update their contact ID instantly.

The streaming functionality consists of a [rake task](https://github.com/openstax/accounts/blob/streaming-api/lib/tasks/streaming.rake), which needs to be run as a daemon, the [Salesforce subscriber](https://github.com/openstax/accounts/blob/streaming-api/app/services/salesforce_subscriber.rb), and a [contact parser](https://github.com/openstax/accounts/blob/streaming-api/app/services/contact_parser.rb), which gets information from salesforce and inputs it to the user record. 

Only Id, Name, and Faculty Status are being monitored for changes. More items can be added to the [query](https://github.com/openstax/accounts/blob/streaming-api/app/services/salesforce_subscriber.rb#L24) to monitor more fields for changes. Then be sure to update the [contact sanitizer](https://github.com/openstax/accounts/blob/streaming-api/app/services/contact_parser.rb#L43) to pull the fields in.

To start the stream watcher, run `rake streaming:contact_stream`.