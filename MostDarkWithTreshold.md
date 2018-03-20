# MostDarkWithTreshold

Generates image with the selecting the darkest pixels with the thresholding

## Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostDarkWithTreshold.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostDarkWithTreshold.cs)

## Essential code

```
public override Color Calculate(IEnumerable<Color> colors)
{
    var a = colors.ElementAt(0);
    var b = colors.ElementAt(1);
    var c = (a.R + a.G + a.B) / 3f <= (b.R + b.G + b.B) / 3f ? a : b;

    var r = 0.5f + (c.R - 0.5f) * 2f;
    if (r < 0) r = 0;
    if (r > _threshold)
    {
        r += 0.25f;
        if (r > 1f) r = 1f;
        if (r < 0) r = 0;
    }

    var g = 0.5f + (c.G - 0.5f) * 2f;
    if (g < 0) g = 0;
    if (g > _threshold)
    {
        g += 0.25f;
        if (g > 1f) g = 1f;
        if (g < 0) g = 0;
    }

    var _b = 0.5f + (c.B - 0.5f) * 2f;
    if (_b < 0) _b = 0;
    if (!(_b > _threshold)) return new Color(r, g, _b, 1f);
    _b += 0.25f;
    if (_b > 1f) _b = 1f;
    if (_b < 0) _b = 0;

    return new Color(r, g, _b, 1f);
}
```

## Examples

the results of handling 3 source images

![b376453a-ede4-4395-9215-033d6f05811b](https://user-images.githubusercontent.com/22812032/37680550-4d9a63c2-2c95-11e8-9381-0186a2a44c92.jpg)

***

![aa9bbb4b-2650-4bf6-889a-adf2643c37af](https://user-images.githubusercontent.com/22812032/37680554-4e0d7682-2c95-11e8-8037-3545e45ead3c.jpg)

***

![fe723811-d5af-4181-a138-7bab83eff739](https://user-images.githubusercontent.com/22812032/37680555-4e4d6f44-2c95-11e8-9318-333538eb1a75.jpg)
