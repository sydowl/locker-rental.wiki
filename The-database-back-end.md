### Here is the schema for each set of lockers:

mysql> desc combo_lockers_ll1;
<pre>
+--------------+--------------+------+-----+---------+-------+
| Field        | Type         | Null | Key | Default | Extra |
+--------------+--------------+------+-----+---------+-------+
| user_id      | varchar(20)  | YES  |     | NULL    |       |
| reserve_date | date         | YES  |     | NULL    |       |
| locker_order | int(11)      | YES  |     | NULL    |       |
| full_name    | varchar(64)  | YES  |     | NULL    |       |
| notes        | varchar(128) | YES  |     | NULL    |       |
| combo        | varchar(10)  | YES  |     | NULL    |       |
| payment      | decimal(4,2) | YES  |     | NULL    |       |
+--------------+--------------+------+-----+---------+-------+
</pre>

The fields are mostly self-explanatory. The field "locker-order" is the number on the locker and used to render the layout of the locker images so they reflect the arrangement of the physical lockers. 