# Overview of supported models

Here is a set of some pre-trained models that we use for testing. You can take any other models with single input from [Open Model Zoo](https://github.com/opencv/open_model_zoo) and apply them to GStreamer Video Analytics plugins. Model Proc is a `.json` file that describes input and output layers of a model, format and rules for data pre-processing and post-processing.

## Object Detection Models (Open Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [faster-rcnn-resnet101-coco-sparse-60-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_faster_rcnn_resnet101_coco_sparse_60_0001_description_faster_rcnn_resnet101_coco_sparse_60_0001.html)                               | -                |
| [face-detection-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_adas_0001_description_face_detection_adas_0001.html)                               | -                |
| [face-detection-retail-0004](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_retail_0004_description_face_detection_retail_0004.html)                                                        | [face-detection-retail-0004](../blob/master/samples/model_proc/face-detection-retail-0004.json)                |
| [face-detection-retail-0005](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_retail_0005_description_face_detection_retail_0005.html)                                                        | -                |
| [face-detection-0200](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_0200_description_face_detection_0200.html)                                                        | -                |
| [face-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_0200_description_face_detection_0202.html)                                                        | -                |
| [face-detection-0204](https://docs.openvinotoolkit.org/latest/omz_models_intel_face_detection_0200_description_face_detection_0204.html)                                                        | -                |
| [person-detection-retail-0002](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_detection_retail_0002_description_person_detection_retail_0002.html)                              | -                |
| [person-detection-retail-0013](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_detection_retail_0013_description_person_detection_retail_0013.html)                              | -                |
| [person-detection-0201](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_detection_0201_description_person_detection_0201.html)                              | -                |
| [person-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_detection_0201_description_person_detection_0202.html)                              | -                |
| [person-detection-0106](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_detection_0106_description_person_detection_0106.html)                              | -                |
| [pedestrian-detection-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_intel_pedestrian_detection_adas_0002_description_pedestrian_detection_adas_0002.html)                                   | -                |
| [pedestrian-and-vehicle-detector-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_pedestrian_and_vehicle_detector_adas_0001_description_pedestrian_and_vehicle_detector_adas_0001.html) | -                |
| [vehicle-detection-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_detection_adas_0002_description_vehicle_detection_adas_0002.html)                                            | -                |
| [vehicle-detection-0200](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_detection_0200_description_vehicle_detection_0200.html)                                            | -                |
| [vehicle-detection-0201](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_detection_0200_description_vehicle_detection_0201.html)                                            | -                |
| [vehicle-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_detection_0200_description_vehicle_detection_0202.html)                                            | -                |
| [person-vehicle-bike-detection-2001](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_2001_description_person_vehicle_bike_detection_2001.html) | -                |
| [person-vehicle-bike-detection-2002](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_2001_description_person_vehicle_bike_detection_2002.html) | -                |
| [person-vehicle-bike-detection-crossroad-0078](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_crossroad_0078_description_person_vehicle_bike_detection_crossroad_0078.html) | [person-vehicle-bike-detection-crossroad-0078.json](../blob/master/samples/model_proc/person-vehicle-bike-detection-crossroad-0078.json)                |
| [person-vehicle-bike-detection-crossroad-1016](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_crossroad_1016_description_person_vehicle_bike_detection_crossroad_1016.html) | -                |
| [vehicle-license-plate-detection-barrier-0106](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_license_plate_detection_barrier_0106_description_vehicle_license_plate_detection_barrier_0106.html)                                    | [vehicle-license-plate-detection-barrier-0106.json](../blob/master/samples/model_proc/vehicle-license-plate-detection-barrier-0106.json)                |

## Object Detection Models (Public)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| Faster-RCNN | [faster-rcnn-coco.json](../blob/master/samples/model_proc/faster-rcnn-coco.json) |
| [SSD300](https://docs.openvinotoolkit.org/latest/omz_models_public_ssd300_ssd300.html) | -                |
| [SSD512](https://docs.openvinotoolkit.org/latest/omz_models_public_ssd512_ssd512.html) | [ssd512.json](../blob/master/samples/model_proc/ssd512.json)                |
| MobileNet SSD | [mobilenet-ssd.json](../blob/master/samples/model_proc/mobilenet-ssd.json) |
| YOLOv2 | [yolo-v2-tf.json](../blob/master/samples/model_proc/yolo-v2-tf.json) |
| YOLOv2Tiny | [yolo-v2-tiny-tf.json](../blob/master/samples/model_proc/yolo-v2-tiny-tf.json) |
| YOLOv3 | [yolo-v3-tf.json](../blob/master/samples/model_proc/yolo-v3-tf.json) |
| YOLOv3Tiny | [yolo-v3-tiny.json](../blob/master/samples/model_proc/yolo-v3-tiny.json) |
| YOLOv4 | [yolo-v4-tf.json](../blob/master/samples/model_proc/yolo-v4-tf.json) |



## Object Recognition Models (Open Model Zoo)

| Model Name                                                                                                                                                                                      | Model Proc  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |
| [age-gender-recognition-retail-0013](https://docs.openvinotoolkit.org/latest/omz_models_intel_age_gender_recognition_retail_0013_description_age_gender_recognition_retail_0013.html)                                                                    | [age-gender-recognition-retail-0013.json](../blob/master/samples/model_proc/age-gender-recognition-retail-0013.json)                |
| [head-pose-estimation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_head_pose_estimation_adas_0001_description_head_pose_estimation_adas_0001.html)                                                                | -                |
| [license-plate-recognition-barrier-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_license_plate_recognition_barrier_0001_description_license_plate_recognition_barrier_0001.html)                                           | [license-plate-recognition-barrier-0001.json](../blob/master/samples/model_proc/license-plate-recognition-barrier-0001.json)                |
| [vehicle-attributes-recognition-barrier-0039](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_attributes_recognition_barrier_0039_description_vehicle_attributes_recognition_barrier_0039.html)                                 | [vehicle-attributes-recognition-barrier-0039.json](../blob/master/samples/model_proc/vehicle-attributes-recognition-barrier-0039.json)                |
| [vehicle-attributes-recognition-barrier-0042](https://docs.openvinotoolkit.org/latest/omz_models_intel_vehicle_attributes_recognition_barrier_0042_description_vehicle_attributes_recognition_barrier_0042.html)                                 | [vehicle-attributes-recognition-barrier-0039.json](../blob/master/samples/model_proc/vehicle-attributes-recognition-barrier-0039.json)                |
| [emotions-recognition-retail-0003](https://docs.openvinotoolkit.org/latest/omz_models_intel_emotions_recognition_retail_0003_description_emotions_recognition_retail_0003.html)                                                         | [emotions-recognition-retail-0003.json](../blob/master/samples/model_proc/emotions-recognition-retail-0003.json)                |
| [landmarks-regression-retail-0009](https://docs.openvinotoolkit.org/latest/omz_models_intel_landmarks_regression_retail_0009_description_landmarks_regression_retail_0009.html)                                                          | [landmarks-regression-retail-0009.json](../blob/master/samples/model_proc/landmarks-regression-retail-0009.json)                |
| [facial-landmarks-35-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_intel_facial_landmarks_35_adas_0002_description_facial_landmarks_35_adas_0002.html)                                     | -                |
| [person-attributes-recognition-crossroad-0230](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_attributes_recognition_crossroad_0230_description_person_attributes_recognition_crossroad_0230.html)  | [person-attributes-recognition-crossroad-0230.json](../blob/master/samples/model_proc/person-attributes-recognition-crossroad-0230.json)                |

## Object Detection and Recognition Models (ONNX Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [YOLOv2](https://github.com/onnx/models/tree/master/vision/object_detection_segmentation/yolov2-coco) | [yolov2-coco-9.json](../blob/master/samples/model_proc/onnx/yolov2-coco-9.json) |
| [YOLOv2 Tiny](https://github.com/onnx/models/tree/master/vision/object_detection_segmentation/tiny-yolov2) | [tinyyolov2-8.json](../blob/master/samples/model_proc/onnx/tinyyolov2-8.json) |
| [MobileNet](https://github.com/onnx/models/tree/master/vision/classification/mobilenet) | [mobilenetv2-7.json](../blob/master/samples/model_proc/onnx/mobilenetv2-7.json) |
| [FER+ Emotion Recognition](https://github.com/onnx/models/tree/master/vision/body_analysis/emotion_ferplus) | [emotion-ferplus-8.json](../blob/master/samples/model_proc/onnx/emotion-ferplus-8.json) |


# Overview of supported models for preview features

Support for the models below is only available on the [preview/segmentation](https://github.com/openvinotoolkit/dlstreamer_gst/tree/preview/segmentation) branch.

## Semantic Segmentation Models (Open Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [road-segmentation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_road_segmentation_adas_0001_description_road_segmentation_adas_0001.html) | [road-segmentation-adas-0001.json](../blob/preview/segmentation/samples/model_proc/road-segmentation-adas-0001.json) |
| [semantic-segmentation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_semantic_segmentation_adas_0001_description_semantic_segmentation_adas_0001.html) | [semantic-segmentation-adas-0001.json](../blob/preview/segmentation/samples/model_proc/semantic-segmentation-adas-0001.json) |
| [icnet-camvid-ava-0001](https://docs.openvinotoolkit.org/latest/omz_models_intel_icnet_camvid_ava_0001_description_icnet_camvid_ava_0001.html) | [icnet-camvid-ava-0001.json](../blob/preview/segmentation/samples/model_proc/icnet-camvid-ava-0001.json) |

## Instance Segmentation Models (Open Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [instance-segmentation-security-0083](https://docs.openvinotoolkit.org/2021.2/omz_models_intel_instance_segmentation_security_0083_description_instance_segmentation_security_0083.html) | [instance-segmentation-security-0083.json](../blob/preview/segmentation/samples/model_proc/instance-segmentation-security-0083.json) |
| [instance-segmentation-security-1025](https://docs.openvinotoolkit.org/2021.2/omz_models_intel_instance_segmentation_security_0083_description_instance_segmentation_security_0083.html) | [instance-segmentation-security-1025.json](../blob/preview/segmentation/samples/model_proc/instance-segmentation-security-1025.json) |

## Text Detection Models (Open Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [text-detection-0003](https://docs.openvinotoolkit.org/latest/omz_models_intel_text_detection_0003_description_text_detection_0003.html) | [text-detection-0003.json](../blob/preview/segmentation/samples/model_proc/text-detection-0003.json) |
