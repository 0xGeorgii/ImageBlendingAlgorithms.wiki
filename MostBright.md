# MostBright

Generates image with the selecting the most bright pixels

### Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostBright.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/MostBright.cs)

### Essential code

```
public override Color Calculate(IEnumerable<Color> colors )
{
    var a = colors.ElementAt(0);
    var b = colors.ElementAt(1);
    return (a.R + a.G + a.B) / 3f >= (b.R + b.G + b.B) / 3 ? a : b;
}
```

### Examples

the results of handling 3 source images

![d9b3a3fb-2fea-4f04-845b-2d781b1796a9](https://user-images.githubusercontent.com/22812032/37491265-4b242bcc-28ae-11e8-9dc5-89f36e8f69d2.jpg)

***

![2a7b508b-8125-49eb-9b26-d866162ace40](https://user-images.githubusercontent.com/22812032/37491266-4b4c2a00-28ae-11e8-83d1-f87b7671b6dd.jpg)

***

![a6bc1c17-5030-4e31-9721-af4fd9b4c692](https://user-images.githubusercontent.com/22812032/37491268-4b6b682a-28ae-11e8-8d0c-9c4dd5f40f2f.jpg)
