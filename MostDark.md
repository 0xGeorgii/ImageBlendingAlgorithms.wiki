# MostDark

Generates image with the selecting the darkest pixels

## Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostDark.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostDark.cs)

## Essential code

```
public override Color Calculate(IEnumerable<Color> colors)
{
    var a = colors.ElementAt(0);
    var b = colors.ElementAt(1);
    return (a.R + a.G + a.B) / 3f >= (b.R + b.G + b.B) / 3f ? b : a;
}
```

## Examples

the results of handling 3 source images

![465a1150-3a26-482c-95e1-57da80f50e65](https://user-images.githubusercontent.com/22812032/37680092-f1807c26-2c93-11e8-8696-e47123e5070d.jpg)

***

![9530e634-94df-4e21-8af4-8696999978e9](https://user-images.githubusercontent.com/22812032/37680094-f1e60c08-2c93-11e8-8f93-7437614e36a3.jpg)

***

![e875ad1c-91b6-4219-a141-69657c7b6edf](https://user-images.githubusercontent.com/22812032/37680095-f21ae0cc-2c93-11e8-91ff-73a90c5c932b.jpg)
