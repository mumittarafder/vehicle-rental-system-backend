![alt text](Vehicle_Rental_System_Backend.png)


## Query 1: JOIN.   
<b>Requirement:</b> Retrieve booking information along with Customer name and Vehicle name.


``` sql
SELECT bookings.booking_id, users.user_name AS customer_name, vehicles.name AS vehicle_name, bookings.start_date, bookings.end_date, bookings.status 
FROM bookings 
   JOIN users ON bookings.user_id = users.user_id 
   JOIN vehicles ON bookings.vehicle_id = vehicles.vehicle_id;
```

## Explanation

Here on the above query I am selecting all the booking information from bookings table then joining bookings table with users and vehicles so that I can get access to the information of customer name from users table and vehicle name from vehicles table. 

Booking is the junction table here which connecting both users and vehicles table where for the first join booking with users table I am joining them based on where user id in the booking table (foreign key) = user id on the users table (primary key).  This many to one relation which goes from booking ----> users.

For the second join which is users with vehicle I joined them based on where vehicle id on booking table (foreign key) = vehicle id on vehicle table(primary key). this one many to one relation which goes from booking ----> vehicles.


## Query 2: EXISTS
  
<b>Requirement:</b> Find all vehicles that have never been booked.


```sql
select * from vehicles where not exists (select 1 from bookings where vehicles.vehicle_id = bookings.vehicle_id);
```

## Explanation

I am selecting all from vehicle table where vehicle id from vehicles table doesn't exists using exists keyword to match it with the  vehicle id from bookings table so that I can get the vehicles which never been booked.


## Query 3: WHERE


<b>Requirement:</b> Retrieve all available vehicles of a specific type (e.g. cars).


```sql
select * from vehicles where vehicles.type = 'car' and vehicles.status = 'available';
```

## Explanation

Here I am selecting all from vehicles table and setting the condition by using where keyword to type = car and status = available so that I can get only the type of vehicle which is a "car" and also it is "available".


## Query 4: GROUP BY and HAVING


<b>Requirement:</b> Requirement: Find the total number of bookings for each vehicle and display only those vehicles that have more than 2 bookings.



```sql
select vehicles.name as vehicle_name, count(*) as total_bookings 
from vehicles 
  join bookings on vehicles.vehicle_id = bookings.vehicle_id 
  group by vehicle_name having (count(*) > 2) ;

```

By performing inner join between vehicles and booking table on the condition of vehicles table's vehicle id = bookings table's vehicle id to get all the vehicle information  only  which vehicle's had been booked before.

Then counting all rows in the join table of vehicles and booking combined using count(*) , grouping them by vehicle name to aggregate all the data under one vehicle and set the condition using having to get the vehicles which has more than 2 bookings using count all greater than 2.

