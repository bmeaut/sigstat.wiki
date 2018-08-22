* Custom Feature definitions  
```C#
public static class MyFeatures
{
      //Define the features of your signature model
      public static FeatureDescriptor<bool[,]> Binarized = FeatureDescriptor<bool[,]>.Descriptor("Binarized");
      public static FeatureDescriptor<bool[,]> Skeleton = FeatureDescriptor<bool[,]>.Descriptor("Skeleton");
      public static FeatureDescriptor<List<double>> Tangent = FeatureDescriptor<List<double>>.Descriptor("Tangent");
}
```

* Custom Signature definition
```C#
class MySignature : Signature
{
      public bool[,] Binarized { 
            get { return GetFeature(MyFeatures.Binarized); } 
            set { SetFeature(MyFeatures.Binarized, value); }
      }
      public bool[,] Skeleton { 
            get { return GetFeature(MyFeatures.Skeleton); } 
            set { SetFeature(MyFeatures.Skeleton, value); }
      }
      public List<double> Tangent { 
            get { return GetFeature(MyFeatures.Tangent); } 
            set { SetFeature(MyFeatures.Tangent, value); }
      }
}
```

* Signature creation and editing
```C#
      MySignature sig = new MySignature() { ID = "Demo", Origin = Origin.Genuine };
      sig.Tangent = new List<double>() { 0, 0, 0 };
```

* Signature from/to image
```C#
      Signature s1 = new Signature();
      ImageLoader.LoadSignature(s1, @"Databases\Offline\Images\U1S1.png");
      //Transform here...
      ImageSaver.Save(s1,  @"GeneratedImage.png");
```

* Load from database
```C#
      Svc2004Loader loader = new Svc2004Loader(@"Databases\Online\SVC2004\Task2.zip", true);
      var signers = new List<Signer>(loader.EnumerateSigners(p=>p=="01"));//Load the first signer only
      Signature questioned1 = signers[0].Signatures[0];
```

* Pipeline usage
```C#
      var pipeline1 = new SequentialTransformPipeline
      {
          new ParallelTransformPipeline
          {
              new Normalize().Input(Features.X),
              new Normalize().Input(Features.Y)
          },
          new RealisticImageGenerator(1280, 720)
      };
      pipeline1.Transform(signature1);
```

* Advanced Pipeline usage: Markers and IO rewiring
```C#
      var timer1 = FeatureDescriptor<DateTime>.Descriptor("Timer1");
      var pipeline2 = new SequentialTransformPipeline
      {
          new TimeMarkerStart().Output(timer1),
          new RealisticImageGenerator(1280, 720),
          new TimeMarkerStop().Output(timer1),
          new LogMarker(LogLevel.Info).Input(timer1),//Log the time it took to generate the image.
      };
      pipeline2.Transform(signature1);
```

* Custom transform from building blocks
```C#
public class MyTransform : SequentialTransformPipeline
{
      public MyTransform(int param1)
      {
            Items = new List<ITransformation>()
            {
                new CentroidExtraction
                {
                    Features.X,
                    Features.Y
                },
                new Multiply(-1.0),
                new Translate(MyFeatures.Centroid).Input(Features.X, Features.Y)
            };
            this.Output(Features.X, Features.Y);//set default output
      }
}
```

* Custom transform from scratch
```C#
public class MyTransform : PipelineBase, ITransformation
{
      public MyTransform()
      {
            this.Output(Features.X);//set default output
      }

      public void Transform(Signature signature)
      {
            List<double> values = signature.GetFeature<List<double>>(InputFeatures[0]);
            //transform values here...
            Progress = 50;//track progress meanwhile
            //...
            Log(LogLevel.Debug, $"Transformed values: {values}");
            signature.SetFeature(OutputFeatures[0], values);
            Progress = 100;
      }
}
```

* Logging and Progress tracking
```C#
      Logger debugLogger = new Logger(
          LogLevel.Debug,
          new FileStream($@"DemoLog_{DateTime.Now.ToString("yyyyMMddHHmmssfff")}.log", FileMode.Create));

      pipeline1.Logger = debugLogger;
      pipeline1.ProgressChanged += (o,p) => Console.Title = $"Progress: {p}%";
```

* Verifier usage
```C#
      var verifier = new Verifier()
      {
            Logger = debugLogger,
            TransformPipeline = pipeline1,
            ClassifierPipeline = new DTWClassifier()
            {
                  MyFeatures.Tangent
            }
      }
      verifier.ProgressChanged += ProgressAction;
      verifier.Train(referenceSignatures);
      bool isGenuine = verifier.Test(signature1);
```

* Benchmarking
```C#
      var benchmark = new VerifierBenchmark()
      {
            Loader = new Svc2004Loader(@"Databases\Online\SVC2004\Task2.zip", true),
            Verifier = Verifier.BasicVerifier,
            Sampler = Sampler.BasicSampler,
            Logger = debugLogger,
      };
      benchmark.ProgressChanged += ProgressBenchmarkAction;
      benchmark.Verifier.ProgressChanged += ProgressVerifierAction;//this is not set automatically
      var result = benchmark.ExecuteParallel();
      debugLogger.Stop();
      Console.WriteLine($"AER: {result.FinalResult.Aer}");
```

* See more examples in the Sample project.