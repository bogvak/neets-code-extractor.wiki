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

It's important not to remove those service lines `//|+|` and `//|-|`, because script uses them as 'border' for included pieces of code.

During extracting, script is looking for those line and remove previously included external code.
It was designed for those cases where you continue to work with external libraries independently of main projects file and want to update external pieces of code.

If you want to avoid removing included external code - just add `-nrinc` directive ('not remove included') to command line.

During "compiling", script also will try to remove previously included external code - if it's not desirable you also can use `-nrinc` directive in command line.
