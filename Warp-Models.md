What is this Warp I am referring to? Find it here: [https://github.com/dividedbyzeroco/warp-server](https://github.com/dividedbyzeroco/warp-server). Basically this are just POKOs to help parse results from Warp based APIs.

## Pointer
A Pointer is similar to something like a Foreign Key in concept. Having this model, will let you parse results that have Pointer (meaning access to a different field of a different table). ```className``` is defined depending on the requirement e.g. it could be user or location. ```attributes``` can be retrieved depending on the exposed part of the said API.

## Status
This model is a generic object parser to achieve the format for Warp API results.

```
// User could be a POJO / POKO
Status<User>
```