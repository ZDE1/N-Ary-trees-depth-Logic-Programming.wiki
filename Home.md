Welcome to "K-Ary tree depth_Logic-Programming" wiki!

Structure : [ Father node , [ List of Children ] ] :
each father "node" must have a list of children, if the father "node" has no children then the list of his children will be empty : [ ];

example : [ 1 , [ [2, []] , [ 3 , [ [31, [ [311,[]] , [312,[]] , [313,[]] ] ] , [32,[]] ] ] ] ] :
/*
| ?- profn([ 1 , [ [2, []] , [ 3 , [ [31, [ [311,[]] , [312,[]] , [313,[]] ] ] , [32,[]] ] ] ] ],X).
X = 4
*/
1 is the father of 2 and 3
2 has no children
3 is the father of 31 and 32
31 is the father of 311, 312 and 313
32 has no children
311, 312 and 313 have no children

Depth is 4

https://drive.google.com/open?id=0B5GnLn47gBIkUlJQNEN4TDdnSF9YTjBPdG11SkliNnpVUlhR