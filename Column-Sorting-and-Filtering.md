One of the smaller, but key features of KoGrid is its filtering and sorting abilities. KoGrid uses quite a bit of logic to correctly determine how to sort and filter your data. 

Think about how difficult it would be to sort Dates and _strings that represent dates_... KoGrid does this all nicely for you!

Some have asked about the filtering logic that KoGrid uses. Currently (as of updates on 12/07/2012) KoGrid uses the following:

1. "Contains" logic 
    * if you type "S", the column will filter down to only items that contain an "S" in the row entity.
2. Column Logic
    * if you type "Column Name : SearchValue" it will filter down the results where the column contains the search string.