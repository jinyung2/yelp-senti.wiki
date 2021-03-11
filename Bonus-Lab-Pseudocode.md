Job 1:
combine lineItem and product into a intermediary file that has salesId and total amount (product price * quantity)
ProductMapper
(1, "16, Bigtax, 63551.48") => ((16, 1), 63551.48) // key: (prodId, 2), value
// this one comes first because product -> price is a unique mapping, only one exists

LineItemMapper
(1, "15, 16, 16, 4") => ((16, 2), (16, 4)) // key: (prodId, 1), value: (salesId, quantity)
(X, "615, 616, 16, 7") => ((16, 2), (616, 7))
// this one comes second because there are multiple (salesId, quantity) for each productId

SalesIdTotalPartitioner/SalesIdTotalGroupingComparator

salesIdTotalReducer
// each reducer will receive 1 productId -> price and multiple productId -> (salesId, quantity)
// for each pair, context.write(storeId, salesId, total amount)

((16, 1), 63551.48)
((16, 2), (16, 4)) => (16, 4 * 63551.48)
((16, 2), (616, 7)) => (616, 7 * 63551.48)

write to int_job1

Job 2:
group all the same salesId and aggregate into a grand sum total
GrandTotalMapper
(1, "616, 3948202.33")
(2, "616, 22393920.11")

GrandTotalCombiner
Sum up things with same key

GrandTotalReducer
Same as Combiner
=> (616, 230498230482034.33)

write to int_job2

Job 3:
join sales table with the salesIdGrandTotal from int_job2 by salesId
SalesDateStoreMapper
(1, "1, 2018/08/10, 20:30:33, 2, 2") => ((1, 1), (2018/08, 2)) // (salesId, (date, storeId))
(2, "2, 2018/12/14, 11:28:09, 3, 3") => ((2, 1), (2018/12, 3))
// ...

SalesTotalMapper
(1, "1, 2304980.33") => ((1, 2), 2304980.33)
(2, "2, 293822.11") => ((2, 2), 293822.11)

SalesDateTotalPartitioner/SalesDateTotalGroupingComparator

SalesDateTotalReducer
((1, 1), (2018/08, 2))
((1, 2), 2304980.33) => (2, 2018/08, 2304980.33) // group into storeId, date, total

write to int_job3

Job 4: join store table with int_job3
join on storeId
StoreMapper
(1, "1, Osinski-Upton, 846 Odell Shores, East Anthony, 10628, MD, 808 807 2810") => ((1,1), "East Anthony, MD")
(2, "2, Bergstrom-Ziemann, 840 Orn Extensions, Mayerstad, 75779, MO, 645 045 1959") => ((2,1), "Mayerstad, MO")

StoreDateTotalMapper
(1, "2, 2018/08, 2304980.33") => ((2,2), "2018/08, 2304980.33")

StoreDateTotalPartitioner/StoreDateTotalGroupingComparator

StoreDateTotalReducer
((2,1), "Mayerstad, MO")
((2,2), "2018/08, 2304980.33") => ("2018/08", ("Mayerstad, MO", 2304980.33))

write to int_job4

Job 5: Top 10 stores, use Top N patterns to extract only the lines with top 10 highest entries
This part should be pretty straight forward, bring in the file, partition by date, make sure to do correct secondary sort
via correct usage of TreeMap