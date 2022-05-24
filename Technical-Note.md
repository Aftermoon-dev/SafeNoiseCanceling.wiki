# Technical Note

## Application Info
 - Minimum SDK Level 23
 - Kotlin Based
   * Android KTX (https://developer.android.com/kotlin/ktx)
 - Architecture
   * MVP (Model-View-Presenter) Pattern
 - Material Design (https://material.io/develop/android)
 - JetPack
   * ConstrantLayout (https://developer.android.com/jetpack/androidx/releases/constraintlayout)
   * Preference (https://developer.android.com/jetpack/androidx/releases/preference)
   * Navigation (https://developer.android.com/jetpack/androidx/releases/navigation)
   * Room (https://developer.android.com/jetpack/androidx/releases/room)
   * SwipeRefreshLayout (https://developer.android.com/jetpack/androidx/releases/swiperefreshlayout)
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
 - Android Wear (https://developer.android.com/training/wearables)

## Detailed of Key Components
### 1. MVP (Model-View-Presenter)
**MVP pattern** is a design pattern that solves the problem of high coupling between View and Model, which is a problem of MVC patterns that have been frequently used in the past, so that more efficient code can be implemented.

### 2. TensorFlow Lite
[**TensorFlow Lite**](https://www.tensorflow.org/lite) is a framework developed by Google that allows TensorFlow to be used on mobile or IoT devices.

In general, it can be used in devices such as Android, iOS, Raspberry Pi, or microcontroller, which are lower specifications than PCs that run machine learning, and can be used in various fields such as object detection, audio classification, and pose estimation.

This project used this framework to classify audio with Android applications.

During the development process, [TF Lite Task Library](https://www.tensorflow.org/lite/inference_with_metadata/task_library/) was used so that even developers who have knowledge of Android application development but are not familiar with machine learning can easily apply machine learning.

### 3. YAMNet/Classification
[**YAMNet**](https://tfhub.dev/google/yamnet/1) is a Tensorflow model that receives audio Waveform as input and classifies the sound with 521 data learned through [Google AudioSet](https://research.google.com/audioset/).

Existing YAMNet returns three outputs: prediction score, embedding, and Log-Mel Spectagram, but we used a [**YAMNet/classification**](https://tfhub.dev/google/lite-model/yamnet/classification/) model optimized for mobile devices.

Unlike the original model, the model returns only prediction scores, but it is not a big problem because our application requires only prediction scores.

### 4. TensorFlow Lite Model Maker
[**TensorFlow Lite Model Maker**](https://www.tensorflow.org/lite/guide/model_maker) makes TF Lite Model easy to implement using the data set user have.

We obtained data on the voice of subway guidance from the Seoul Metro website and constructed a model that can recognize subway guidance using it.

### 5. Room
[**Room**](https://developer.android.com/jetpack/androidx/releases/room) is a [Android Jetpack](https://developer.android.com/jetpack) Component that solves problems while fully utilizing SQLite by providing an abstraction layer to SQLite, which was frequently used on Android.

Our project was used to provide a function that allows users to check how sounds recorded while using the system were classified.

### 6. ReactiveX
[**ReactiveX**](https://reactivex.io/) is an asynchronous event-based programming library that helps implement Reactive Programming more easily.

In our project, it was used to check the user's Activity changes detected and Current Decibel in the service operating in the background in Activity.

### 7. Google Activity Recognition API
[**Google Activity Recognition API**](https://developers.google.com/location-context/activity-recognition) is It is an API that informs the app when a user detects what Activity while using the device, and our app uses it to determine the threshold of the classification score according to what activity

## Function
### 1. Detecting the Surrounding Dangerous Sound
As the most essential function in our system, we run classification of sounds through [TensorFlow Lite](https://github.com/Aftermoon-dev/SafeNoiseCanceling/wiki/Technical-Note#2-tensorflow-lite) and [YAMNet](https://github.com/Aftermoon-dev/SafeNoiseCanceling/wiki/Technical-Note#3-yamnetclassification).

Among the [521 sounds classifiable on YAMNet](https://github.com/tensorflow/models/blob/master/research/audioset/yamnet/yamnet_class_map.csv), the following are considered dangerous sounds in our team.
1. Shout
2. Yell
3. Screaming
4. Bicycle Bell
5. Vehicle
6. Motor Vehicle (Road)
7. Car
8. Vehicle horn, car horn, honking
9. Toot
10. Car Alarm
11. Skidding
12. Tire squeal
13. Car Passing By
14. Race Car, Auto Racing
15. Truck
16. Air Break
17. Air Horn, Truck Horn
18. Bus
19. Emergency Vehicle
20. Police Car (Siren)
21. Ambulance (Siren)
22. Fire Engine, Fire Truck (Siren)
23. Motorcycle
24. Traffic Noise, Roadway Noise
25. Bicycle
26. Engine
27. Light Engine (High Frequency)
28. Medium Engine (Mid Frequency)
29. Heavy Engine (Low Frequency)
30. Engine Starting
31. Accelerating, revving, vroom
32. Siren
33. Smoke Detector, Smoke Alarm
34. Fire Alarm
35. Drill

Our team set a goal of giving an alarm to the user when the sound is detected and proceeded with the development.

At this time, filtering was applied through two functions to be described below, rather than unconditionally sounding a notification.

If the notification rings even after passing through this filtering, the playing media (music, video, etc.) is forcibly paused, and a notification is sent to the user with a strong siren sound.

In addition, the recognized sound is stored through the [Room Database](https://github.com/Aftermoon-dev/SafeNoiseCanceling/wiki/Technical-Note#4-room) so that the user can check what sound is recognized.

### 2. Control of Sensitivity according to Activity

It is a function that allows the user to determine the minimum score when recognizing sound according to the activities currently being performed.

[Google Activity Recognition API](https://github.com/Aftermoon-dev/SafeNoiseCanceling/wiki/Technical-Note#6-google-activity-recognition-api) supports detection of [8 activities](https://developers.google.com/android/reference/com/google/android/gms/location/DetectedActivity), where we have set up to detect the following activities. 

1. IN_VEHICLE
2. ON_BICYCLE
3. ON_FOOT
4. RUNNING
5. STILL
6. WALKING

When riding a bicycle or running a microphone that is more difficult to look around, it has a relatively low threshold, and when boarding a vehicle or subway, the notification does not need to go off, so it has a very high threshold that is virtually difficult to pass.

In addition, the current activity obtained at this time allowed users to check directly with pictures and text on the main screen of our app.

### 3. Microphone Calibration for Individual Devices

Since our app is available on a variety of Devices, we needed to solve the problem that the amplitude of the microphone may vary for each device's performance.

Therefore, it was implemented to collect and average several maximum amplitudes while recording for 30 seconds in a quiet general environment (home, office, etc.) when running the app, and to recognize sound only when it is more than the number from the formula below.

```
(Average) + (Average * User Threshold)
```

We are using the amplitude obtained through the work by converting it into a decibel for sounds that are relatively easy for users to see.

Decibels collected at the time of service execution allow users to check directly on the main screen along with text that allows users to indirectly know the level of the decibels.

We referred to the [This Repository](https://github.com/wgcv/Sound-decibel-Meter) to convert Amplitude to Decibel.

### 4. Subway Sound Classification Model

We implemented the function by Additionally Learning the Voice Guidance Sound File From Seoul Metro Website on YAMNet using TFLite Model Maker.

The use of the result value of the model was limited to the case where the last action was in the vehicle.

### 5. Control with Wearable Device

We implemented the data of the existing Android app and wearable app to exchange data using the Data Client of Android Wear (https://developer.android.com/training/wearables/data-layer).

When Wear Device transmits Information on whether it is activated to App, App detects it and pauses or resumes automatic recognition.
 