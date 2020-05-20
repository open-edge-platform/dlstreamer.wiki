# Audio Analytics: </br> </br> Providing a Consistent Interface for Developers while being able to Leverage Audio IP from other Teams

As DL Streamer expands to include audio analytics features and components we need to define a process and architecture that allows for collaboration between the DL Streamer team and other Intel teams that provide core audio IP (such as the Audio CoE or Intel Labs) while maintaining consistency with existing DL Streamer video analytics capabilities.

The architecture needs to provide a clean separation of technical responsibilities between layers in the stack and the process should allow teams to focus on their core competencies. While multiple teams at Intel will continue to expand HW and SW capabilities for audio analytics Intel needs to provide a consistent interface for developers using audio and video analytics from popular media frameworks (scope of this discussion is limited to GStreamer). The DL Streamer team is investing heavily on providing tools and capabilities to optimize media analytics pipelines while teams such as the Audio CoE and Intel labs focus on core audio processing and analytics technologies.

As a common set of developers will likely use and combine analytics for both audio and video our goal is to design a set of elements and properties that match as closely as possible the look and feel of the existing DL Streamer elements __gvadetect__, __gvaclassify__, __gvainference__ and __gvaidentify__.

One last consideration in defining an architecture and process is the need to support both open source and closed source components to allow for differentiation on Intel platforms.


# Status

| Status |  Date |  Authors | Deciders |
| ------ |  ---- |  ------- | -------- |
| Proposed | 5/20/2020 | @nnshah1, @tthakkal | @sathish.k.kuttan@intel.com, @neena.maldikar@intel.com, @ram.r.rao@intel.com, @mikhail.y.nikolsky@intel.com, @julie.maas@intel.com,@sangeeta.ghangam@intel.com,@Maciej.Dochtorowicz@intel.com>,@paulo.lopez.meyer@intel.com |

# Decision

