After "decompiling" of Neets Progect designer file, you will get catalog structure similar to below

    | source_project.pdpr
    | --_system_code
       | GlobalFunction.pawn
       | GlobalVariables.pawn
       | Main.pawn
       | IPDataReceive.pawn

Code parts will be extracted to catalog `_system_code`, their names fit to their names in project.

The real amount of .pawn files depend on how many event handlers you have in your projects.
For example, for project shown below, except necessary parts (Main, Global Variables ...) we have also IP receive handler.

**Warning. Avoid to create in catalog `_system_code` files with free names - as during compiling they will be added to project files with those names and Project Designer will possibly be faulted.**
