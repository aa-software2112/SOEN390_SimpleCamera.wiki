# Table of Contents

* [Architecture Layer Diagram](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#development-view-41-architectural-view-model)
* [Activities](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#activities)
* [Receivers](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#receivers)
* [Views](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#views)
* [Implementations](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#implementations)
* [Helpers](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Architecture#helpers)

The following includes the architecture recovered from the Simple Camera Android application as well as the changes made to the architecture by our team.

The Architectural Layer Diagram gives a high level understanding of the dependencies between different modules in our application. In this diagram, layers are concerned with the logical division of components and functionality. Modules import other modules located in a layer below theirs.

The Class Diagram provides a detailed look at the important classes in our application. For each class, it contains the name, attributes, methods and the is-a dependencies (if any).

## Architectural Layer Diagram
### Development View (4+1 architectural view model)

#### <!-- v1.0.0 -->
![architectural_layers](https://user-images.githubusercontent.com/21287072/51492723-cdf64900-1d80-11e9-8ed7-0bc0dedbe744.png)

<!-- **Note:** MainActivity class imports the CameraPreview and vice-versa. Both class depend on each other which is an unusual design decision because CameraPreview cannot be reused in another app. This therefore violates the above dependency hierarchy, but can be noted as an exception.
-->


## Class Diagrams
The class diagrams are updated when important changes are made, e.g. adding methods or classes. This is usually the case when new features are implemented in each sprint. 

See the [change log](https://github.com/aa-software2112/SOEN390_SimpleCamera/wiki/Change-Log) for references to pull requests of the changes seen in the diagrams below.

### Activities
| Class Diagram Link | Main feature(s) added | Notable changes to diagram |
| ------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503438-090c7280-1da9-11e9-916d-1baf5c3ee223.png) | Initial architecture | Initial architecture |
| [Sprint 2](https://user-images.githubusercontent.com/17257425/52544380-a3475100-2d7e-11e9-9f70-6022e9fb9bba.png) | Countdown timer | Methods added to `MainActivity.kt`|
| [Sprint 3](https://user-images.githubusercontent.com/17257425/53917281-2f712f00-4032-11e9-8db4-28588e0a3e66.png) | Burstshot, Gridline, UI redesign | Methods added to `MainActivity.kt` and `SettingsActivity.kt` |
| [Sprint 4](https://user-images.githubusercontent.com/17257425/54538601-ea6ec600-496a-11e9-9a66-9473d74d4d7f.png) | Camera filters, GPS tag | Methods added to `MainActivity.kt` and `SettingsActivity.kt` |
| [Sprint 5](https://user-images.githubusercontent.com/17257425/55367288-53e9eb00-54ba-11e9-8441-1f9e00020a63.png) | Display space remaining, QR code reader | Methods added to `MainActivity.kt` and `SettingsActivity.kt` |
| [Sprint 6](https://user-images.githubusercontent.com/17257425/56102866-c5378e00-5efd-11e9-8ed3-fcd0f8038db6.png) | Share photo/video, add caption to photo | Methods added to `MainActivity.kt` and `SettingsActivity.kt` |


### Receivers
| Class Diagram Link | Main feature(s) added | Notable changes to diagram |
| --------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503449-1295da80-1da9-11e9-8c58-38b52f2203bb.png) | Initial architecture | Initial architecture |

### Views
| Class Diagram Link | Main feature(s) added | Notable changes to diagram |
| --------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503450-1295da80-1da9-11e9-9c49-cdaa8ff189bc.png) | Initial architecture | Methods added to `CameraPreview.kt` |
| [Sprint 4](https://user-images.githubusercontent.com/17257425/54539066-d7102a80-496b-11e9-9bfb-4fd347b0c628.png) | Camera filters, GPS tag | Methods added to `CameraPreview.kt` |
| [Sprint 5](https://user-images.githubusercontent.com/17257425/55367325-872c7a00-54ba-11e9-8b37-24394b31cc1c.png) | Display space remaining, QR code reader | Methods added to `CameraPreview.kt` |
| [Sprint 6](https://user-images.githubusercontent.com/17257425/56102867-c5378e00-5efd-11e9-8c09-94a9e9473708.png) | Share photo/video, add caption to photo | Methods added to `CameraPreview.kt` |



### Models
| Class Diagram Link | Main feature(s) added | Notable changes to diagram | 
| --------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503448-11fd4400-1da9-11e9-8044-48d214525a2c.png) | Initial architecture | Initial architecture |

### Implementations
| Class Diagram Link | Main feature(s) added | Notable changes to diagram |
| --------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503446-11fd4400-1da9-11e9-97d5-32f42001aa72.png) | Initial architecture | Initial architecture |
| [Sprint 3](https://user-images.githubusercontent.com/17257425/53917386-61829100-4032-11e9-9d43-225d2a5f7162.png) | Burstshot, Gridline, UI redesign | Added `OnSwipeListener.kt` (new class) |
| [Sprint 5](https://user-images.githubusercontent.com/17257425/55367359-b7741880-54ba-11e9-980e-9d06e53f652b.png) | Display space remaining, QR code reader | Added `QRScanner.kt` (new class) |
| [Sprint 6](https://user-images.githubusercontent.com/17257425/56102864-c5378e00-5efd-11e9-918c-db4693c99bb9.png) | Share photo/video, add caption to photo | Added `CaptionStamper.kt` (new class) |

### Helpers
| Class Diagram Link | Main feature(s) added | Notable changes to diagram |
| --------- | --------------------- | --------------------- | 
| [Sprint 1](https://user-images.githubusercontent.com/17257425/51503444-11fd4400-1da9-11e9-8616-b9a4ec08eadd.png) | Initial architecture | Initial architecture |
| [Sprint 2](https://user-images.githubusercontent.com/17257425/52544594-ad1d8400-2d7f-11e9-8b8f-391f6af8943f.png) | Countdown timer | Constants added to `Constants.kt` |
| [Sprint 3](https://user-images.githubusercontent.com/17257425/53916872-42373400-4031-11e9-8b67-304cf341b54c.png) | Burstshot, Gridline, UI redesign | Constants and variables added to `Constants.kt` and `config.kt` |
| [Sprint 4](https://user-images.githubusercontent.com/17257425/54539519-a8468400-496c-11e9-807e-c7a737c7abe3.png) | Camera filters, GPS tag | Methods added to `PhotoProcessor` for GPS stamp feature. Constants added in `Constants.kt`.
| [Sprint 5](https://user-images.githubusercontent.com/17257425/55367408-e12d3f80-54ba-11e9-97db-5d451cb56c43.png) | Display space remaining, QR code reader | Added `DeviceStorageUtil.kt` (new class). Constants added in `Constants.kt`.|
| [Sprint 6](https://user-images.githubusercontent.com/17257425/56102865-c5378e00-5efd-11e9-8151-9c86e46362c7.png) | Share photo/video, add caption to photo | Added `PhotoVideoSender.kt` (new class). Constants added in `Constants.kt`. |



