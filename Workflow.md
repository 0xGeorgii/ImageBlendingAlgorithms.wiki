# Workflow

Image processing performs via [ImageProcessor](https://github.com/GeorgePlotnikov/ImageBlendingAlgorithms/blob/master/ImageBlendingAlgorithms/Processing/ImageProcessing/ImageProcessor.cs) which is actually the state machine with following statuses:

```
private enum STATE
{
    CREATED,
    MODIFIED,
    IN_PROGRESS,
    COMPLETED
}
```
after processor was kicked off it's impossible to modify it.

Before the run, you should prepare the processor by adding commands you want to perform. Now there are two types of commands: `ApplyAlgorithmCommand` and `ScaleImageCommand`. Both implement `IImageProcessorCommand`. Processor generalized with `T` - as a type describes pixel colour (RGB).

## Example

```
var proc = new ImageProcessor<Rgba32>();
proc.AddCommand(new ApplyAlgorithmCommand(AlgorithmFactory.Instance.GetRandomBlendingAlgorithm()));
var resHeight = uint.Parse(_resHeightTB.Text ?? "0");
var resWidth = uint.Parse(_resWidthTB.Text ?? "0");

if(resHeight != uHeigth || resWidth != uWidth)
    proc.AddCommand(new ScaleImageCommand(AlgorithmFactory.Instance.ScalingAlgorithmsDictionary[AlgorithmFactory.ALGORITHM.NearestNeighborDownscale], (int)resWidth, (int)resHeight, typeof(Image<>)));
proc.AddImage(tasks.Select(t => new ImageWrapper<Rgba32>(t.Result)));

proc.Process();
```

## Notes

- The processor performs commands consequently
- The processor instance cannot be reused