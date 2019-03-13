# Overview of supported models

Here is a set of pre-trained models that we use for testing.

## Object Detection Models

Several detection models can be used to detect a set of the most popular
objects - for example, faces, people, vehicles. Most of the networks are
SSD-based and provide reasonable accuracy/performance trade-offs. Networks that
detect the same types of objects (for example, `face-detection-adas-0001` and
`face-detection-retail-0004`) provide a choice for higher accuracy/wider
applicability at the cost of slower performance, so you can expect a "bigger"
network to detect objects of the same type better.

| Model Name                                                                                                                                                                          | Complexity (GFLOPs)  | Size (Mp)  | Face  | Person  | Vehicle  | Bike  | License plate  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |----------- |------ |-------- |--------- |------ |--------------- |
| [face-detection-adas-0001](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_detection_face_pruned_mobilenet_reduced_ssd_shared_weights_caffe_desc_face_detection_adas_0001.html)                               | 2.835                | 1.053      | X     |         |          |       |                |
| [face-detection-retail-0004](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_detection_face_sqnet10modif_ssd_0004_caffe_desc_face_detection_retail_0004.html)                                                        | 1.067                | 0.588      | X     |         |          |       |                |
| [face-person-detection-retail-0002](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_detection_face_pedestrian_rmnet_ssssd_2heads_0002_caffe_desc_face_person_detection_retail_0002.html)                              | 2.757                | 0.791      | X     | X       |          |       |                |
| [person-detection-retail-0013](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_detection_pedestrian_rmnet_ssd_0013_caffe_desc_person_detection_retail_0013.html)                                                      | 2.300                | 0.723      |       | X       |          |       |                |
| [pedestrian-detection-adas-0002](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_detection_pedestrian_mobilenet_reduced_ssd_caffe_desc_pedestrian_detection_adas_0002.html)                                   | 2.836                | 1.165      |       | X       |          |       |                |
| [pedestrian-and-vehicle-detector-adas-0001](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_detection_pedestrian_and_vehicle_mobilenet_reduced_ssd_caffe_desc_pe1dd10d582cd5f94db32d33a85c5fd402.html) | 3.974                | 1.650      |       | X       | X        |       |                |
| [vehicle-detection-adas-0002](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_detection_vehicle_mobilenet_reduced_ssd_caffe_desc_vehicle_detection_adas_0002.html)                                            | 2.798                | 1.079      |       |         | X        |       |                |
| [person-vehicle-bike-detection-crossroad-0078](https://docs.openvinotoolkit.org/R5/_docs_Security_object_detection_crossroad_0078_caffe_desc_person_vehicle_bike_detection_crossroad_0078.html)                               | 3.964                | 1.178      |       | X       | X        | X     |                |
| [vehicle-license-plate-detection-barrier-0106](https://docs.openvinotoolkit.org/R5/_docs_Security_object_detection_barrier_0106_tf_desc_vehicle_license_plate_detection_barrier_0106.html)                                    | 0.349                | 0.634      |       |         | X        |       | X              |

## Object Recognition Models

Object recognition models are used for classification, regression, and character
recognition. Use these networks after a respective detector (for example,
Age/Gender recognition after Face Detection).

| Model Name                                                                                                                                                                                      | Complexity (GFLOPs)  | Size (Mp)  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |----------- |
| [age-gender-recognition-retail-0013](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_attributes_age_gender_caffe_desc_age_gender_recognition_retail_0013.html)                                                                    | 0.094                | 2.138      |
| [head-pose-estimation-adas-0001](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_attributes_headpose_vanilla_cnn_desc_head_pose_estimation_adas_0001.html)                                                                | 0.105                | 1.911      |
| [license-plate-recognition-barrier-0001](https://docs.openvinotoolkit.org/R5/_docs_Security_optical_character_recognition_license_plate_caffe_desc_license_plate_recognition_barrier_0001.html)                                           | 0.328                | 1.218      |
| [vehicle-attributes-recognition-barrier-0039](https://docs.openvinotoolkit.org/R5/_docs_Security_object_attributes_vehicle_resnet10_update_1_caffe_desc_vehicle_attributes_recognition_barrier_0039.html)                                 | 0.126                | 0.626      |
| [emotions-recognition-retail-0003](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_attributes_emotions_recognition_0003_caffe_desc_emotions_recognition_retail_0003.html)                                                         | 0.126                | 2.483      |
| [landmarks-regression-retail-0009](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_attributes_landmarks_regression_0009_onnx_desc_landmarks_regression_retail_0009.html)                                                          | 0.021                | 0.191      |
| [facial-landmarks-35-adas-0001](https://docs.openvinotoolkit.org/R5/_docs_Transportation_object_attributes_facial_landmarks_custom_35_facial_landmarks_caffe_desc_facial_landmarks_35_adas_0001.html)                                     | 0.042                | 4.595      |
| [person-attributes-recognition-crossroad-0200](https://docs.openvinotoolkit.org/R5/_docs_Security_object_attributes_pedestrian_person_attributes_recognition_crossroad_0200_onnx_de02598a069f6e7bd67a8d352df43eaca0.html)  | 0.174                | 0.735      |

## Reidentification Models


Precise tracking of objects in a video is a common application of Computer
Vision (for example, for people counting). It is often complicated by a set of
events that can be described as a "relatively long absence of an object". For
example, it can be caused by occlusion or out-of-frame movement. In such cases,
it is better to recognize the object as "seen before" regardless of its current
position in an image or the amount of time passed since last known position.

The following networks can be used in such scenarios. They take an image of a
person and evaluate an embedding - a vector in high-dimensional space that
represents an appearance of this person. This vector can be used for further
evaluation: images that correspond to the same person will have embedding
vectors that are "close" by L2 metric (Euclidean distance).

There are multiple models that provide various trade-offs between performance
and accuracy (expect a bigger model to perform better).

| Model Name                                                                                                                                              | Complexity (GFLOPs)  | Size (Mp)  | Pairwise accuracy |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |----------- |------------------ |
| [face-reidentification-retail-0095](https://docs.openvinotoolkit.org/R5/_docs_Retail_object_reidentification_face_mobilenet_based_onnx_0095_desc_face_reidentification_retail_0095.html)          | 0.588                | 1.107      | 99.33%            |

