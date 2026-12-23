# This file tracks which TensorFlow Lite models need to be downloaded
# Download these models and place them in assets/models/

## Object Detection Model (MobileNet SSD)
# Size: ~4 MB
# Download from: https://storage.googleapis.com/download.tensorflow.org/models/tflite/coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip
# Or from TensorFlow Hub: https://tfhub.dev/tensorflow/lite-model/ssd_mobilenet_v1/1/metadata/2
# Save as: assets/models/ssd_mobilenet.tflite

## Face Recognition Model (MobileFaceNet)  
# Size: ~1 MB
# Download from: https://github.com/sirius-ai/MobileFaceNet_TF
# Save as: assets/models/mobilefacenet.tflite

## Personal Object Feature Extractor (MobileNet V2 Features)
# Size: ~8 MB
# Download from: https://tfhub.dev/google/imagenet/mobilenet_v2_100_224/feature_vector/4
# (Convert to TFLite or download pre-converted)
# Save as: assets/models/mobilenet_v2_features.tflite

## Instructions:
# 1. Download the models from the links above
# 2. Extract and rename to the specified filenames
# 3. Place in the assets/models/ directory
# 4. Run: flutter pub get
# 5. Run: flutter run
