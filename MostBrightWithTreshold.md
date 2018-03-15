# MostBrightWithTreshold

Generates image with the selecting the most bright pixels with the thresholding

## Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostBrightWithTreshold.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostBrightWithTreshold.cs)

## Essential code

```
public override Color Calculate(IEnumerable<Color> colors)
{
    var a = colors.ElementAt(0);
    var b = colors.ElementAt(1);
    Color c = (a.R + a.G + a.B) / 3f >= (b.R + b.G + b.B) / 3f ? a : b;

    var r = 0.5f + (c.R - 0.5f) * 2f;
    if (r < 0) r = 0;
    if (r > _threshold)
    {
        r -= 0.25f;
        if (r > 1f) r = 1f;
        if (r < 0) r = 0;
    }

    var g = 0.5f + (c.G - 0.5f) * 2f;
    if (g < 0) g = 0;
    if (g > _threshold)
    {
        g -= 0.25f;
        if (g > 1f) g = 1f;
        if (g < 0) g = 0;
    }

    var _b = 0.5f + (c.B - 0.5f) * 2f;
    if (_b < 0) _b = 0;
    if (_b > _threshold)
    {
        _b -= 0.25f;
        if (_b > 1f) _b = 1f;
        if (_b < 0) _b = 0;
    }

    return new Color(r, g, _b, 1f);
}
```

## Examples

the results of handling 3 source images

![5422bd7f-974f-4bb7-8406-ca3aae8399a0](https://user-images.githubusercontent.com/22812032/37491635-8ae929be-28af-11e8-9612-7e8d324ed913.jpg)

***

![15171bba-d1b6-4fb4-b88c-1267cc45ed91](https://user-images.githubusercontent.com/22812032/37491650-9aab4558-28af-11e8-945d-77f636c51be4.jpg)

***

![61d85b7e-107a-4f70-88da-0ea857b332f9](https://user-images.githubusercontent.com/22812032/37491753-e0d98a80-28af-11e8-969c-4045cd481a99.jpg)
