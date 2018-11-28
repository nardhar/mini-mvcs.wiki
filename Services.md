Create a ```services``` folder and create a your services file like this:

```javascript
// services/blog.service.js
module.exports = (services, models) => {
  const blogService = {};

  blogService.create = (params) => {
    return models.Blog.create(params);
  };

  // add as many methods as you want

  return blogService;
};
```

They should always end with ```.service.js``` (unless configured otherwise), be lowercase named and separated with dash (-), e.g.: ```blog-tag.service.js``` (this will create a blogTag service)

In order to use some service inside another one you do not need to import it, just use the services variable like this:

```javascript
// services/blog.service.js
module.exports = (services, models) => {
  const blogService = {};

  blogService.create = (params) => {
    // ...
  };

  blogService.createBlogAndTag = (params) => {
    // this line could also be services.blog.create(params.blog)
    return blogService.create(params.blog)
    .then((blog) => {
      // here we use the tag.service.js file
      return services.tag.create(params.tag);
    });
  };

  return blogService;
};
```