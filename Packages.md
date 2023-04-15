### Btx/QueryFilter/Trait.php
Now API parameters can be used with the REST API to filter, sort, and paginate results and to select fields and filtering relation up to 3 deep relationships. Additionally, specific parameters related to optional features can be used.
| Query | Required | Description | Example|
|--|--|--|--|
| _limit | true | limit data result | _limit: 10|
| _page | true | retrieve data page-n | _page: 1|
| _sort:[column]:[sort type] | optional | sorting data by column| _sort: id:desc or _sort: id:asc|
| [column]_is | optional | get data where column value is [value] |id_is: 5|
| [column]_contain | optional | get data where column value contain [value] |username_contain: admin|
| [column]_gte | optional | get data where column value greater than or equal with [value] |age_gte: 25|
| [column]_lte | optional | get data where column value less than or equal with [value] |age_lte: 25|
| [column]_gt | optional | get data where column value greater than [value] |age_gt: 25|
| [column]_lt | optional | get data where column value less than [value] |age_lt: 25|
| [column]_ne | optional | get data where column value not equal with [value] |gender_ne: male|
| [column]_between | optional | get data where column value between [values] |age_between: 20,30|
| [column]_null | optional | get data where column is null | address_null |
| [column]_notnull | optional | get data where column is not null | address_notnull |
| [column]_in | optional | get data where column value in [values] | age_in: 10,25,30|
| [column]_notin | optional | get data where column value not in [values] | age_in: 10,25,30|

