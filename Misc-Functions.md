# This is a list of the current misc functions in the library.


### Why use them?
- Generally helpful in some situations.

## Math-Related Functions

### decomposeVec(Vector)
Decomposes a vector and returns a number, which is x,y,z all added together.

### decomposeVecAbs(Vector)
Decomposes a vector and returns a number, which is abs(x,y,z) all added together, Basically, if a number in the sum is negative, it will be converted to positive due to abs(), helpful for speedometers!.

### reflect(HitAngle:vector,HitNormal:vector)
Reflects the vector HitAngle against the normal HitNormal, extremely useful when working with raytracers/rangers