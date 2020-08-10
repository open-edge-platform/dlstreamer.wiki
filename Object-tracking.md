# Object tracking types
Object tracking element *gvatrack* typically inserted into video analytics pipeline right after object detection model and can work in these different modes as specified by property *tracking-type*:
1. tracking-type=**zero-term**. The zero-term algorithm tracks object based on object detection (gvadetect) running every frame. Besides bounding box position, this algorithms also takes into account how simular is image data between object in current and previous frames.
2. tracking-type=**short-term**. In short term tracking, an object is added at the moment it was detected first time by *gvadetect*, then *gvatack* tracks it with consecutive input frames and generates new bounding box position. The object detection should still redetect existent and new objects periodically, it's recommended to set *every-nth-frame* property in *gvadetect* element to value between 10 and 20, i.e pass to *gvatrack* updated bounding box list every 10-20 frames.
3. tracking-type=**zero-term-imageless**. This type is almost the same as **zero-term**. The difference is that **zero-term-imageless** does not analyze the image, only ROI coordinates are taken into account.
4. tracking-type=**short-term-imageless**. This type is almost the same as **short-term**. The difference is that **short-term-imageless** does not analyze the image, only ROI coordinates are taken into account. The detection period (*every-nth-frame* property in *gvadetect* element) is recommended to be not more than 100ms for reasonable accuracy

# Object unique ID
All object tracking types assign unique ID to objects on current frame and store the ID in GstVideoRegionOfInterestMeta under parameter "object_id" and integer attribute "id".

The ID could be accessed simular to the following utility function
```
boolean get_object_id(GstVideoRegionOfInterestMeta *meta, int *id) {
    GstStructure *object_id = gst_video_region_of_interest_meta_get_param(meta, "object_id");
    return object_id != 0 && gst_structure_get_int(object_id, "id", id);
}
```

# Object tracking usage
The object tracking can serve one or both of the following needs
1.	Improve performance by running inference (on object detection or classification models) less frequently
2.	Build object trajectory across multiple frames
## 1. Performance
1. Object detection: the object tracker allows to reduce object detection frequency by setting every-nth-frame in gvadetect element. For example, every-nth-frame=10 instructs gvadetect to run object detection every 10th frame, while object tracking will track objects next 9 frames, until object detection executed again.
2.	Object classification: if some object was classified on one of frames, application may skip classification of this object on next frames. For example face detection pipeline with 3 classification models
(a) Age and gender,
(b) Emotion,
(c) Landmark points,
application may decide to run age and gender classification once several seconds, emotion classification twice a second, landmark points detection every frame.
## 2. Object trajectory
Most object detection models executed independently on each frame.
The object tracker assigns unique id for each object and helps to track objects between frames as required by use cases such as traffic management, surveillance and others.