DL Streamer audio analytics elements will be designed to match the high level behavior of __gvadetect__,  __gvaclassify__,  __gvainference__ and __gvaidentify__, and provide the equivalent audio analytics elements as __gvaaudiodetect__, __gvaaudioclassify__, __gvaaudioinference__ and __gvaaudioidentify__. See the [Background](#Background) section for more details.


Audio CoE and other Intel teams provide core audio processing and analytics libraries. DL Streamer team integrates those into a common set of elements that unify look and feel across media analytics. Audio CoE team focuses on audio processing, DL Streamer to focus on pipeline level optimizations and enabling. See [Option 1](#1-dl-streamer-team-implements-gstreamer-element-audio-coe-team-provide-audio-processing-libraries) below for more details.

# Background

## Typical Audio Analytics Pipeline

```mermaid
graph LR
  AudioInput[Audio<br/>Input] -->
  Decode[Audio<br/>Decode]  -->
  AudioConvert[Audio<br/>Convert] -->
  FeatureExtraction(Audio Preprocessing &<br/>Feature Extraction) -->
  AudioInference(Audio<br/>Inference) -->
  InferencePostProcess(Audio Inference<br/>Post Processing) -->
  MetaConvert[Meta<br/>Convert] -->
  MetaPublish[Meta<br/>Publish]
  classDef analytics fill:#0071c5,color:#ffffff
  class AudioInference analytics
  class FeatureExtraction analytics
  class InferencePostProcess analytics
 ```

Audio analytics pipelines typically involve audio preprocessing, feature extraction, audio inference and post-processing and metadata publishing. We further designate three types of audio analytics (matching the definitions for video analytics). The three types below are defined in terms of their required inputs and outputs and not based on how their analysis is performed. While the primary target for DL Streamer is to use OpenVINO inference models the definitions of the audio analytics elements remain agnostic and may employ traditional audio analytics (example: audio event detection based on energy level).

1. __Audio Event Detection__

   Detecting the start, stop and general label of an audio event as distinct from background noise or silence.

   | Input | Output | Video Equivalent | Notes |
   |---|---|---|---|
   |Raw Audio | Raw Audio + AudioEventMeta | [gvadetect](https://github.com/opencv/gst-video-analytics/wiki/gvadetect) |  Provides the start timestamp, stop timestamp and label for an audio event|


   > __Note:__ No assumption is made on how audio event detection is performed. Audio event detection may use a classification model and a sliding window to perform event detection or use traditional voice activity detection methods relying on signal energy comparisons. See the [References](#References) below for more details on a few techniques reviewed in defining audio event detection.

1. __Audio Classification__

   Classification / inference run over a specific audio event time-span. Includes speech to text, speaker embeddings and background audio classification among others.

   | Input | Output | Video Equivalent | Notes |
   |---|---|---|---|
   |Raw Audio + AudioEventMeta or Sliding Window Properties | Raw  Audio + AudioEventMeta + Attributes | [gvaclassify](https://github.com/opencv/gst-video-analytics/wiki/gvaclassify) |  Attaches attributes to AudioEventMeta. |

   > __Note__: AudioEvent time-spans for classification can either be provided by an upstream detection element or derived from element properties which specify fixed event windows used for classification. If audio event time-spans are derived from element properties and not based on upstream detection elements - the classification element is required to add the equivalent AudioEventMeta specifying the start, stop, and label of the event window being classified.

1. __Audio Inference__

   Generic inference. Could be used for audio transformation or other models which do not yet have a specific detection or classification post processing step.

   | Input | Output | Video Equivalent | Notes |
   |---|---|---|---|
   |Raw Audio + Sliding Window Properties | Raw Audio + TensorMetaData | [gvainference](https://github.com/opencv/gst-video-analytics/wiki/gvainference) | Performs generic inference over a specified time-span without the semantics of an audio event attaches raw tensor output for applications to interpret. |

1. __Audio Identification__

   Match a classification result (typically an __embedding__) to an existing gallery of known audio classification results.

   | Input | Output | Video Equivalent | Notes |
   |---|---|---|---|
   |Raw Audio + AudioEventMeta + Embedding | Raw Audio + AudioEventMeta + Embedding + Identifier | [gvaidentify](https://github.com/opencv/gst-video-analytics/tree/master/samples/gst_launch/reidentification) | Matches a given classification result against a known list of results |

   >__Note__: As the size of a gallery that can be accommodated with a simple file structure and matching algorithm is limited,  __gvaidentify__ and __gvaaudioidentify__ are released as samples only and not _yet_ as production elements.

### Audio Inference Elements
```mermaid
graph TB
  GstAudioFilter --> Base
  Base[GvaBaseAudio] --> AudioDetect
  Base --> AudioClassify
  Base --> AudioIdentify
  Base --> AudioInference
  subgraph "Audio Inference Elements"
  AudioDetect(GvaAudioDetect)
  AudioClassify(GvaAudioClassify)
  AudioIdentify(GvaAudioIdentify)
  AudioInference(GvaAudioInference)
  end
  AudioDetect --> Silence
  AudioDetect --> Speech
  AudioClassify --> Speaker
  AudioClassify --> Text
  AudioClassify --> AudioClass
  AudioIdentify --> SpeakerId
  AudioInference --> Modification
  subgraph "Use Case"
  Silence("Event Detection")
  Speech("Speech Detection")
  end
  subgraph "Use Case"
  Text(SpeechToText)
  Speaker("Speaker Embedding")
  AudioClass("AudioEnvironment")
  end
  subgraph "Use Case"
  SpeakerId("Speaker Id")
  end
  subgraph "Use Case"
  Modification(Voice Modification)
  end
```



### General Audio Analytics Flow

```mermaid
graph TB
  IN_AudioBuffers --> PreProc
  PreProc --> Library
  PreProc --> OpenVINOInference
  OpenVINOInference --> PostProc
  PostProc --> AttachMetaData
  Library(Audio IP Library) --> OpenVINO_2[OpenVINOInference] --> PostProc
  AttachMetaData --> OUT_AudioBuffers
```
In a generalized flow audio buffers are processed and then passed either directly to OpenVINO or to an Audio IP library for feature extraction and processing.

> __Note__: the Audio IP Library may also perform non OpenVINO based audio analytics.


## GvaBaseAudio
Handles common GStreamer interfaces (caps negotiation, get/set properties) and common OpenVINOInference interfaces (load & reuse models,manage inference requests, etc.). Handles sliding window managing and possibly buffer aggregation if required by PreProc.

> __Note__: GvaBaseAudio may be further converged with a GvaBaseAnalytics class that can span both video and audio. However the design of such a converged class is outside the scope of this initial high level design. Code reuse between audio and video elements should be pursued wherever feasible.

### Properties

| Property |  Type |  Description | default |
| ------ |  ---- |  ------- | -------- |
| model | string | path to model xml file | NULL |
| model-proc | string | path to model-proc json file | NULL |
| device | string | device to run inferencing on | CPU |
| block-length | float | Block length to use for sliding window in seconds | 0.1 |

## GvaAudioClassify
Classifies audio. Either uses sliding window to determine start / end of audio event, AudioEventMeta supplied from GvaAudioDetect or a pre-proc algorithm specified in the model-proc file.

Input: "audio/x-raw,format=S16LE,rate=16000,channels=1,layout=interleaved"

### Properties:

| Property |  Type |  Description | default |
| ------ |  ---- |  ------- | -------- |
| model | path | path to model xml file | None |
| model-proc | path | describes the pre-process and post process required for the algorithm | None |
| threshold | float | Threshold for results | 0.5

### Metadata
> __Note__: Reuse Tensor from GVA and associate with GvaAudioEventMeta following the pattern of __GVA::RegionOfInterest__ [region_of_interest.h](https://github.com/opencv/gst-video-analytics/tree/master/gst-libs/gst/videoanalytics/region_of_interest.h) 
and __GVA::Tensor__ [tensor.h](https://github.com/opencv/gst-video-analytics/tree/master/gst-libs/gst/videoanalytics/tensor.h).


## GvaAudioDetect

Detects and labels audio events. Attaches an AudioEventMeta to the starting and ending buffer. Starting event will include an offset into the buffer for the starting of the event and a starting timestamp. Ending event will include an offset into the buffer for the end of the event, the starting timestamp and the ending timestamp. Additional tensors can be attached for classifications over the detected event.

### Properties:

| Property |  Type |  Description | default |
| ------ |  ---- |  ------- | -------- |
| algorithm | string | algorithm if not inference based| None |
| model | path | path to model xml file | None |
| model-proc | path | describes the pre-process and post process required for the algorithm | None |
| threshold | float | Threshold for results | 0.5

### Metadata

```
struct GvaAudioEventMeta {
  int start_offset_in_buffer;
  long start_timestamp;
  int end_offset_in_buffer;
  long end_timestamp;
  char* label;
  int label_id;

  //Additional attributes filled by classification elements.
  tensors[];
}
```

## GvaAudioIdentify

Sample element to match gvaidentify (may reuse). Matches embedding to gallery.

Input: "audio/x-raw,format=S16LE,rate=16000,channels=1,layout=interleaved"
Input: GvaAudioEventMeta + Embedding Tensor

#### Properties

| Property |  Type |  Description | default |
| ------ |  ---- |  ------- | -------- |
| path | string | Path to location with objects files(object files are vectors for each object enrolled) | NULL |

#### Metadata

Set label_id on tensor of embedding. See __gvaidentify__ sample.

[gvaidentify](https://github.com/opencv/gst-video-analytics/blob/master/samples/gst_launch/reidentification/gvaidentify/identify.cpp)

## Proposed Extensions to model-proc handling

In audio and video analytics use cases it is common for a model's output to be post-processed using different thresholds for different classes. Often this is to tune behavior for a specific target application without changing the underlying training procedure. See the references below for more detailed discussion.

To accommodate the need to specify separate thresholds per class as well as to support ignoring specific classes completely we propose the following extension to the __labels__ value within the __output_postproc__ section.

Current:

```json
"output_postproc": [ {
  "layer_name": "output",
  "converter": "labels",
  "labels": ["Dog","Rooster","Pig"]
}
]
```

Currently the __labels__ value within the __output_postproc__ section is a list of strings with a one to one correspondence with class identifiers.

Proposed:
```json
"output_postproc": [
		{
			"layer_name": "111",
			"converter": "audio_labels",
			"labels": [
				{
					"index": 0,
					"label": "Dog",
					"threshold": 0.0
				},
				{
					"index": 1,
					"label": "Rooster",
					"threshold": 0.0
				},
				{
					"index": 2,
					"label": "Pig",
					"threshold": 0.0
				}
      ]
    }
]
```

Extend the __labels__ value to be either a __list of strings__ or a __list of objects__ specifying the class-specific __label__, __index__, and __threshold__. The proposed extension retains backwards compatibility and allows for future class specific properties to be added as needed. When a list of objects is provided by the developer - _only_ class identifiers in the __labels__ list will be considered and all other results will be discarded or mapped to a common default __unknown__ label. The proposed change therefore achieves both desired effects:

1. Provide a mechanism to set thresholds per class
2. Provide a mechanism to specify a subset of classes for consideration

As this is a common requirement for both video and audio analytics the proposal is to add support generically for both modalities.

This request for updates to __gvadetect__ and __gvaclassifiy__ is captured here:

https://rally1.rallydev.com/#/250296390388ud/detail/portfolioitem/feature/385635724888

## Proposed way of Integrating audio algorithms
 We know that some audio algorithms will have Intel IP , so we wanted to support integrating them as binary only and want to make sure there aren't multiple duplicate media analytics elements from Intel, so we propose 3 options to integrate audio algorithms in to gva repository and have ability to support open and closed source libraries.
 This will provide consistent Interface and architecture to to users
### 1. DL Streamer team implements Gstreamer element & Audio COE team provide audio processing libraries

AudioCoe to provide:

1. IntelWoVSDK. Provide support for Speech Classification. Coefficients. Keyword detection. Silence Detection. Audio Processing Library.

1. SpeakerIdModel / Library. Provide support for generating embeddings. Either this can be provided as an OpenVINO model directly or as a standalone library.

Examples:

1.
    ```mermaid
    graph TB
      subgraph "DL Streamer team"
      GvaAudioClassify --> PreProc
      PostProcess --> AttachMetadata
      end
      PreProc -- AudioSamples --> Library
      Library -- Embeddings --> PostProcess
      subgraph "Audio COE"
      Library(SpeakerId)
      end
    ```

1.
    ```mermaid
    graph TB
      subgraph "DL Streamer team"
      GvaAudioDetect --> PreProc
      PostProcess --> AttachMetadata
      end
      PreProc -- AudioSamples --> Library
      Library -- SpeechEvent --> PostProcess
      subgraph "Audio COE"
      Library(IntelWoVSDK)
      end
    ```

1.
    ```mermaid
    graph TB
      subgraph "DL Streamer team"
      GvaAudioClassify --> PreProc
      PostProcess --> AttachMetadata
      OpenVINOInference --> PostProcess
      end
      PreProc -- AudioSamples --> Library
      Library -- Coefficients --> OpenVINOInference
      subgraph "Audio COE"
      Library(IntelWoVSDK)
      end
    ```

1.

```mermaid
        graph TB
          subgraph "DL Streamer team"
          GvaAudioClassify --> PreProc
          PostProcess --> AttachMetadata
          OpenVINOInference
          end
          OpenVINOInference --> Model
          Model --> PostProcess
          PreProc -- AudioSamples --> OpenVINOInference
          subgraph "Intel Labs"
          Model(ClassificationModel)
          end
```


#### Responsibilities of External Teams (AudioCoE)
*  Audio Preprocessing Libraries
*  Audio Models / Algorithms for Detection or Classification
*  Header files / Model Input and Output requirements
*  Sample to run and verify the libraries / models
*  Functional tests.
*  Accuracy Tests to verify output on each change.
*  SDL for Libraries / Models
*  for every release, provide final version of libraries at least 2 weeks before feature freeze.
*  Audio pre / post processing to be created using data types independent of GStreamer (so can be used in other frameworks)

#### Responsibilities of DL Streamer team
*  Create and maintain GStreamer element matching look and feel of DLStreamer Video Analytics Plugins
*  Integrate Autio Processing libraries and models
*  Create unit tests for element.
*  Create Integration tests for pipeline.
*  GStreamer and OpenVINO level optimizations (how to use nireq, threading, etc. )
*  Accuracy tests for the element to verify against output from algorithm libraries
*  SDL for the element code
*  Sample for element
*  Provide common shared place to share libraries and code
*  Integrate any significant audio pre / post processing kernels in GStreamer independent way (where possible)

#### Pros
*  Single distribution and point of contact for GStreamer analytics plugins.
*  Leverage common enabling and support resources (TCE)
*  Consistent code with video analytics.
*  Easy to update gstreamer elements architecture when required.
*  Consistent interface and structure with video analytics external libraries integration.
*  DL Streamer team focuses on pipeline level integration and optimization
*  Audio IP teams focus on audio processing and model development
*  Audio pre /post processing functions can be reused for non GStreamer frameworks

#### Cons
* Architecture of video and audio analytics tied together.
* DL Streamer team dependent on Audio libraries for release
* Audio team dependent on DL Streamer for enabling

### 2. Audio COE and DL Streamer team develop seperate elements

```mermaid
graph TB
  IntelWovSDK-->GvaAudioEventMeta
  GvaAudioEventMeta
  GvaTensorMeta
  SpeakerIdSDK -->GvaTensorMeta
  OpenVINOInference --> GvaAudioEventMeta
  OpenVINOInference --> GvaTensorMeta
  subgraph "DL Streamer team"
  GvaBaseAudio --> OpenVINOInference
  end
  subgraph "Audio COE"
  GvaAudioElement[AudioElement]
  GvaAudioElement --> IntelWovSDK
  GvaAudioElement --> SpeakerIdSDK
end
```

#### Responsibilities of Audio COE team
*  Work with DL Streamer team on architecture
*  Create element and use standard metadata
*  Provide element code, shared objects required with it.
*  SDL for element and libraries.
*  Create unit tests for element.
*  Create Integration tests for pipeline.
*  Accuracy tests for the element to verify against output from SID library
*  Sample for element.
*  Provide Element at least a week before feature freeze.


#### Responsibilities of DL Streamer team
*  Develop architecture + meta
*  "Gstreamer API" requirements
*  Help in Integrating code and libraries.
*  GStreamer and OpenVINO level optimizations (how to use nireq, threading, etc. )

#### Pros
*  Single team taking care of each element and integration work.

#### Cons
*  Will have multiple audio elements based on model development by multiple teams.
*  Difficult to maintain consistent look and feel with video plugins
*  Duplicate efforts / expertise needed in GStreamer and Audio
*  GStreamer and OpenVINO level optimizations need extra coordination.
*  Process Difference between video and audio elements.

## References

### Audio IP Integration Examples
* https://gitlab.devtools.intel.com/keembay/architecture/blob/master/sid/SpeakerIdentification.pdf

* https://github.com/Elleo/gst-deepspeech/blob/master/src/gstdeepspeech.cc

### Detection by Classification
* http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.323.6003&rep=rep1&type=pdf

* https://arxiv.org/pdf/1612.09089.pdf

* https://dl.acm.org/doi/abs/10.1109/TASLP.2014.2367814

* https://www.researchgate.net/publication/281896814_Spectro-Temporal_Gabor_Filterbank_Features_for_Acoustic_Event_Detection

* https://towardsdatascience.com/real-time-sound-event-classification-83e892cf187e

### Class specific thresholds

* Excerpt from email exchange with Paulo Lopez Meyer

  Threshold handling at the neural network output (scores) is a common practice in order to reduce false negative rates and increase performance robustness when deploying the model for inference into a target application.

  The model we are working with comprises 53 output classes, i.e. audio classification of 53 labels. From all these, we have been working on a subset representing the classes of interest for a sample application: baby crying, dog barking, glass breaking, gunshots, siren, crowd, and speech. We have observed experimentally that training the deep learning model with 53 classes from available data, and afterwards do a post-processing calibration (thresholding the classes of interest, and rejecting all other classes) results in a more generalized model, than training straight with data only from the 7 classes of interest mentioned above, which translates to a more robust model.

  As mentioned above, the thresholding post-calibration is specific to the target application. It is expected, as in our case, to use data that is not reflected in the real life target application; for example, the data used for training were recorded with a different microphone and in a different environment than the application where the model is intended to be deployed. Although we are working on facing this issue at the training level, it is important to consider that there will be differences between the training conditions and the real life application, and the post-processing thresholding provides a flexible mean to adapt to these differences.

  By adding a threshold to each one of the network outputs, we are basically binarizing the likelihood of an audio label being true or not for a given input. Since each one of the outputs are not binarized in nature, we set the thresholds for each class of interest based on the observed behavior over the target application. This means that a calibration is performed after training with a realistic deployment set up, where the outputs of the network are observed with real life audio data in order to place the thresholds of each class of interest in order to maximize the performance and robustness of the system.

* Excerpt from email exchange with Nick Galoppo

  I have so far run into at least one customer use case where class-specific thresholds matter. The customer was dealing with class imbalance.

  The threshold really defines the operating point in the ROC & precision-recall curves, i.e. controlling the trade-off between true positive rate and false positive/sensitivity. I can imagine class-specific threshold  is especially important where there is class imbalance.



# Questions to be answered
1. Can intel optimized coefficient library be used instead of standard feature extractor for other elements ?
   Answer: Probably, but not near term goal.

2. Can audio COE team provide library for energy/signal detection ?
   Answer: Audio CoE has library for speech specific Voice Activity Detection.

# Implications
1. DL Streamer team and Audio CoE to agree on Audio IP interface
1. DL Streamer to take ownwership of GStreamer integration of IntelWoVSDK and Intel SID library
1. Audio CoE / Labs to provide guidance on general audio event detection
1. Audio Coe / Labs to provide speech to text model
1. DL Streamer and Audio CoE product owners to agree on roadmap and integration milestones.
1. DL Streamer team to implement / wrap core audio pre / post processing functions with framework independent data types and methods  
1. Audio element architecture to continue to keep in sync with Video element architecture. (e.g. if Video elements move to supplying bin for better usability / performance Audio elements need to consider as well)
1. DL Streamer gvadetect and gvaclassify model proc handling to be updated to support per class thresholds and specifying a subset of classes. https://rally1.rallydev.com/#/250296390388ud/detail/portfolioitem/feature/385635724888