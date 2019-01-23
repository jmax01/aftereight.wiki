Breaking Out of The Expression Switch Bikeshed

## Introducing "..{}" or the double doink operator

* ..{} operator works on any type of instance. The type does drive what is allowable in the {}.

* ?. 
Result r = myPrimativeBoolean..{ 
case true -> whenTrue
case false -> whenFalse
}
Result r = myInt..{ 
case 1 -> "it was exactly 1" 
case >1 -> "it was greater than 1"

}


