1. Add simple redirect route as following

   ```scala
   get("/redirect") {
     redirect("http://google.com")
   }
   ```

1. Access `http://localhost:8080/products/redirect` it will redirect to google.com
1. Then modify the route as following

   ```scala
   get("/redirect") {
     halt(400, "Not allow to redirect")
     redirect("http://google.com")
   }
   ```

1. Access `http://localhost:8080/products/redirect` again, it will show message "Not allow to redirect" instead