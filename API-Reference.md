# SigStat API Reference

<table>
<tbody>
<tr>
<td><a href="#simplerenderingtransformation">SimpleRenderingTransformation</a></td>
<td><a href="#dtw">Dtw</a></td>
</tr>
<tr>
<td><a href="#hscpthinningstep">HSCPThinningStep</a></td>
<td><a href="#onepixelthinningstep">OnePixelThinningStep</a></td>
</tr>
<tr>
<td><a href="#patternmatching3x3">PatternMatching3x3</a></td>
<td><a href="#featuredescriptor">FeatureDescriptor</a></td>
</tr>
<tr>
<td><a href="#featuredescriptor\`1">FeatureDescriptor\`1</a></td>
<td><a href="#features">Features</a></td>
</tr>
<tr>
<td><a href="#ilogger">ILogger</a></td>
<td><a href="#iprogress">IProgress</a></td>
</tr>
<tr>
<td><a href="#logentry">LogEntry</a></td>
<td><a href="#logger">Logger</a></td>
</tr>
<tr>
<td><a href="#loglevel">LogLevel</a></td>
<td><a href="#iclassification">IClassification</a></td>
</tr>
<tr>
<td><a href="#iclassificationmethods">IClassificationMethods</a></td>
<td><a href="#itransformation">ITransformation</a></td>
</tr>
<tr>
<td><a href="#itransformationmethods">ITransformationMethods</a></td>
<td><a href="#datasetloader">DataSetLoader</a></td>
</tr>
<tr>
<td><a href="#idatasetloader">IDataSetLoader</a></td>
<td><a href="#imageloader">ImageLoader</a></td>
</tr>
<tr>
<td><a href="#imagesaver">ImageSaver</a></td>
<td><a href="#svc2004">Svc2004</a></td>
</tr>
<tr>
<td><a href="#svc2004loader">Svc2004Loader</a></td>
<td><a href="#approximatelimit">ApproximateLimit</a></td>
</tr>
<tr>
<td><a href="#benchmarkresults">BenchmarkResults</a></td>
<td><a href="#result">Result</a></td>
</tr>
<tr>
<td><a href="#sampler">Sampler</a></td>
<td><a href="#verifier">Verifier</a></td>
</tr>
<tr>
<td><a href="#verifierbenchmark">VerifierBenchmark</a></td>
<td><a href="#origin">Origin</a></td>
</tr>
<tr>
<td><a href="#ipipelineio">IPipelineIO</a></td>
<td><a href="#paralleltransformpipeline">ParallelTransformPipeline</a></td>
</tr>
<tr>
<td><a href="#sequentialtransformpipeline">SequentialTransformPipeline</a></td>
<td><a href="#pipelinebase">PipelineBase</a></td>
</tr>
<tr>
<td><a href="#dtwclassifier">DTWClassifier</a></td>
<td><a href="#weightedclassifier">WeightedClassifier</a></td>
</tr>
<tr>
<td><a href="#logmarker">LogMarker</a></td>
<td><a href="#timemarkerstart">TimeMarkerStart</a></td>
</tr>
<tr>
<td><a href="#timemarkerstop">TimeMarkerStop</a></td>
<td><a href="#approximateonlinefeatures">ApproximateOnlineFeatures</a></td>
</tr>
<tr>
<td><a href="#binarization">Binarization</a></td>
<td><a href="#foregroundtype">ForegroundType</a></td>
</tr>
<tr>
<td><a href="#binaryrasterizer">BinaryRasterizer</a></td>
<td><a href="#componentextraction">ComponentExtraction</a></td>
</tr>
<tr>
<td><a href="#componentsorter">ComponentSorter</a></td>
<td><a href="#componentstofeatures">ComponentsToFeatures</a></td>
</tr>
<tr>
<td><a href="#endpointextraction">EndpointExtraction</a></td>
<td><a href="#hscpthinning">HSCPThinning</a></td>
</tr>
<tr>
<td><a href="#imagegenerator">ImageGenerator</a></td>
<td><a href="#onepixelthinning">OnePixelThinning</a></td>
</tr>
<tr>
<td><a href="#realisticimagegenerator">RealisticImageGenerator</a></td>
<td><a href="#trim">Trim</a></td>
</tr>
<tr>
<td><a href="#signature">Signature</a></td>
<td><a href="#signer">Signer</a></td>
</tr>
<tr>
<td><a href="#addconst">AddConst</a></td>
<td><a href="#addvector">AddVector</a></td>
</tr>
<tr>
<td><a href="#centroidextraction">CentroidExtraction</a></td>
<td><a href="#centroidtranslate">CentroidTranslate</a></td>
</tr>
<tr>
<td><a href="#extrema">Extrema</a></td>
<td><a href="#map">Map</a></td>
</tr>
<tr>
<td><a href="#multiply">Multiply</a></td>
<td><a href="#normalize">Normalize</a></td>
</tr>
<tr>
<td><a href="#tangentextraction">TangentExtraction</a></td>
<td><a href="#timereset">TimeReset</a></td>
</tr>
<tr>
<td><a href="#translate">Translate</a></td>
<td><a href="#vector">Vector</a></td>
</tr>
</tbody>
</table>

### Alairas.Common.BaseLineExtraction.GetComponentLowerEnvelopes(bmp)

Extracts lower envelope for each component

| Name | Description |
| ---- | ----------- |
| bmp | *SixLabors.ImageSharp.Image{SixLabors.ImageSharp.PixelFormats.Rgba32}*<br> |

#### Returns



### Alairas.Common.BaseLineExtraction.GetLineOfBestFit(points)

Megkeresi a megadott pontokra legjobban illeszkedő egyenest. Képes még ennek az egyenesnek különböző hibamértékeinek kiszámítására, azonban jelenleg ezzel nem foglalkozom, hiszen ebben a speciális esetben szinte biztosan elég jól illeszkedő egyenest kapunk eredményül. Az algorimus kimenete nem egy egyenes, hanem egy egy vektor, mely az egyenes egy szakasza. Felteszem, hogy a pontok X koordináta szerint rendezettek, így az első és utolsó pont X koordinátája közötti szakaszt adom vissza az egyenesből. Azaz: Paraméterként egy előzőleg megtalált komponenst kap, kimenete pedig az adott komponens alapvonala.

| Name | Description |
| ---- | ----------- |
| points | *System.Collections.Generic.List{System.Drawing.Point}*<br>A pontok, melyre az egyenest illeszteni szeretnénk. |

### Alairas.Common.BaseLineExtraction.RemoveOverlapingEnvelopes(envelopes)

Eltávolítja az egymás fölött lévő komponensek közül a felsőket, amennyiben az átfedés mértéke legalább 50%

| Name | Description |
| ---- | ----------- |
| envelopes | *System.Collections.Generic.List{System.Collections.Generic.List{System.Drawing.Point}}*<br> |

#### Remarks

Az eltávolított komponensek függhetnek a feldolgozás sorrendjétől, így több, egymást kölcsönösen átfedő komponens esetén előfordulhat, hogy hibás eredményt kapunk.


## SimpleRenderingTransformation

Renders an image of the signature based on the available online information (X,Y,Dpi)


## Dtw

Dynamic Time Warping algorithm

### Constructor

Initialize the DTW algorithm with the default Euclidean distance method.

### Constructor(distMethod)

Initialize the DTW algorithm with given distance method.

| Name | Description |
| ---- | ----------- |
| distMethod | *System.Func{System.Double[],System.Double[],System.Double}*<br>Accord.Math.Distance.* |

### Compute(System.Double[][],System.Double[][])

Generate shortest path between the two sequences.

#### Returns

Cost of the path.

### Distance(p1, p2)

Calculates distance between two points. Distance method can be set in ctor.

| Name | Description |
| ---- | ----------- |
| p1 | *System.Double[]*<br>Point 1 |
| p2 | *System.Double[]*<br>Point 2 |

#### Returns

Distance between p1 and p2

### ForwardPath

Gets the list of points representing the shortest path.


## HSCPThinningStep

HSCP thinning algorithm http://www.ppgia.pucpr.br/~facon/Afinamento/1987holt.pdf

### Neighbourhood(System.Boolean[0:,0:],System.Int32,System.Int32)

Gets neighbour pixels in order.

### ResultChanged

Gets whether the last <a href="#hscpthinningstep.scan(system.boolean[0:,0:])">HSCPThinningStep.Scan(System.Boolean[0:,0:])</a> call was effective.

### Scan(b)

Does one step of the thinning. Call it iteratively while ResultChanged.

| Name | Description |
| ---- | ----------- |
| b | *System.Boolean[0:*<br>Binary raster. |

#### Returns

Thinned binary raster.


## OnePixelThinningStep

One pixel thinning algorithm. Use this after <a href="#hscpthinningstep">HSCPThinningStep</a> to generate final skeleton.

### ResultChanged

Gets whether the last <a href="#onepixelthinningstep.scan(system.boolean[0:,0:])">OnePixelThinningStep.Scan(System.Boolean[0:,0:])</a> call was effective.

### Scan(binaryImage)

Does one step of the thinning. Call it iteratively while ResultChanged. Scans the input matrix and generates a 1-pixel thinned version.

| Name | Description |
| ---- | ----------- |
| binaryImage | *System.Boolean[0:*<br>Binary raster. |

#### Returns

Thinned binary raster.


## PatternMatching3x3

Binary 3x3 pattern matcher with rotating option.

### Constructor(pattern)

Initializes a new instance of the <a href="#patternmatching3x3">PatternMatching3x3</a> class with given pattern.

| Name | Description |
| ---- | ----------- |
| pattern | *System.Nullable{System.Boolean}[0:*<br>3x3 pattern. null: don't care. |

### Match(input)

Match the 3x3 input with the 3x3 pattern.

| Name | Description |
| ---- | ----------- |
| input | *System.Boolean[0:*<br> |

#### Returns

True if the pattern matches.

### Rotate(input)

Rotate a 3x3 pattern by 90d.

| Name | Description |
| ---- | ----------- |
| input | *System.Nullable{System.Boolean}[0:*<br> |

#### Returns



### RotMatch(input)

Match the 3x3 input with the 3x3 pattern from all 4 directions.

| Name | Description |
| ---- | ----------- |
| input | *System.Boolean[0:*<br> |

#### Returns

True if the pattern matches from at least one direction.

### SigStat.Common.ArrayExtension.ForEach\`\`1(array, action)

Performs a given action on all items of the array and returns the original array.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| array | *\`\`0[]*<br> |
| action | *System.Action{\`\`0}*<br> |

#### Returns




## FeatureDescriptor

Represents a feature with name and type.

### Constructor(name, key, featureType)

Initializes a new instance of the <a href="#featuredescriptor">FeatureDescriptor</a> class, and adds it to the static <a href="#featuredescriptor.descriptors">FeatureDescriptor.descriptors</a>. Therefore, the key parameter must be unique.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| key | *System.String*<br> |
| featureType | *System.Type*<br> |

### descriptors

The static dictionary of all descriptors.

### FeatureType

Gets or sets the type of the feature.

### GetDescriptor(key)

Gets the <a href="#featuredescriptor">FeatureDescriptor</a> specified by key. Throws error if key not found.

| Name | Description |
| ---- | ----------- |
| key | *System.String*<br> |

#### Returns



### IsCollection

Gets whether the type of the feature is List.

### Key

Gets or sets the key of the feature.

### Name

Gets or sets the name of the feature.


## FeatureDescriptor\`1

Represents a feature with the type T

#### Type Parameters

- T - Type of the feature.

### Descriptor(key)

Get the <a href="#featuredescriptor\`1">FeatureDescriptor\`1</a> of key. If the key is not used yet, create one. This is the preferred way.

| Name | Description |
| ---- | ----------- |
| key | *System.String*<br> |

#### Returns




## Features

Standard set of features.


## ILogger

Enables logging by exposing a <a href="#logger">Logger</a> property.

### Logger

Gets or sets the attached <a href="#logger">Logger</a> object used to log messages.


## IProgress

Enables progress tracking by expsoing the <a href="#iprogress.progress">IProgress.Progress</a> property and the <a href="#iprogress.progresschanged">IProgress.ProgressChanged</a> event.

### Progress

Gets the current progress in percentage.

### ProgressChanged

Invoked whenever the <a href="#iprogress.progress">IProgress.Progress</a> property is changed.


## LogEntry

Represents a single entry of the log, consisting of a timestamp, a level, a sender and the message.

### Constructor(System.DateTime,SigStat.Common.Helpers.LogLevel,System.Object,System.String)

### Level

Log level of the entry.

### Message

Main content of the entry.

### Sender

Reference of the object that created the entry.

### Timestamp

Exact date and time of the entry's creation.

### ToString

Format the contained data to string, divided by tab characters. Use this to display the entry in the console.

#### Returns

String result.


## Logger

A easy-to-use class to log pipeline messages, complete with filtering levels and multi-thread support.

#### Remarks


- 
- 


#### Example


```

            Logger l1 = new Logger(LogLevel.Info);
            Logger.Warn(this, "Training on non-genuine signature.");
            
