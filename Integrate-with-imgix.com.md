# Integrate with imgix.com

Now that you've architected [your Rails app to use attache](https://attache-demo.herokuapp.com/) to manage file uploads, we can easily swap in other solutions for serving responsive images.

### Add imgix gem to your Gemfile

```
gem 'imgix'
```

and execute `bundle install`

### Add imgix adaptor

Create a file called `config/initializers/imgix.rb` with the following content

``` ruby
if ENV['IMGIX_HOST'] && ENV['IMGIX_TOKEN']
  Attache::API::V1.class_eval do
    IMGIX_CLIENT = Imgix::Client.new(host: ENV.fetch('IMGIX_HOST'), token: ENV.fetch('IMGIX_TOKEN'), secure: true)

    def attache_url_for(path, imgix_options)
      IMGIX_CLIENT.path(path).to_url(imgix_options)
    end
  end
end
```

Set your `IMGIX_HOST` and `IMGIX_TOKEN` environment variables with the API key obtained from your imgix account https://webapp.imgix.com/account

### Almost there

Your app continues to upload files to s3 via attache, but viewing those images are probably coded like this

``` ruby
image_tag @user.avatar_url('100x100#')
```

But since imgix does not understand the imagemagick geometry syntax, we'll have to provide the custom parameters as per [their documentation](https://www.imgix.com/docs/reference/size)

``` ruby
image_tag @user.avatar_url(fit: 'crop', w: 100, h: 100)
```


