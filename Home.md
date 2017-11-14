Welcome to the misc-wiki wiki!

Function Testing
======

for every parameter:
* can this parameter be null?
    - what happens if this parameter is null?
     what _should_ happen?
* must it agree/correspond with any other parameters?
    * less/greater than another parameter
* for primitives:
    - what are the constraints on this parameter?
    - eg:-
        * must only be positive/negative/nonzero
        * maximum/minimum value
*for the output:
    - does this function return anything? 
        - if so, can it return null?
* what are the acceptable failure conditions (when is it correct to throw an Exception)?