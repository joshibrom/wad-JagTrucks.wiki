## Student / Other User Flow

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

## Truck Owner Flow
```mermaid
flowchart TD
    a([Truck Owner Accesses JagTrucks Site])
    b_login[Owner Attempts to Login]
    b_succ{Owner Logged In?}
    b_no[Display Error Message]
    b_create[Owner Creates Account]
    b_create_succ{Was Account Created?}
    b_no2[Display Error Message]
    b_final(Owner is Now Logged In)
    b_pending[Owner's Account Marked as Pending]
    c{Is Account Valid?}
    c_fail{Pending or Invalid?}
    c_invalid["#quot;Account Invalid#quot; Displayed to Owner"]
    c_pending["#quot;Account Pending#quot; Displayed to Owner"]
    d[Owner Dashboard Displayed to Owner so They Can View Their Trucks]


    a-->b_login
    b_login-->b_succ
    b_succ-- No --->b_no
    b_no-->b_succ
    b_succ-- Yes -->b_final
    a-->b_create
    b_create-->b_create_succ
    b_create_succ--No -->b_no2
    b_no2-->b_create_succ
    b_create_succ-- Yes --->b_pending
    b_pending-->b_final
    
    b_final-->c
    c-- No -->c_fail
    c_fail-- Account is invalid -->c_invalid
    c_fail-- Account in pending -->c_pending
    c-- Yes ---->d
```