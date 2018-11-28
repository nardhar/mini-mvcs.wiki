Create a ```models``` folder and create your sequelize model files as usual, e.g.:

```javascript
// models/blog.js
module.exports = (sequelize, DataTypes) => {
  const Blog = sequelize.define('Blog', {
    author: DataTypes.STRING(255),
    name: DataTypes.STRING(255),
    description: DataTypes.STRING(255),
  }, {
    tableName: 'blog',
  });

  Blog.associate = (models) => {
    models.Blog.hasMany(models.Post, {
      as: 'posts',
      foreignKey: 'id_blog',
    });
  };

  return Blog;
};
```