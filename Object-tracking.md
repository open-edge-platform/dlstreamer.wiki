 * 
 * ObjectTracker can run in three different ways as TrackingType defines.
 * @n
 * In long term tracking, an object is added at the beginning, and the object is tracked with consecutive input frames.
 * User doesn't need to update manually the object's information.
 * Long term tracking takes relatively long time to track objects.
 * @n
 * In short term tracking, an object is added at the beginning, and the object is tracked with consecutive input frames.
 * Difference against long term tracking is that user should update the object's information periodically.
 * It is recommended to update the tracked object's information for every 10-20 frames.
 * Since short term tracking assumes that user update correct information of the object frequently, amount of computation is less than long term tracking.
 * Therefore, if you are able to run your detector continuously, it would be better to use short term tracking type.
 * On the other hand, if your detector is executed only one time for any reason, long term trcking type should be taken.
 * @n
 * Zero term tracking can be thought as association between a detected object and tracked object.
 * Detected objects should always be added when Trace method is invoked.
 * For each frame, detected objects are mapped tracked objects with this tracking type, which enables ID tracking of detected objects.