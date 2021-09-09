# Overview of supported models

Here is a set of some pre-trained models that we use for testing. You can take any other models with single input from [Open Model Zoo](https://github.com/opencv/open_model_zoo) and apply them to GStreamer Video Analytics plugins. Model Proc is a `.json` file that describes input and output layers of a model, format and rules for data pre-processing and post-processing.

## Object Detection Models (Intel)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [faster-rcnn-resnet101-coco-sparse-60-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_faster_rcnn_resnet101_coco_sparse_60_0001.html)                               | -                |
| [face-detection-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_adas_0001.html)                               | -                |
| [face-detection-retail-0004](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_retail_0004.html)                                                        | [face-detection-retail-0004.json](../blob/master/samples/model_proc/intel/object_detection/face-detection-retail-0004.json)                |
| [face-detection-retail-0005](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_retail_0005.html)                                                        | -                |
| [face-detection-0200](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_0200.html)                                                        | -                |
| [face-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_0202.html)                                                        | -                |
| [face-detection-0204](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_0204.html)                                                        | -                |
| [face-detection-0205](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_0205.html)                                                        | [face-detection-0205.json](../blob/master/samples/model_proc/intel/object_detection/face-detection-0205.json)                |
| [face-detection-0206](https://docs.openvinotoolkit.org/latest/omz_models_model_face_detection_0206.html)                                                        | [face-detection-0206.json](../blob/master/samples/model_proc/intel/object_detection/face-detection-0206.json)                |
| [person-detection-retail-0002](https://docs.openvinotoolkit.org/latest/omz_models_model_person_detection_retail_0002.html)                              | -                |
| [person-detection-retail-0013](https://docs.openvinotoolkit.org/latest/omz_models_model_person_detection_retail_0013.html)                              | -                |
| [person-detection-0201](https://docs.openvinotoolkit.org/latest/omz_models_model_person_detection_0201.html)                              | -                |
| [person-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_model_person_detection_0202.html)                              | -                |
| [person-detection-0106](https://docs.openvinotoolkit.org/latest/omz_models_model_person_detection_0106.html)                              | -                |
| [pedestrian-detection-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_model_pedestrian_detection_adas_0002.html)                                   | -                |
| [pedestrian-and-vehicle-detector-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_pedestrian_and_vehicle_detector_adas_0001.html) | -                |
| [vehicle-detection-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_detection_adas_0002.html)                                            | [vehicle-detection-adas-0002.json](../blob/master/samples/model_proc/intel/object_detection/vehicle-detection-adas-0002.json)                |
| [vehicle-detection-0200](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_detection_0200.html)                                            | -                |
| [vehicle-detection-0201](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_detection_0201.html)                                            | -                |
| [vehicle-detection-0202](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_detection_0202.html)                                            | -                |
| [person-vehicle-bike-detection-2001](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_2001_description_person_vehicle_bike_detection_2001.html) | -                |
| [person-vehicle-bike-detection-2002](https://docs.openvinotoolkit.org/latest/omz_models_intel_person_vehicle_bike_detection_2001_description_person_vehicle_bike_detection_2002.html) | -                |
| [person-vehicle-bike-detection-2004](https://docs.openvinotoolkit.org/latest/omz_models_model_person_vehicle_bike_detection_2004.html) | [person-vehicle-bike-detection-2004.json](../blob/master/samples/model_proc/intel/object_detection/person-vehicle-bike-detection-2004.json)                |
| [person-vehicle-bike-detection-crossroad-0078](https://docs.openvinotoolkit.org/latest/omz_models_model_person_vehicle_bike_detection_crossroad_0078.html) | [person-vehicle-bike-detection-crossroad-0078.json](../blob/master/samples/model_proc/intel/object_detection/person-vehicle-bike-detection-crossroad-0078.json)                |
| [person-vehicle-bike-detection-crossroad-1016](https://docs.openvinotoolkit.org/latest/omz_models_model_person_vehicle_bike_detection_crossroad_1016.html) | -                |
| [vehicle-license-plate-detection-barrier-0106](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_license_plate_detection_barrier_0106.html)                                    | [vehicle-license-plate-detection-barrier-0106.json](../blob/master/samples/model_proc/intel/object_detection/vehicle-license-plate-detection-barrier-0106.json)                |
| [yolo-v2-ava-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v2_ava_0001.html) | [yolo-v2-ava-0001.json](../blob/master/samples/model_proc/intel/object_detection/yolo-v2-ava-0001.json) |
| [yolo-v2-tiny-ava-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v2_tiny_ava_0001.html) | [yolo-v2-tiny-ava-0001.json](../blob/master/samples/model_proc/intel/object_detection/yolo-v2-tiny-ava-0001.json) |
| [yolo-v2-tiny-vehicle-detection-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v2_tiny_vehicle_detection_0001.html) | [yolo-v2-tiny-vehicle-detection-0001.json](../blob/master/samples/model_proc/intel/object_detection/yolo-v2-tiny-vehicle-detection-0001.json) |

## Object Detection Models (Public)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [Faster-RCNN](https://docs.openvinotoolkit.org/latest/omz_models_model_faster_rcnn_resnet50_coco.html) | [faster-rcnn-coco.json](../blob/master/samples/model_proc/public/object_detection/faster-rcnn-coco.json) |
| [SSD300](https://docs.openvinotoolkit.org/latest/omz_models_model_ssd300.html) | -                |
| [SSD512](https://docs.openvinotoolkit.org/latest/omz_models_model_ssd512.html) | [ssd512.json](../blob/master/samples/model_proc/public/object_detection/ssd512.json)                |
| [MobileNet SSD](https://docs.openvinotoolkit.org/latest/omz_models_model_mobilenet_ssd.html) | [mobilenet-ssd.json](../blob/master/samples/model_proc/public/object_detection/mobilenet-ssd.json) |
| [YOLOv2](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v2_tf.html) | [yolo-v2-tf.json](../blob/master/samples/model_proc/public/object_detection/yolo-v2-tf.json) |
| [YOLOv2Tiny](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v2_tiny_tf.html) | [yolo-v2-tiny-tf.json](../blob/master/samples/model_proc/public/object_detection/yolo-v2-tiny-tf.json) |
| [YOLOv3](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v3_tf.html) | [yolo-v3-tf.json](../blob/master/samples/model_proc/public/object_detection/yolo-v3-tf.json) |
| [YOLOv3Tiny](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v3_tiny_tf.html) | [yolo-v3-tiny-tf.json](../blob/master/samples/model_proc/public/object_detection/yolo-v3-tiny-tf.json) |
| [YOLOv4](https://docs.openvinotoolkit.org/latest/omz_models_model_yolo_v4_tf.html) | [yolo-v4-tf.json](../blob/master/samples/model_proc/public/object_detection/yolo-v4-tf.json) |
| [efficientdet-d0-tf](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientdet_d0_tf.html) | [efficientdet-d0-tf.json](../blob/master/samples/model_proc/public/object_detection/efficientdet-d0-tf.json) |
| [efficientdet-d1-tf](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientdet_d1_tf.html) | [efficientdet-d1-tf.json](../blob/master/samples/model_proc/public/object_detection/efficientdet-d1-tf.json) |

## Object Recognition Models (Intel)

| Model Name                                                                                                                                                                                      | Model Proc  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |
| [age-gender-recognition-retail-0013](https://docs.openvinotoolkit.org/latest/omz_models_model_age_gender_recognition_retail_0013.html)                                                                    | [age-gender-recognition-retail-0013.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/age-gender-recognition-retail-0013.json)                |
| [head-pose-estimation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_head_pose_estimation_adas_0001.html)                                                                | -                |
| [license-plate-recognition-barrier-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_license_plate_recognition_barrier_0001.html)                                           | [license-plate-recognition-barrier-0001.json](../blob/master/samples/model_proc/intel/optical_character_recognition/license-plate-recognition-barrier-0001.json)                |
| [vehicle-attributes-recognition-barrier-0039](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_attributes_recognition_barrier_0039.html)                                 | [vehicle-attributes-recognition-barrier-0039.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/vehicle-attributes-recognition-barrier-0039.json)                |
| [vehicle-attributes-recognition-barrier-0042](https://docs.openvinotoolkit.org/latest/omz_models_model_vehicle_attributes_recognition_barrier_0042.html)                                 | [vehicle-attributes-recognition-barrier-0039.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/vehicle-attributes-recognition-barrier-0039.json)                |
| [emotions-recognition-retail-0003](https://docs.openvinotoolkit.org/latest/omz_models_model_emotions_recognition_retail_0003.html)                                                         | [emotions-recognition-retail-0003.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/emotions-recognition-retail-0003.json)                |
| [landmarks-regression-retail-0009](https://docs.openvinotoolkit.org/latest/omz_models_model_landmarks_regression_retail_0009.html)                                                          | [landmarks-regression-retail-0009.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/landmarks-regression-retail-0009.json)                |
| [facial-landmarks-35-adas-0002](https://docs.openvinotoolkit.org/latest/omz_models_model_facial_landmarks_35_adas_0002.html)                                     | -                |
| [person-attributes-recognition-crossroad-0230](https://docs.openvinotoolkit.org/latest/omz_models_model_person_attributes_recognition_crossroad_0230.html)  | [person-attributes-recognition-crossroad-0230.json](../blob/master/samples/model_proc/intel/object_attribute_estimation/person-attributes-recognition-crossroad-0230.json)                |
| [resnet50-binary-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_resnet50_binary_0001.html) | [resnet50-binary-0001.json](../blob/master/samples/model_proc/intel/classification/resnet50-binary-0001.json) |

## Object Recognition Models (Public)

| Model Name                                                                                                                                                                                      | Model Proc  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |
| [efficientnet-b0](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b0.html) | [efficientnet-b0.json](../blob/master/samples/model_proc/public/classification/efficientnet-b0.json) |
| [efficientnet-b0-pytorch](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b0_pytorch.html) | [efficientnet-b0-pytorch.json](../blob/master/samples/model_proc/public/classification/efficientnet-b0-pytorch.json) |
| [efficientnet-b0_auto_aug](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b0_auto_aug.html) | [efficientnet-b0_auto_aug.json](../blob/master/samples/model_proc/public/classification/efficientnet-b0_auto_aug.json) |
| [efficientnet-b5](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b5.html) | [efficientnet-b5.json](../blob/master/samples/model_proc/public/classification/efficientnet-b5.json) |
| [efficientnet-b5-pytorch](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b5_pytorch.html) | [efficientnet-b5-pytorch.json](../blob/master/samples/model_proc/public/classification/efficientnet-b5-pytorch.json) |
| [efficientnet-b7-pytorch](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b7_pytorch.html) | [efficientnet-b7-pytorch.json](../blob/master/samples/model_proc/public/classification/efficientnet-b7-pytorch.json) |
| [efficientnet-b7_auto_aug](https://docs.openvinotoolkit.org/latest/omz_models_model_efficientnet_b7_auto_aug.html) | [efficientnet-b7_auto_aug.json](../blob/master/samples/model_proc/public/classification/efficientnet-b7_auto_aug.json) |
| [mobilenet-v2-1.0-224](https://docs.openvinotoolkit.org/latest/omz_models_model_mobilenet_v2_1_0_224.html) | [mobilenet-v2-1.0-224.json](../blob/master/samples/model_proc/public/classification/mobilenet-v2-1.0-224.json) |
| [resnet-18-pytorch](https://docs.openvinotoolkit.org/latest/omz_models_model_resnet_18_pytorch.html) | [resnet-18-pytorch.json](../blob/master/samples/model_proc/public/classification/resnet-18-pytorch.json) |
| [resnet-50-tf](https://docs.openvinotoolkit.org/latest/omz_models_model_resnet_50_tf.html) | [resnet-50-tf.json](../blob/master/samples/model_proc/public/classification/resnet-50-tf.json) |

## Sound Classification Models (Public)


| Model Name                                                                                                                                                                                      | Model Proc  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------- |
| [aclnet](https://docs.openvinotoolkit.org/latest/omz_models_intel_age_gender_recognition_retail_0013_description_age_gender_recognition_retail_0013.html)                                                                    | [aclnet.json](../blob/master/samples/model_proc/public/sound_classification/aclnet.json)                |

## Object Detection and Recognition Models (ONNX Model Zoo)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [YOLOv2](https://github.com/onnx/models/tree/master/vision/object_detection_segmentation/yolov2-coco) | [yolov2-coco-9.json](../blob/master/samples/model_proc/onnx/yolov2-coco-9.json) |
| [YOLOv2 Tiny](https://github.com/onnx/models/tree/master/vision/object_detection_segmentation/tiny-yolov2) | [tinyyolov2-8.json](../blob/master/samples/model_proc/onnx/tinyyolov2-8.json) |
| [MobileNet](https://github.com/onnx/models/tree/master/vision/classification/mobilenet) | [mobilenetv2-7.json](../blob/master/samples/model_proc/onnx/mobilenetv2-7.json) |
| [FER+ Emotion Recognition](https://github.com/onnx/models/tree/master/vision/body_analysis/emotion_ferplus) | [emotion-ferplus-8.json](../blob/master/samples/model_proc/onnx/emotion-ferplus-8.json) |


# Overview of supported models for preview features

Support for the models below is only available on the [preview/segmentation](https://github.com/openvinotoolkit/dlstreamer_gst/tree/preview/segmentation) branch.

## Semantic Segmentation Models (Intel)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [road-segmentation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_road_segmentation_adas_0001.html) | [road-segmentation-adas-0001.json](../blob/preview/segmentation/samples/model_proc/road-segmentation-adas-0001.json) |
| [semantic-segmentation-adas-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_semantic_segmentation_adas_0001.html) | [semantic-segmentation-adas-0001.json](../blob/preview/segmentation/samples/model_proc/semantic-segmentation-adas-0001.json) |
| [icnet-camvid-ava-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_icnet_camvid_ava_0001.html) | [icnet-camvid-ava-0001.json](../blob/preview/segmentation/samples/model_proc/icnet-camvid-ava-0001.json) |

## Instance Segmentation Models (Intel)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [instance-segmentation-security-0083](https://docs.openvinotoolkit.org/2021.2/omz_models_intel_instance_segmentation_security_0083_description_instance_segmentation_security_0083.html) | [instance-segmentation-security-0083.json](../blob/preview/segmentation/samples/model_proc/instance-segmentation-security-0083.json) |
| [instance-segmentation-security-1025](https://docs.openvinotoolkit.org/2021.2/omz_models_intel_instance_segmentation_security_1025_description_instance_segmentation_security_1025.html) | [instance-segmentation-security-1025.json](../blob/preview/segmentation/samples/model_proc/instance-segmentation-security-1025.json) |

## Text Detection Models (Intel)

| Model Name                                                                                                                                                                          | Model Proc |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |--------------------- |
| [text-detection-0003](https://docs.openvinotoolkit.org/latest/omz_models_model_text_detection_0003.html) | [text-detection-0003.json](../blob/preview/segmentation/samples/model_proc/text-detection-0003.json) |
| [horizontal-text-detection-0001](https://docs.openvinotoolkit.org/latest/omz_models_model_horizontal_text_detection_0001.html) | [horizontal-text-detection-0001.json](../blob/master/samples/model_proc/intel/object_detection/horizontal-text-detection-0001.json) |
