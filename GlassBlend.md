# GlassBlend

Simply combines all images colours components with the equal proportion.

## Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/GlassBlend.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/GlassBlend.cs)

## Essential code

```
public override Color Calculate(IEnumerable<Color> colors)
{
    var divider = 1.0f / _imagesCount;
    float 
        sumR = colors.Sum(c=>c.R),
        sumG = colors.Sum(c=>c.G),
        sumB = colors.Sum(c=>c.B);
    return new Color(sumR * divider, sumG * divider, sumB * divider, _alpha);
}
```

## Examples

the results of handling 3 source images

![3f2df696-f9f7-4136-af01-63c67d9bcb52](https://user-images.githubusercontent.com/22812032/37490833-eae48fb4-28ac-11e8-9f90-d3808c0ad237.jpg)

***

![73d3a45f-e094-4a63-afed-7601f50ea47d](https://user-images.githubusercontent.com/22812032/37490835-eb096a82-28ac-11e8-82f7-2e4898698338.jpg)

***

![27594251-41b5-4da5-bbe2-06e587c12ef5](https://user-images.githubusercontent.com/22812032/37490836-eb2c7c2a-28ac-11e8-9494-00ff36ff5b4b.jpg)

