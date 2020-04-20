# Deploy Node JS on Mongo DB using MEAN Process

### Team Lab Detail

• Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE

• Claude Aloumon https://github.com/aloumon/CS5551-ASE

# REquirement

1. Sign up for MongoDB Atlas 

1. Cluster creation

1. Cluster Connection

1. Connection to application

1. Creating Collection

1. Database Creation

1. creation of the API using post/get/ method


# Step by Step



# Step 1

### Sign up for Mongo DB Atlas 

![image](https://user-images.githubusercontent.com/60244009/79711688-22db8480-828e-11ea-8e49-7de75bf0aa1e.png)

# Step 2

### Cluster creation

![image](https://user-images.githubusercontent.com/60244009/79712111-9631c600-828f-11ea-9c7c-4d5163f6d5de.png)


# Step 3

### Cluster Connection

![image](https://user-images.githubusercontent.com/60244009/79712249-f32d7c00-828f-11ea-9364-35d31d1ca213.png)


# Step 4

### Connection to application

![image](https://user-images.githubusercontent.com/60244009/79712719-4522d180-8291-11ea-9cf4-92e1b6a1f149.png)

In the angular app this coding is used to connect with the Mongodb cloud
```
var createError = require('http-errors');
var express = require('express');
var path = require('path');
var favicon = require('serve-favicon');
var logger = require('morgan');

var mongoose = require('mongoose');
mongoose.connect('mongodb+srv://siri:siri@cluster0-nbpjk.mongodb.net/asedatabase?retryWrites=true&w=majority')
  .then(() => console.log('connection successful'))
  .catch((err) => console.error(err));

var apiRouter = require('./routes/book');

var app = express();

app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({extended: false}));
app.use(express.static(path.join(__dirname, 'dist/mean-angular6')));
app.use('/books', express.static(path.join(__dirname, 'dist/mean-angular6')));
app.use('/book-details/:id', express.static(path.join(__dirname, 'dist/mean-angular6')));
app.use('/book-create', express.static(path.join(__dirname, 'dist/mean-angular6')));
app.use('/book-edit/:id', express.static(path.join(__dirname, 'dist/mean-angular6')));
app.use('/api', apiRouter);

// catch 404 and forward to error handler
app.use(function (req, res, next) {
  next(createError(404));
});

// error handler
app.use(function (err, req, res, next) {
  // set locals, only providing error in development
  res.locals.message = err.message;
  res.locals.error = req.app.get('env') === 'development' ? err : {};

  // render the error page
  res.status(err.status || 500);
  res.send(err.status);
});

module.exports = app;

```

# Step 5

Creating Collection
![image](https://user-images.githubusercontent.com/60244009/79713281-f7a76400-8292-11ea-95fb-44c8a74fe54c.png)


# Step 6

Database Creation
![image](https://user-images.githubusercontent.com/60244009/79713213-c6c72f00-8292-11ea-9e30-0950d23a3b0e.png)



# Step 7

### creation of the API 
### using post/get/ method
```
var express = require('express');
var router = express.Router();
var Book = require('../models/Book.js');

/* GET ALL BOOKS */
router.get('/', function (req, res, next) {
  Book.find(function (err, products) {
    if (err) return next(err);
    res.json(products);
  });
});

/* GET SINGLE BOOK BY ID */
router.get('/:id', function (req, res, next) {
  Book.findById(req.params.id, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});

/* SAVE BOOK */
router.post('/', function (req, res, next) {
  Book.create(req.body, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});

/* UPDATE BOOK */
router.put('/:id', function(req, res, next){
  Book.findByIdAndUpdate(req.params.id, req.body, function (err,post){
    if (err) return next(err);
    res.json(post);
  })
})
/* DELETE BOOK */
router.delete('/:id', function(req, res, next){
  Book.findByIdAndDelete(req.params.id, function (err,post){
    if (err) return next(err);
    res.json(post);
  })
})
module.exports = router;

```

# For Video, Please check the link below

[Click this link below](https://www.youtube.com/watch?v=e0xL-V50PGY&feature=youtu.be)

# For code and file, please check the link below

[click this link](https://github.com/aloumon/CS5551-ASE)

# Conclusion

  The difficulty encountered s the debugging of the API. However the connection with the MongoDB Database itself did not create major problem. 
 