# sql-assignment2

Non-optimized Query analysis: 

1. Execution Time: 10358.162 ms
2. Planning Time: 0.537 ms
3. Seq Scan on users u  (cost=0.00..155.40 rows=7140 width=68) (actual time=0.021..1.679 rows=10000.00 loops=1)
   Seq Scan on orders  (cost=0.00..310.65 rows=20165 width=8) (actual time=0.018..1.921 rows=20000.00 loops=1)
   Seq Scan on products products_1  (cost=0.00..132.28 rows=23 width=4) (actual time=0.017..1.529 rows=3277.00 loops=1)
   SubPlan 1: Seq Scan on orders o2  (cost=0.00..361.06 rows=101 width=8) (actual time=0.593..1.911 rows=2.70 loops=4842)
4. Total Cost: Limit  (cost=49571.79..49571.80 rows=5 width=72) (actual time=10357.900..10357.907 rows=5.00 loops=1)

On screenshots -> "\screenshots\badQuery1.png", "\screenshots\badQuery2.png"

Optimized Query analysis:

1. Execution Time: 12.873 ms
2. Planning Time: 23.604 ms
3. Seq Scan on users u  (cost=0.00..155.40 rows=7140 width=68) (actual time=0.019..0.666 rows=10000.00 loops=1)
   Subquery Scan on so  (cost=441.07..443.82 rows=100 width=12) (actual time=6.913..9.180 rows=4739.00 loops=1)
   Seq Scan on orders o  (cost=0.00..309.00 rows=20000 width=12) (actual time=0.009..1.242 rows=20000.00 loops=1)
   Bitmap Heap Scan on products p  (cost=4.67..75.61 rows=50 width=4) (actual time=0.256..0.768 rows=3249.00 loops=1)
   Bitmap Index Scan on idx_products_category  (cost=0.00..4.66 rows=50 width=0) (actual time=0.232..0.232 rows=3249.00 loops=1)
4. Total Cost: Limit  (cost=620.89..620.90 rows=5 width=72) (actual time=12.703..12.707 rows=5.00 loops=1)

On screenshots -> "\screenshots\goodQuery1.png", "\screenshots\goodQuery2.png"

Comparison: 
1. The execution time of bad query was 10.36 sec, insted the execution plan of good query is 12.9 milisec (if we calculate, the difference will be nearly 800 times)
2. The total cost of bad query was 49571, instead th total cost of good query is 621 (if we calculate, the difference will be nearlyy 80 times)

Bad query was contained subqueries what leaded to loops and respectively slow execution(loops=4842), also there are redundant scans of tables(orders, products).
Good query conatains CTE, what declines repeated iterations, also using of indexes allows us to scan only the data we need(category shoes).

Additional Task:
If we set seq scan to off, we see that indexes will work correctly when planner settings are disabled to sort through the data 
(Seq Scan on orders o  (cost=0.00..310.65 rows=20165 width=12) (actual time=0.017..1.402 rows=20000.00 loops=1)
 Disabled: true)

On screenshots -> "\screenshots\enableSeqScanReset1.png",  "\screenshots\enableSeqScanRese2.png", "\screenshots\enableSeqScanOff1.png",  "\screenshots\enableSeqScanOff2.png"