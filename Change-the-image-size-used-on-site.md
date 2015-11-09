Since resizing is on-the-fly, there is actually nothing to setup on the attache server: simply change to use the new size in your app. e.g. If your app was showing `100x100#`

``` ruby
=image_tag @user.avatar_url('100x100#')
```

and you want to change to use `128x128>` instead, then simply update your code and deploy

``` ruby
=image_tag @user.avatar_url('128x128>')
```

On seeing the first new request for `128x128>`, attache would generate a thumbnail and cache that response for speedy response on future requests.

## Production site

You might be concern that simply changing the image sizes would overwhelm the attache server - since the cache is suddenly cold for all content and attache may not be able to regenerate the new sizes in time for all the requests.

In such scenarios, then you should

1. Launch a new attache instance
2. Run an offline process to iterate through all affected images to request for all the used sizes (warm the cache)
3. Make changes to your app to use the new sizes and deploy, pointing to the new attache instance
4. Destroy old attache instance

e.g. using [attache_rails](https://github.com/choonkeat/attache-rails), set ATTACHE_URL to point to the new instance and run this with production data

``` ruby
require 'open-uri'

User.find_each do |user|
  ['128x128>', '600x>'].each do |size|
    open( user.avatar_url(new_size) ).tap(&:read)
  end
end
```

NOTES

- while the code above is simple, it unnecessarily reads the entire file using `open`; you may wish to read only a few bytes using [fastimage](https://github.com/sdsykes/fastimage) or [Net::HTTP](http://stackoverflow.com/questions/1120350/how-to-download-via-http-only-piece-of-big-file-with-ruby)
- you may choose to do this only for a subset of your data (e.g. do this for the most high traffic content, and leave the long tail to dynamically resize only when there are real requests for it)
- alternatively, you may also wish to consider using attache to manage your file uploads but outsourcing the on-the-fly resizing to [imgix](Integrate-with-imgix.com) then there is no need to worry about "warming the cache"


