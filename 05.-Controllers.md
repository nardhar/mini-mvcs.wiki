Create a ```controllers``` folder and create a your controllers file like this:

```javascript
// controllers/blog.controller.js
module.exports = (router, services) => {
  router.post('/blog', (req, res, next) => {
    return services.blog.create(req.body)
    .then((blog) => {
      res.status(201).json(blog);
    })
    .catch(next);
  });
};
```

They should always end with ```.controller.js``` (unless configured otherwise).

## Transactional controllers

In order to create a transactional controller you can wrap your service calls with ```miniMvcs.withTransaction``` method like this:

```javascript
// controllers/blog.controller.js
const { withTransaction } = require('miniMvcs');

module.exports = (router, services) => {
  router.post('/blog', (req, res, next) => {
    return withTransaction(() => {
      return services.blog.create(req.body);
    })
    .then((blog) => {
      res.status(201).json(blog);
    })
    .catch(next);
  });
};
```

## CRUD controller

And again I found that all the functionality in the majority of the controllers could be reused, so I created a CRUD Controller (that depends on the structure proposed in CRUD Service) in order to minimize my code:

```javascript
// controllers/blog.controller.js
const { crudController } = require('mini-mvcs');

module.exports = (router, services) => {
  crudController('blog', router, services.blog);
};
```

And of course you can tell it to use only some endpoints and add other ones:

```javascript
// controllers/blog.controller.js
const { crudController } = require('mini-mvcs');

module.exports = (router, services) => {
  // only include GET /blog, POST /blog and GET /blog/:id
  // and wrap the last with the withTransaction function
  crudController('blog', router, services.blog, [
    'index',
    { method: 'post' }, // post, put and delete are transactional by default
    { method: 'get', transactional: true },
  ]);

  // adding /my_blog/:code endpoint
  router.get('/my_blog/:code', (req, res, next) => {
    return services.blog.readByCode(req.params.code)
    .then((blog) => {
      res.status(200).json(blog);
    })
    .catch(next);
  });
};
```