### Summary

- We use a plugin called [`model_settings`](https://github.com/bandsintown/model_settings) for storing arbitrary settings for Users, FacebookPages and other models.
- This is a forked version of a project called [has_easy](https://github.com/jwigal/has_easy). Our forked version:
  - Renames the model name and table name from HasEasyThing / 'has_easy_things' (seriously wtf?) to ModelSetting / 'model_settings'
  - Renames the method used to define these settings from 'has_easy' to 'model_settings'

#### Why use this at all?

- Allows us to easily add new settings to a model without having to run DB migrations.
- Provides the ability to define a default value for each setting. We don't need to store a setting in our database until it changes to a non-default value. (However if it switches to a non-default value, then back to the default, it will be stored in the database)
- Has a pretty decent interface for definition and usage of settings:

```
class User
  model_settings :some_settings do |some_settings|
    some_settings.define :an_individual_setting, default: '123'
  end
end

>> user = User.first
>> user.some_settings.an_individual_setting
=> '123'
>> user.some_settings.an_individual_setting = 'new value'
=> 'new value' 
# creates a ModelSetting with:
#   - model_type: 'User'
#   - model_id: user.id
#   - context: 'some_settings'
#   - name: 'an_individual_setting'
#   - value: 'new value'.to_yaml
```

#### Where is the code that defines these settings?

The `User` and `FacebookPage` model have by far the most complex settings which are defined in separate modules and then included into the respective model:

- [`User`](https://github.com/bandsintown/bandsintown/blob/master/app/models/user.rb#L11)
  - [`BIT::SharingSettings::User`](https://github.com/bandsintown/bandsintown/blob/master/lib/bit/sharing_settings/user.rb) - settings for posting things to external sites
  - [`BIT::NotificationSettings::User`](https://github.com/bandsintown/bandsintown/blob/master/lib/bit/notification_settings/user.rb) - settings for types of emails and mobile notifications the user wants to receive
  - [`BIT::Settings::User`](https://github.com/bandsintown/bandsintown/blob/master/lib/bit/settings/user.rb) - other random settings
- [`FacebookPage`](https://github.com/bandsintown/bandsintown/blob/master/app/models/facebook_page.rb#L14)
  - [`BIT::Facebook::ArtistAutoPromote`](https://github.com/bandsintown/bandsintown/blob/master/lib/bit/facebook/artist_auto_promote.rb) - settings for different posts (FB/Twitter/Tumblr) that we automatically schedule based on the lifecycle of an event (1 week before an event is happening, 1 day before an event is happening, when tickets go on sale, etc)
  - [`BIT::Facebook::ArtistSettings`](https://github.com/bandsintown/bandsintown/blob/master/lib/bit/facebook/artist_settings.rb) - Other random settings for things in the [[Bandsintown Manager Facebook App|Bandsintown-Manager-Facebook-App]]

Other models have much simpler settings and are declared directly in the models:
- [`FacebookAdmin`](https://github.com/bandsintown/bandsintown/blob/master/app/models/facebook_admin.rb#L53)
- [`Artist`](https://github.com/bandsintown/bandsintown/blob/master/app/models/artist.rb#L22)
- [`AppId`](https://github.com/bandsintown/bandsintown/blob/master/app/models/app_id.rb#L9)