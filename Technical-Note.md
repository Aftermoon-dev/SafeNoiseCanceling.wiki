# Technical Note

## Application Info
 - Minimum SDK Level 23
 - Kotlin Based
 - Architecture
   * MVP (Model-View-Presenter) Pattern
 - JetPack
   * Room (https://developer.android.com/jetpack/androidx/releases/room)
 - TensorFlow Lite 
   * TF Lite Support Task Library (Audio Task) (https://github.com/tensorflow/tflite-support)
   * YAMNet (https://tfhub.dev/google/lite-model/yamnet/classification/tflite/1)
 - ReactiveX 
   * RxJava (https://github.com/ReactiveX/RxJava)
   * RxAndroid (https://github.com/ReactiveX/RxAndroid)
   * RxKotlin (https://github.com/ReactiveX/RxKotlin)
 - TedPermission (https://github.com/ParkSangGwon/TedPermission)
 - Google Activity Recognition API (https://developers.google.com/location-context/activity-recognition)
 - Material Dialogs (https://github.com/afollestad/material-dialogs)

## Detailed of Key Components
### 1. MVP (Model-View-Presenter)
**MVP pattern** is a design pattern that solves the problem of high coupling between View and Model, which is a problem of MVC patterns that have been frequently used in the past, so that more efficient code can be implemented.

### 2. Tensorflow Lite
[**TensorFlow Lite**](https://www.tensorflow.org/lite) is a framework developed by Google that allows TensorFlow to be used on mobile or IoT devices.

In general, it can be used in devices such as Android, iOS, Raspberry Pi, or microcontroller, which are lower specifications than PCs that spin machine learning, and can be used in various fields such as object detection, audio classification, and pose estimation.

This project used this framework to classify audio with Android applications.

During the development process, [TF Lite Task Library](https://www.tensorflow.org/lite/inference_with_metadata/task_library/) was used so that even developers who have knowledge of Android application development but are not familiar with machine learning can easily apply machine learning.

### 3. YAMNet/Classification
[**YAMNet**](https://tfhub.dev/google/yamnet/1) is a Tensorflow model that receives audio Waveform as input and classifies the sound with 521 data learned through [Google AudioSet](https://research.google.com/audioset/).

Existing YAMNet returns three outputs: prediction score, embedding, and Log-Mel Spectagram, but we used a [**YAMNet/classification**](https://tfhub.dev/google/lite-model/yamnet/classification/) model optimized for mobile devices.

Unlike the original model, the model returns only prediction scores, but it is not a big problem because our application requires only prediction scores.

### 4. Room
[**Room**](https://developer.android.com/jetpack/androidx/releases/room) is a [Android Jetpack](https://developer.android.com/jetpack) Component that solves problems while fully utilizing SQLite by providing an abstraction layer to SQLite, which was frequently used on Android.

Our project was used to provide a function that allows users to check how sounds recorded while using the system were classified.

### 5. ReactiveX
[**ReactiveX**](https://reactivex.io/) is an asynchronous event-based programming library that helps implement Reactive Programming more easily.

In our project, it was used to check the user's behavior changes detected in the service operating in the background in Activity.

### 6. Google Activity Recognition API
[**Google Activity Recognition API**](https://developers.google.com/location-context/activity-recognition) is It is an API that informs the app when a user detects what behavior he or she does while using the device, and our app uses it to determine the threshold of the classification score according to what behavior he or she does.

## Function
### 1. Detecting the Surrounding Sound

### 2. Control of Sensitivity according to Activity

### 3. Microphone Calibration for Individual Devices
 