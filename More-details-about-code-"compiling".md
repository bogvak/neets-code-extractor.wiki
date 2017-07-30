During code including (if you use `-inc`) script "Neets Code extractor" will process "include" instructions inside files located in `_system_code` catalog.

They look like below:   
`//|+|`**inc\lib.pawn**

When you open "compiled" project file in Neets Project Designer software you will see something like below.
```Pawn
//|+|inc\lib.pawn
new counter; //just for test
new counter2; //just for test
new counter5; //just for test
//|-|
```