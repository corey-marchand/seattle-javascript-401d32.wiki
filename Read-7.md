Application-level middleware 

``` 
var app = express()

app.use(function (req, res, next) {
  console.log('Time:', Date.now())
  next()
})
```