```


### Constructor(filteringLevel, outputStream, outputAction)

Initializes a new instance of the <a href="#logger">Logger</a> class.

| Name | Description |
| ---- | ----------- |
| filteringLevel | *SigStat.Common.Helpers.LogLevel*<br>Entries above this level will be ignored. |
| outputStream | *System.IO.Stream*<br>A stream to write consumed entries to. For example a FileStream pointing to the log archives. |
| outputAction | *System.Action{SigStat.Common.Helpers.LogLevel,System.String}*<br>An action to perform when an entry is consumed. Use this for instant gui display of messages. |

### Constructor(filteringLevel)

Initializes a new instance of the <a href="#logger">Logger</a> class, and rewire the default Console IO.

| Name | Description |
| ---- | ----------- |
| filteringLevel | *SigStat.Common.Helpers.LogLevel*<br>Entries above this level will be ignored. |

### Debug(sender, message)

Enqueue a debug level log entry.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |

### EnqueueEntry(messageLevel, sender, message)

Enqueue a new log entry with specified level. The entry is filtered through <a href="#logger.filteringlevel">Logger.FilteringLevel</a>.

| Name | Description |
| ---- | ----------- |
| messageLevel | *SigStat.Common.Helpers.LogLevel*<br>Log level of the entry. |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |

### Entries

A list where Entries are stored if <a href="#logger.storeentries">Logger.StoreEntries</a> is enabled.

### Error(sender, message)

Enqueue an error level log entry.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |

### Fatal(sender, message)

Enqueue a fatal level log entry.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |

### FilteringLevel

Gets or sets the filtering level. Entries above this level will be ignored.

### Info(sender, message)

Enqueue an information level log entry.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |

### Stop

Stop accepting entries, flush the queue and stop the consuming thread.

### StoreEntries

Enable or disable the storing of log entries. This can come useful for filtering by certain type of entries.

### Warn(sender, message)

Enqueue a warning level log entry.

| Name | Description |
| ---- | ----------- |
| sender | *System.Object*<br>The object who sent the log. Usually provide [this]. |
| message | *System.String*<br>Main content of the log entry. |


## LogLevel

Represents the level of log. Lowest level: Off. Highest level: Debug.

### Debug

Represents a debug level log.

### Error

Represents an error level log.

### Fatal

Represents a fatal error level log.

### Info

Represents an information level log.

### Off

Completely turn off logging.

### Warn

Represents a warning level log.


## IClassification

Allows implementing a pipeline classifier item capable of logging, progress tracking and IO rewiring.

### Pair(signature1, signature2)

Executes the classification by pairing the parameters. This function gets called by the pipeline.

| Name | Description |
| ---- | ----------- |
| signature1 | *SigStat.Common.Signature*<br>The <a href="#signature">Signature</a> with a set of features to classify by. |
| signature2 | *SigStat.Common.Signature*<br>The <a href="#signature">Signature</a> with a set of features to classify by. |

#### Returns

Cost between the two signatures


## IClassificationMethods

Extension methods for <a href="#iclassification">IClassification</a> for convenient IO rewiring.

### Input(caller, inputFeatures)

Sets the InputFeatures in a convenient way.

| Name | Description |
| ---- | ----------- |
| caller | *SigStat.Common.IClassification*<br> |
| inputFeatures | *SigStat.Common.FeatureDescriptor[]*<br> |

#### Returns

The caller.

### Output(caller, outputFeatures)

Sets the OutputFeatures in a convenient way.

| Name | Description |
| ---- | ----------- |
| caller | *SigStat.Common.IClassification*<br> |
| outputFeatures | *SigStat.Common.FeatureDescriptor[]*<br> |

#### Returns

The caller.


## ITransformation

Allows implementing a pipeline transform item capable of logging, progress tracking and IO rewiring.

### Transform(signature)

Executes the transform on the signature parameter. This function gets called by the pipeline.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>The <a href="#signature">Signature</a> with a set of features to be transformed. |


## ITransformationMethods

Extension methods for <a href="#itransformation">ITransformation</a> for convenient IO rewiring.

### Input(caller, inputFeatures)

Sets the InputFeatures in a convenient way.

| Name | Description |
| ---- | ----------- |
| caller | *SigStat.Common.ITransformation*<br> |
| inputFeatures | *SigStat.Common.FeatureDescriptor[]*<br> |

#### Returns

The caller.

### Output(caller, outputFeatures)

Sets the OutputFeatures in a convenient way.

| Name | Description |
| ---- | ----------- |
| caller | *SigStat.Common.ITransformation*<br> |
| outputFeatures | *SigStat.Common.FeatureDescriptor[]*<br> |

#### Returns

The caller.


## DataSetLoader

Abstract loader class to inherit from. Implements ILogger.

### EnumerateSigners(System.Predicate{System.String})

### Log(SigStat.Common.Helpers.LogLevel,System.String)

### Logger


## IDataSetLoader

Exposes a function to enable loading collections of <a href="#sigstat.common.signer">SigStat.Common.Signer</a>s. Base abstract class: <a href="#datasetloader">DataSetLoader</a>.

### EnumerateSigners(signerFilter)

Loads the database and returns the collection of <a href="#sigstat.common.signer">SigStat.Common.Signer</a>s that match the signerFilter.

| Name | Description |
| ---- | ----------- |
| signerFilter | *System.Predicate{System.String}*<br>Filter to specify which Signers to load. Example: (p=>p=="01") |

#### Returns

Collection of <a href="#sigstat.common.signer">SigStat.Common.Signer</a>s that match the signerFilter


## ImageLoader

DataSetLoader for Image type databases. Similar format to Svc2004Loader, but finds png images.

### Constructor(databasePath)

Initializes a new instance of the <a href="#imageloader">ImageLoader</a> class with specified database.

| Name | Description |
| ---- | ----------- |
| databasePath | *System.String*<br>File path to the database. |

### EnumerateSigners(System.Predicate{System.String})

### LoadSignature(signature, file)

Load one image.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>The signature that receives the new <a href="#sigstat.common.features.image">SigStat.Common.Features.Image</a> |
| file | *System.String*<br>File path to the image to be loaded. |


## ImageSaver

Get the <a href="#sigstat.common.features.image">SigStat.Common.Features.Image</a> of a <a href="#sigstat.common.signature">SigStat.Common.Signature</a> and save it as png file.

### Save(signature, path)

Saves a png image file to the specified path.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>Input signature containing <a href="#sigstat.common.features.image">SigStat.Common.Features.Image</a>. |
| path | *System.String*<br>Output file path of the png image. |


## Svc2004

Set of features containing raw data loaded from SVC2004-format database.


## Svc2004Loader

Loads SVC2004-format database from .zip

### Constructor(databasePath, standardFeatures)

Initializes a new instance of the <a href="#svc2004loader">Svc2004Loader</a> class with specified database.

| Name | Description |
| ---- | ----------- |
| databasePath | *System.String*<br>File path to a .zip file containing Svc2004 signatures. |
| standardFeatures | *System.Boolean*<br>Convert loaded data to standard <a href="#sigstat.common.features">SigStat.Common.Features</a>. |

### EnumerateSigners(System.Predicate{System.String})

### LoadSignature(signature, stream, standardFeatures)

Loads one signature from specified stream.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>Signature to write features to. |
| stream | *System.IO.Stream*<br>Stream to read svc2004 data from. |
| standardFeatures | *System.Boolean*<br>Convert loaded data to standard <a href="#sigstat.common.features">SigStat.Common.Features</a>. |

### LoadSignature(signature, path, standardFeatures)

Loads one signature from specified file path.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>Signature to write features to. |
| path | *System.String*<br>Path to a file of format "U*S*.txt" |
| standardFeatures | *System.Boolean*<br>Convert loaded data to standard <a href="#sigstat.common.features">SigStat.Common.Features</a>. |

### SigStat.Common.Matrix.FromTableRows\`\`1(rows, ignoreColumns)

Egy DataRow gyüjteményt átalakít egy kétdimenziós tömbbé. Az átalakítás során ignoreColumns oszlopot és ignoreRows sort figyelmen kívül hagy.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| rows | *System.Collections.Generic.IEnumerable{System.Data.DataRow}*<br> |
| ignoreColumns | *System.Int32*<br> |

#### Returns



### SigStat.Common.Matrix.Invert(array)

returns a copy of the array with inverted values

| Name | Description |
| ---- | ----------- |
| array | *System.Boolean[0:*<br> |

#### Returns



### SigStat.Common.Matrix.Neighbours\`\`1(matrix)

returns a same sized matrix with each item showing the neighbour count for the given position.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| matrix | *\`\`0[0:*<br> |

#### Returns




## ApproximateLimit

Used to approximate the classification limit in the training process.

### Constructor(pipeline)

Initialize a new instance of the <a href="#approximatelimit">ApproximateLimit</a> class.

| Name | Description |
| ---- | ----------- |
| pipeline | *SigStat.Common.IClassification*<br>The classification pipeline to be used for calculation. |

### Calculate(sigs)

Calculate the limit by pairing each signature. Limit = AverageCost + StdDeviation.

| Name | Description |
| ---- | ----------- |
| sigs | *System.Collections.Generic.List{SigStat.Common.Signature}*<br>List of genuine signatures |

#### Returns

Approximate limit.


## BenchmarkResults

Contains the benchmark results of every <a href="#sigstat.common.signer">SigStat.Common.Signer</a> and the summarized final results.

### FinalResult

Summarized, final result of the benchmark execution.

### SignerResults

List that contains the <a href="#result">Result</a>s for each <a href="#sigstat.common.signer">SigStat.Common.Signer</a>


## Result

Contains the benchmark results of a single <a href="#sigstat.common.signer">SigStat.Common.Signer</a>

### Aer

Average Error Rate

### Far

False Acceptance Rate

### Frr

False Rejection Rate

### Signer

Identifier of the <a href="#result.signer">Result.Signer</a>


## Sampler

Takes samples from a set of <a href="#sigstat.common.signature">SigStat.Common.Signature</a>s by given sampling strategies. Use this to fine-tune the <a href="#verifierbenchmark">VerifierBenchmark</a>

### Constructor(s)

Initialize a new instance of the <a href="#sampler">Sampler</a> class based on the s parameter's strategy.

| Name | Description |
| ---- | ----------- |
| s | *SigStat.Common.Model.Sampler*<br>A Sampler to copy. |

### Constructor(references, genuineTests, forgeryTests)

Initialize a new instance of the <a href="#sampler">Sampler</a> class by given sampling strategies.

| Name | Description |
| ---- | ----------- |
| references | *System.Func{System.Collections.Generic.List{SigStat.Common.Signature}*<br>Strategy to sample genuine signatures to be used for training. |
| genuineTests | *System.Collections.Generic.List{SigStat.Common.Signature}}*<br>Strategy to sample genuine signatures to be used for testing. |
| forgeryTests | *System.Func{System.Collections.Generic.List{SigStat.Common.Signature}*<br>Strategy to sample forged signatures to be used for testing. |

### BasicSampler

Default sampler for SVC2004 database. 10 references, 10 genuine tests, 10 forged tests

### Init(s)

Initialize the Sampler with a Signer's Signatures.

| Name | Description |
| ---- | ----------- |
| s | *SigStat.Common.Signer*<br>Signer to sample Signatures from. |

### Init(s)

Initialize the Sampler with a list of Signatures.

| Name | Description |
| ---- | ----------- |
| s | *System.Collections.Generic.List{SigStat.Common.Signature}*<br>List of Signatures to take samples from. |

### SampleForgeryTests

Samples a batch of forged signatures to test on.

#### Returns

Forged signatures to test on.

### SampleGenuineTests

Samples a batch of genuine signatures to test on.

#### Returns

Genuine signatures to test on.

### SampleReferences

Samples a batch of genuine reference signatures to train on.

#### Returns

Genuine reference signatures to train on.


## Verifier

Uses pipelines to transform, train on, and classify <a href="#sigstat.common.signature">SigStat.Common.Signature</a> objects.

### Constructor

Initializes a new instance of the <a href="#verifier">Verifier</a> class, with empty pipelines and no <a href="#sigstat.common.helpers.logger">SigStat.Common.Helpers.Logger</a>.

### Constructor(v)

Initializes a new instance of the <a href="#verifier">Verifier</a> class with the properties of v.

| Name | Description |
| ---- | ----------- |
| v | *SigStat.Common.Model.Verifier*<br>An instance of the <a href="#verifier">Verifier</a> class. |

### BasicVerifier

Basic <a href="#verifier">Verifier</a> model with DTW classification of tangent features.

### ClassifierPipeline

Gets or sets the classifier pipeline. Hands over the Logger object.

### Log(level, message)

Enqueues a new log entry to be consumed by the attached <a href="#sigstat.common.helpers.logger">SigStat.Common.Helpers.Logger</a>. Use this when developing new pipeline items.

| Name | Description |
| ---- | ----------- |
| level | *SigStat.Common.Helpers.LogLevel*<br>Specifies the level of the entry. Higher levels than the <a href="#sigstat.common.helpers.logger">SigStat.Common.Helpers.Logger</a>'s filter level will be ignored. |
| message | *System.String*<br>The main content of the log entry. |

### Logger

Gets or sets the attached <a href="#sigstat.common.helpers.logger">SigStat.Common.Helpers.Logger</a> object used to log messages. Hands it over to the pipelines.

### Progress

### ProgressChanged

### Test(sig)

Verifies the genuinity of sig.

| Name | Description |
| ---- | ----------- |
| sig | *SigStat.Common.Signature*<br> |

#### Returns

True if sig passes the verification test.

### Train(signer)

Trains the verifier with <a href="#sigstat.common.signer.signatures">SigStat.Common.Signer.Signatures</a> having <a href="#sigstat.common.origin.genuine">SigStat.Common.Origin.Genuine</a> property.

| Name | Description |
| ---- | ----------- |
| signer | *SigStat.Common.Signer*<br>The signer with genuine signatures. |

### Train(sigs)

Trains the verifier with a list of signatures. Uses the <a href="#verifier.transformpipeline">Verifier.TransformPipeline</a> to extract features, and <a href="#verifier.classifierpipeline">Verifier.ClassifierPipeline</a> to find an optimized limit.

| Name | Description |
| ---- | ----------- |
| sigs | *System.Collections.Generic.List{SigStat.Common.Signature}*<br>The list of signatures to train on. |

### TransformPipeline

Gets or sets the transform pipeline. Hands over the Logger object.


## VerifierBenchmark

Benchmarking class to test error rates of a <a href="#verifier">Verifier</a>

### Constructor

Initializes a new instance of the <a href="#verifierbenchmark">VerifierBenchmark</a> class. Sets the <a href="#verifier">Verifier</a> to be the <a href="#verifier.basicverifier">Verifier.BasicVerifier</a>. Sets the <a href="#sampler">Sampler</a> to be the <a href="#sampler.basicsampler">Sampler.BasicSampler</a>.

### Execute

Synchronously execute the benchmarking process.

#### Returns



### ExecuteAsync

Asynchronously execute the benchmarking process.

#### Returns



### ExecuteParallel

Parallel execute the benchmarking process.

#### Returns



### Loader

The loader to take care of <a href="#sigstat.common.signature">SigStat.Common.Signature</a> database loading.

### Log(SigStat.Common.Helpers.LogLevel,System.String)

### Logger

Gets or sets the attached <a href="#sigstat.common.helpers.logger">SigStat.Common.Helpers.Logger</a> object used to log messages. Hands it over to the verifier.

### Progress

### ProgressChanged

### Sampler

Defines the sampling strategy for the benchmark.

### Verifier

Gets or sets the <a href="#verifier">Verifier</a> to be benchmarked.


## Origin

Represents our knowledge on the origin of a signature.

### Forged

The <a href="#signature">Signature</a> is a forgery.

### Genuine

The <a href="#signature">Signature</a>'s origin is verified to be from <a href="#signature.signer">Signature.Signer</a>

### Unknown

Use this in practice before a signature is verified.


## IPipelineIO

Gives ability to get or set (rewire) a pipeline item's default input and output features.

### InputFeatures

List of features to be used as input.

### OutputFeatures

List of features to be used as output.


## ParallelTransformPipeline

Runs pipeline items in parallel. 
Default Pipeline Output: Range of all the Item outputs.


### Add(newItem)

Add new transform to the list. Pass <a href="#paralleltransformpipeline.logger">ParallelTransformPipeline.Logger</a> and set up Progress event.

| Name | Description |
| ---- | ----------- |
| newItem | *SigStat.Common.ITransformation*<br> |

### GetEnumerator

### Items

List of transforms to be run parallel.

### Logger

Passes Logger to child items as well.

### Progress

Gets the minimum progess of all the child items.

### Transform(signature)

Executes transform <a href="#paralleltransformpipeline.items">ParallelTransformPipeline.Items</a> parallel. Passes input features for each. Output is a range of all the Item outputs.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>Signature to execute transform on. |


## SequentialTransformPipeline

Runs pipeline items in a sequence. 
Default Pipeline Output: Output of the last Item in the sequence.


### Add(newItem)

Add new transform to the list. Pass <a href="#sequentialtransformpipeline.logger">SequentialTransformPipeline.Logger</a> and set up Progress event.

| Name | Description |
| ---- | ----------- |
| newItem | *SigStat.Common.ITransformation*<br> |

### GetEnumerator

### Items

List of transforms to be run in sequence.

### Logger

Passes Logger to child items as well.

### Transform(signature)

Executes transform <a href="#sequentialtransformpipeline.items">SequentialTransformPipeline.Items</a> in sequence. Passes input features for each. Output is the output of the last Item in the sequence.

| Name | Description |
| ---- | ----------- |
| signature | *SigStat.Common.Signature*<br>Signature to execute transform on. |


## PipelineBase

TODO: Ideiglenes osztaly, C# 8.0 ban ezt atalakitani default implementacios interface be. IProgress, ILogger, IPipelineIO default implementacioja.

### InputFeatures

### Log(level, message)

Enqueues a new log entry to be consumed by the attached <a href="#helpers.logger">Helpers.Logger</a>. Use this when developing new pipeline items.

| Name | Description |
| ---- | ----------- |
| level | *SigStat.Common.Helpers.LogLevel*<br>Specifies the level of the entry. Higher levels than the <a href="#helpers.logger">Helpers.Logger</a>'s filter level will be ignored. |
| message | *System.String*<br>The main content of the log entry. |

### Logger

### OnProgressChanged(v)

Used to raise base class event in derived classes. See explanation: <a href="https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-raise-base-class-events-in-derived-classes">https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-raise-base-class-events-in-derived-classes</a>.

| Name | Description |
| ---- | ----------- |
| v | *System.Int32*<br> |

### OutputFeatures

### Progress

### ProgressChanged


## DTWClassifier

Classifies Signatures with the <a href="#sigstat.common.algorithms.dtw">SigStat.Common.Algorithms.Dtw</a> algorithm.

### Constructor

Initializes a new instance of the <a href="#dtwclassifier">DTWClassifier</a> class with the default Manhattan distance method.

### Constructor(distanceMethod)

Initializes a new instance of the <a href="#dtwclassifier">DTWClassifier</a> class with a specified distance method.

| Name | Description |
| ---- | ----------- |
| distanceMethod | *System.Func{System.Double[],System.Double[],System.Double}*<br>Accord.Math.Distance.* |

### Add(SigStat.Common.FeatureDescriptor)

### GetEnumerator

### Pair(signature1, signature2)

Aggregates the input features and executes the <a href="#sigstat.common.algorithms.dtw">SigStat.Common.Algorithms.Dtw</a> algorithm.

| Name | Description |
| ---- | ----------- |
| signature1 | *SigStat.Common.Signature*<br> |
| signature2 | *SigStat.Common.Signature*<br> |

#### Returns

Cost between signature1 and signature2


## WeightedClassifier

Classifies Signatures by weighing other Classifier results.

### Add(newItem)

Add a new classifier with given weight to the list of items.

| Name | Description |
| ---- | ----------- |
| newItem | *System.ValueTuple{SigStat.Common.IClassification,System.Double}*<br>Classifier with belonging weight. |

### GetEnumerator

### Items

List of classifiers and belonging weights.

### Logger

Gets or sets the Logger. Passes it to child Items as well.

### Pair(signature1, signature2)

Execute each classifier in the list and weigh returned costs.

| Name | Description |
| ---- | ----------- |
| signature1 | *SigStat.Common.Signature*<br> |
| signature2 | *SigStat.Common.Signature*<br> |

#### Returns

Weighted cost between signature1 and signature2


## LogMarker

Logs the Pipeline Input. Useful for logging TimeMarker results. 
Default Pipeline Output: -


### Constructor(level)

Initializes a new instance of the <a href="#logmarker">LogMarker</a> class with specified log level.

| Name | Description |
| ---- | ----------- |
| level | *SigStat.Common.Helpers.LogLevel*<br>The level to log the message at. |

### Transform(SigStat.Common.Signature)


## TimeMarkerStart

Starts a timer to measure completion time of following transforms. 
Default Pipeline Output: (<a href="#system.datetime">System.DateTime</a>) DefaultTimer


### Constructor

Starts a timer to measure completion time of following transforms.

### Transform(SigStat.Common.Signature)


## TimeMarkerStop

Stops a timer to measure completion time of previous transforms. 
Default Pipeline Output: (<a href="#system.datetime">System.DateTime</a>) DefaultTimer


### Constructor

Stops a timer to measure completion time of previous transforms.

### Transform(SigStat.Common.Signature)


## ApproximateOnlineFeatures

init Pressure, Altitude, Azimuth features with default values. 
Default Pipeline Output: Features.Pressure, Features.Altitude, Features.Azimuth


### Constructor

Initializes a new instance of the <a href="#approximateonlinefeatures">ApproximateOnlineFeatures</a> class.

### Transform(SigStat.Common.Signature)


## Binarization

Generates a binary raster version of the input image with the iterative threshold method. 
Pipeline Input type: Image{Rgba32}

Default Pipeline Output: (bool[,]) Binarized


### Constructor

Initializes a new instance of the <a href="#binarization">Binarization</a> class with default settings: Iterative threshold and <a href="#binarization.foregroundtype.dark">Binarization.ForegroundType.Dark</a>.

### Constructor(foregroundType, binThreshold)

Initializes a new instance of the <a href="#binarization">Binarization</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| foregroundType | *SigStat.Common.PipelineItems.Transforms.Binarization.ForegroundType*<br> |
| binThreshold | *System.Nullable{System.Double}*<br>Use this threshold value instead of iteratively calculating it. Range from 0 to 1 |


## ForegroundType

Represents the type of the input image.

### Bright

Foreground is brighter than background. (for non-signature images)

### Dark

(default) Foreground is darker than background. (eg. ink on paper)

### SigStat.Common.PipelineItems.Transforms.Binarization.IterativeThreshold(image, maxError)

http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_IterativeThreshold.htm

| Name | Description |
| ---- | ----------- |
| image | *SixLabors.ImageSharp.Image{SixLabors.ImageSharp.PixelFormats.Rgba32}*<br> |
| maxError | *System.Double*<br>pl 0.008 |

#### Returns



### SigStat.Common.PipelineItems.Transforms.Binarization.Level(c)

Extracts the brightness of the input color. Ranges from 0.0 to 1.0

| Name | Description |
| ---- | ----------- |
| c | *SixLabors.ImageSharp.PixelFormats.Rgba32*<br> |

#### Returns



### SigStat.Common.PipelineItems.Transforms.Binarization.Transform(SigStat.Common.Signature)


## BinaryRasterizer

Converts standard features to a binary raster. 
Default Pipeline Input: Standard <a href="#sigstat.common.features">SigStat.Common.Features</a>

Default Pipeline Output: (bool[,]) Binarized


### Constructor(resolutionX, resolutionY, penWidth)

Initializes a new instance of the <a href="#binaryrasterizer">BinaryRasterizer</a> class with specified raster size and pen width.

| Name | Description |
| ---- | ----------- |
| resolutionX | *System.Int32*<br>Raster width. |
| resolutionY | *System.Int32*<br>Raster height. |
| penWidth | *System.Single*<br> |

### Transform(SigStat.Common.Signature)


## ComponentExtraction

Extracts unsorted components by tracing through the binary Skeleton raster. 
Default Pipeline Input: (bool[,]) Skeleton, (List{Point}) EndPoints, (List{Point}) CrossingPoints

Default Pipeline Output: (List{List{PointF}}) Components


### Constructor(samplingResolution)

Initializes a new instance of the <a href="#componentextraction">ComponentExtraction</a> class with specified sampling resolution.

| Name | Description |
| ---- | ----------- |
| samplingResolution | *System.Int32*<br>Steps to trace before a new point is sampled. Smaller values result in a more precise tracing. Provide a positive value. |

### SplitCrossings(crs)

Unite crossingpoints into crossings (list of its endpoints), and split all crossings into neighbouring endpoints.

| Name | Description |
| ---- | ----------- |
| crs | *System.Collections.Generic.List{System.Drawing.Point}*<br>List of crossingpoints |

#### Returns

List of crossings (1 crossing: List of endpoints)

### Trace(endPoints)

lekoveti a szakaszokat. Ebbe mar ne legyenek crossingpointok

| Name | Description |
| ---- | ----------- |
| endPoints | *System.Collections.Generic.List{System.Drawing.Point}*<br> |

#### Returns

List of sections

### Transform(SigStat.Common.Signature)


## ComponentSorter

Sorts Component order by comparing each starting X value, and finding nearest components. 
Default Pipeline Input: (bool[,]) Components

Default Pipeline Output: (bool[,]) Components


### Constructor

Initializes a new instance of the <a href="#componentsorter">ComponentSorter</a> class.

### Distance(System.Collections.Generic.List{System.Drawing.PointF},System.Collections.Generic.List{System.Drawing.PointF})

Calculates distance between two components by comparing last and first points. Components that are left behind are in advantage.

### Transform(SigStat.Common.Signature)


## ComponentsToFeatures

Extracts standard <a href="#sigstat.common.features">SigStat.Common.Features</a> from sorted Components. 
Default Pipeline Input: (bool[,]) Components

Default Pipeline Output: X, Y, Button <a href="#sigstat.common.features">SigStat.Common.Features</a>


### Constructor

Initializes a new instance of the <a href="#componentstofeatures">ComponentsToFeatures</a> class.

### Transform(SigStat.Common.Signature)


## EndpointExtraction

Extracts EndPoints and CrossingPoints from Skeleton. 
Default Pipeline Input: (bool[,]) Skeleton

Default Pipeline Output: (List{Point}) EndPoints, (List{Point}) CrossingPoints


### Constructor

Initializes a new instance of the <a href="#endpointextraction">EndpointExtraction</a> class.

### Transform(SigStat.Common.Signature)


## HSCPThinning

Iteratively thins the input binary raster with the <a href="#sigstat.common.algorithms.hscpthinningstep">SigStat.Common.Algorithms.HSCPThinningStep</a> algorithm. 
Pipeline Input type: bool[,]

Default Pipeline Output: (bool[,]) HSCPThinningResult


### Constructor

Initializes a new instance of the <a href="#hscpthinning">HSCPThinning</a> class.

### Transform(SigStat.Common.Signature)


## ImageGenerator

Generates an image feature out of a binary raster. Optionally, saves the image to a png file. Useful for debugging pipeline steps. 
Pipeline Input type: bool[,]

Default Pipeline Output: (bool[,]) Input, (Image{Rgba32}) InputImage


### Constructor

Initializes a new instance of the <a href="#imagegenerator">ImageGenerator</a> class with default settings: skip file writing, Blue ink on white paper.

### Constructor(writeToFile, foregroundColor, backgroundColor)

Initializes a new instance of the <a href="#imagegenerator">ImageGenerator</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| writeToFile | *System.Boolean*<br>Whether to save the generated image into a png file. |
| foregroundColor | *SixLabors.ImageSharp.PixelFormats.Rgba32*<br>Ink color. |
| backgroundColor | *SixLabors.ImageSharp.PixelFormats.Rgba32*<br>Paper color. |

### Constructor(writeToFile)

Initializes a new instance of the <a href="#imagegenerator">ImageGenerator</a> class with default settings.

| Name | Description |
| ---- | ----------- |
| writeToFile | *System.Boolean*<br>Whether to save the generated image into a png file. |

### Transform(SigStat.Common.Signature)


## OnePixelThinning

Iteratively thins the input binary raster with the <a href="#sigstat.common.algorithms.onepixelthinningstep">SigStat.Common.Algorithms.OnePixelThinningStep</a> algorithm. 
Pipeline Input type: bool[,]

Default Pipeline Output: (bool[,]) OnePixelThinningResult


### Constructor

Initializes a new instance of the <a href="#onepixelthinning">OnePixelThinning</a> class.

### Transform(SigStat.Common.Signature)


## RealisticImageGenerator

Generates a realistic looking image of the Signature based on standard features. Uses blue ink and white paper. It does NOT save the image to file. 
Default Pipeline Input: X, Y, Button, Pressure, Azimuth, Altitude <a href="#sigstat.common.features">SigStat.Common.Features</a>

Default Pipeline Output: <a href="#sigstat.common.features.image">SigStat.Common.Features.Image</a>


### Constructor(resolutionX, resolutionY)

Initializes a new instance of the <a href="#realisticimagegenerator">RealisticImageGenerator</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| resolutionX | *System.Int32*<br>Output image width. |
| resolutionY | *System.Int32*<br>Output image height. |

### Lerp(t0, t1, t)

Basic linear interpolation

| Name | Description |
| ---- | ----------- |
| t0 | *System.Single*<br> |
| t1 | *System.Single*<br> |
| t | *System.Single*<br>0.0f to 1.0f |

#### Returns



### Transform(SigStat.Common.Signature)


## Trim

Trims unnecessary empty space from a binary raster. 
Pipeline Input type: bool[,]

Default Pipeline Output: (bool[,]) Trimmed


### Constructor(framewidth)

| Name | Description |
| ---- | ----------- |
| framewidth | *System.Int32*<br>Leave a border around the trimmed area. framewidth > 0 |

### Transform(SigStat.Common.Signature)


## Signature

Represents a signature as a collection of features, containing the data that flows in the pipeline.

### GetAggregateFeature(fs)

Aggregate multiple features into one. Example: X, Y features -> P.xy feature. Use this for example at DTW algorithm input.

| Name | Description |
| ---- | ----------- |
| fs | *System.Collections.Generic.List{SigStat.Common.FeatureDescriptor}*<br>List of features to aggregate. |

#### Returns

Aggregated feature value

### GetFeature\`\`1(featureDescriptor)

Gets the specified feature. This is the preferred way.

| Name | Description |
| ---- | ----------- |
| featureDescriptor | *SigStat.Common.FeatureDescriptor*<br> |

#### Returns

The casted feature object

### GetFeature\`\`1(featureDescriptor)

Gets the specified feature. This is the preferred way.

| Name | Description |
| ---- | ----------- |
| featureDescriptor | *SigStat.Common.FeatureDescriptor{\`\`0}*<br> |

#### Returns

The casted feature object

### GetFeature\`\`1(featureKey)

Gets the specified feature.

| Name | Description |
| ---- | ----------- |
| featureKey | *System.String*<br> |

#### Returns

The casted feature object

### GetFeatureDescriptors

Gets a collection of <a href="#featuredescriptor">FeatureDescriptor</a>s that are used in this signature.

#### Returns

A collection of <a href="#featuredescriptor">FeatureDescriptor</a>s.

### ID

An identifier for the Signature. Keep it unique to be useful for logs.

### Item(SigStat.Common.FeatureDescriptor)

Gets or sets the specified feature.

| Name | Description |
| ---- | ----------- |
| featureDescriptor | *SigStat.Common.FeatureDescriptor{\`\`0}*<br> |

#### Returns

The feature object without cast.

### Item(System.String)

Gets or sets the specified feature.

| Name | Description |
| ---- | ----------- |
| featureKey | *System.String*<br> |

#### Returns

The feature object without cast.

### Origin

Represents our knowledge on the origin of the signature. <a href="#origin.unknown">Origin.Unknown</a> may be used in practice before it is verified.

### SetFeature\`\`1(featureDescriptor, feature)

Sets the specified feature. This is the preferred way.

| Name | Description |
| ---- | ----------- |
| featureDescriptor | *SigStat.Common.FeatureDescriptor*<br>The feature to put the new value in. |
| feature | *\`\`0*<br>The value to set. |

### Signer

A reference to the <a href="#signer">Signer</a> who this signature belongs to. (The origin is not constrained to be genuine.)


## Signer

Represents a person as a <a href="#signer.id">Signer.ID</a> and a list of <a href="#signer.signatures">Signer.Signatures</a>.

### ID

An identifier for the Signer. Keep it unique to be useful for logs.

### Signatures

List of signatures that belong to the signer. (Their origin is not constrained to be genuine.)


## AddConst

Adds a constant value to a feature. Works with collection features too. 
Default Pipeline Output: Pipeline Input


### Constructor(value)

Initializes a new instance of the <a href="#addconst">AddConst</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| value | *System.Double*<br>The value to be added to the input feature. |

### Transform(SigStat.Common.Signature)


## AddVector

Adds a vector feature's elements to other features. 
Default Pipeline Output: Pipeline Input


#### Example

Inputs are: Centroid.xy, X, Y . Adds Centroid.x to each element of X. Adds Centroid.y to each element of Y.

### Constructor(vectorFeature)

Initializes a new instance of the <a href="#addvector">AddVector</a> class with a vector feature. Don't forget to add as many Inputs as the vector's dimension.

| Name | Description |
| ---- | ----------- |
| vectorFeature | *SigStat.Common.FeatureDescriptor{System.Collections.Generic.List{System.Double}}*<br>A collection-type feature where each element represents a dimension of the vector. |

### Transform(SigStat.Common.Signature)


## CentroidExtraction

Extracts the Centroid (aka. Center Of Gravity) of the input features. 
Default Pipeline Output: (List{double}) Centroid.


### Constructor

Initializes a new instance of the <a href="#centroidextraction">CentroidExtraction</a> class.

### Add(SigStat.Common.FeatureDescriptor{System.Collections.Generic.List{System.Double}})

### GetEnumerator

### Transform(SigStat.Common.Signature)


## CentroidTranslate

Sequential pipeline to translate X and Y <a href="#sigstat.common.features">SigStat.Common.Features</a> to Centroid. The following Transforms are called: <a href="#centroidextraction">CentroidExtraction</a>, <a href="#multiply">Multiply</a>(-1), <a href="#translate">Translate</a>
Default Pipeline Input: <a href="#sigstat.common.features.x">SigStat.Common.Features.X</a>, <a href="#sigstat.common.features.y">SigStat.Common.Features.Y</a>

Default Pipeline Output: (List{double}) Centroid


#### Remarks

This is a special case of <a href="#translate">Translate</a>

### Constructor

Initializes a new instance of the <a href="#centroidtranslate">CentroidTranslate</a> class.


## Extrema

Extracts minimum and maximum values of given feature. 
Default Pipeline Output: (List{double}) Min, (List{double}) Max


#### Remarks

Output features are lists, containing only one value each.

### Constructor

Initializes a new instance of the <a href="#extrema">Extrema</a> class.

### Transform(SigStat.Common.Signature)


## Map

Maps values of a feature to a specified range. 
Pipeline Input type: List{double}

Default Pipeline Output: (List{double}) MapResult


### Constructor(minVal, maxVal)

Initializes a new instance of the <a href="#map">Map</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| minVal | *System.Double*<br>New minimum value. |
| maxVal | *System.Double*<br>New maximum value. |

### Transform(SigStat.Common.Signature)


## Multiply

Multiplies the values of a feature with a given constant. 
Pipeline Input type: List{double}

Default Pipeline Output: (List{double}) Input


### Constructor(byConst)

Initializes a new instance of the <a href="#multiply">Multiply</a> class with specified settings.

| Name | Description |
| ---- | ----------- |
| byConst | *System.Double*<br>The value to multiply the input feature by. |

### Add(SigStat.Common.FeatureDescriptor)

### GetEnumerator

### Transform(SigStat.Common.Signature)


## Normalize

Maps values of a feature to 0.0 - 1.0 range. 
Pipeline Input type: List{double}

Default Pipeline Output: (List{double}) NormalizationResult


#### Remarks

This is a specific case of the <a href="#map">Map</a> transform.

### Constructor

Initializes a new instance of the <a href="#map">Map</a> class with specified settings.

### Transform(SigStat.Common.Signature)


## TangentExtraction

Extracts tangent values of the standard X, Y <a href="#sigstat.common.features">SigStat.Common.Features</a>
Default Pipeline Input: X, Y <a href="#sigstat.common.features">SigStat.Common.Features</a>

Default Pipeline Output: (List{double}) Tangent


### Constructor

Initializes a new instance of the <a href="#tangentextraction">TangentExtraction</a> class.

### Transform(SigStat.Common.Signature)


## TimeReset

Sequential pipeline to reset time values to begin at 0. The following Transforms are called: Extrema, Multiply, AddVector. 
Default Pipeline Input: <a href="#sigstat.common.features.t">SigStat.Common.Features.T</a>

Default Pipeline Output: <a href="#sigstat.common.features.t">SigStat.Common.Features.T</a>


### Constructor

Initializes a new instance of the <a href="#timereset">TimeReset</a> class.


## Translate

Sequential pipeline to translate X and Y <a href="#sigstat.common.features">SigStat.Common.Features</a> by specified vector (constant or feature). The following Transforms are called: <a href="#addconst">AddConst</a> twice, or <a href="#addvector">AddVector</a>. 
Default Pipeline Input: <a href="#sigstat.common.features.x">SigStat.Common.Features.X</a>, <a href="#sigstat.common.features.y">SigStat.Common.Features.Y</a>

Default Pipeline Output: <a href="#sigstat.common.features.x">SigStat.Common.Features.X</a>, <a href="#sigstat.common.features.y">SigStat.Common.Features.Y</a>


### Constructor(vectorFeature)

| Name | Description |
| ---- | ----------- |
| vectorFeature | *SigStat.Common.FeatureDescriptor{System.Collections.Generic.List{System.Double}}*<br>Feature to translate X and Y by. |

### Constructor(xAdd, yAdd)

| Name | Description |
| ---- | ----------- |
| xAdd | *System.Double*<br>Value to translate <a href="#sigstat.common.features.x">SigStat.Common.Features.X</a> by. |
| yAdd | *System.Double*<br>Value to translate <a href="#sigstat.common.features.y">SigStat.Common.Features.Y</a> by. |


## Vector



### Equals(obj)

Két vektor akkor egyenlő, ha ugyanabból a pontból indulnak ki és ugyanabban az irányba mutatnak és hosszuk is megegyezik.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br> |

#### Returns



### GetNormal

Elofrgatja a vektort 90 fokkal a kezdőpontja körül az óramutató járásával megegyező irányba

### GetNormal(System.Double)

Elofrgatja a vektort 90 fokkal a kezdőpontja körül az óramutató járásával megegyező irányba
