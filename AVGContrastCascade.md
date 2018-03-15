# AVGContrastCascade

Generates image consequently reduce the next's intensive in a chunk

## Path

[ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/AVGContrastCascade.cs](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/IBALib/BlendingAlgorithms/AVGContrastCascade.cs)

## Essential code

```
public override Color Calculate(IEnumerable<Color> colors)
{
    var a = colors.ElementAt(0);
    var b = colors.ElementAt(1);
    var r = 0.5f + ((a.R + b.R / 2f) - 0.5f) * 2f;    //inner division is not a bug, but the feature ^_^
    if (r < 0) r = 0;
    else if (r > 1f) r = 1f;
    var g = 0.5f + ((a.G + b.G / 2f) - 0.5f) * 2f;
    if (g < 0) g = 0;
    else if (g > 1f) g = 1f;
    var _b = 0.5f + ((a.B + b.B / 2f) - 0.5f) * 2f;
    if (_b < 0) _b = 0;
    else if (_b > 1f) _b = 1f;
    return new Color(r, g, _b, 1f);
}
```
this algo handles image's color's each time by pairs and on each step reduce intencity of the second image twice. so it's call should looks like
```
_a_,_b_
       ->
         _b_,_c_
                ->
                  _c_,_d_  
```
## Examples

the results of handling 3 source images

![0b3e105a-cfcd-4caa-8914-758ec5c51ccb](https://user-images.githubusercontent.com/22812032/37490035-8ce0dd52-28aa-11e8-83af-115c88e60078.jpg)

***

![367dd254-7fba-4ee6-b40a-e00e22a1b816](https://user-images.githubusercontent.com/22812032/37490037-8d132a00-28aa-11e8-8e34-fe1d8d3d1f2c.jpg)

***

![a00aeadf-0ddd-45ba-a796-7761fb162f89](https://user-images.githubusercontent.com/22812032/37490039-8d391da0-28aa-11e8-9bfd-15ac9335039e.jpg)
