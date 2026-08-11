| Table       |  Rows | Columns 
| ----------- | ----- | -------
| customers   |   500 | id	first_name	last_name	address	zip_code	signup_date
| drivers     |    10 | id	first_name	vehicle_type	rating	total_deliveries	is_active
| orders      | 2,000 | id	customer_id	restaurant_id	driver_id	order_timestamp	items	item_count	subtotal	delivery_fee	tip	total	estimated_delivery_min	actual_delivery_min	status	cancellation_reason	rating
| restaurants |    20 | id	name	cuisine_type	avg_order_value	rating	is_active	address


basically, for each table, what rows and columns are present.

UPDATE:

orders got more 10 new columns - order_date
order_month
day_of_week
order_hour
delivery_delay_min
delivery_performance
long_delivery_flag
high_value_order_flag
calculated_total
total_difference