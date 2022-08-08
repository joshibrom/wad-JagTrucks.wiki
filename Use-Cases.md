## User

```mermaid
flowchart TD
    a([User Accesses JagTrucks Site])
    b_login[User Attempts to Login]
    b_succ{User Logged In?}
    b_no[Display Error Message]
    b_create[User Creates Account]
    b_create_succ{Was Account Created?}
    b_no2[Display Error Message]
    b_final(User is Now Logged In)
    c[User Views Listing of Food Trucks]
    d[User Views a Food Truck]
    e[User Adds Items to Cart]


    a-->b_login
    b_login-->b_succ
    b_succ-- No --->b_no
    b_no-->b_succ
    b_succ-- Yes -->b_final
    a-->b_create
    b_create-->b_create_succ
    b_create_succ--No -->b_no2
    b_no2-->b_create_succ
    b_create_succ-- Yes --->b_final

    a-->c
    b_final-->c
    c-->d
    d-->e
```