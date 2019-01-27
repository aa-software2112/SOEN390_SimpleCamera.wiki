The following includes the architecture recovered from the Simple Camera Android application as well as the changes made to the architecture by our team.

## Architectural Layer Diagram
### Development View (4+1 architectural view model)

![architectural_layers](https://user-images.githubusercontent.com/21287072/51492723-cdf64900-1d80-11e9-8ed7-0bc0dedbe744.png)

Edit 26/01/19: I noticed that the MainActivity class import the CameraPreview and vice-versa. Both class depend on each other which I find to be bad design because CameraPreview cannot be reused in another app. The dependency hierarchy above is not completely respected from this observation.

## Class Diagrams

### Activities
![activities](https://user-images.githubusercontent.com/17257425/51503438-090c7280-1da9-11e9-916d-1baf5c3ee223.png)

### Receivers
![receivers](https://user-images.githubusercontent.com/17257425/51503449-1295da80-1da9-11e9-8c58-38b52f2203bb.png)

### Views
![views](https://user-images.githubusercontent.com/17257425/51503450-1295da80-1da9-11e9-9c49-cdaa8ff189bc.png)

### Models
![models](https://user-images.githubusercontent.com/17257425/51503448-11fd4400-1da9-11e9-8044-48d214525a2c.png)

### Implementations
![implementations](https://user-images.githubusercontent.com/17257425/51503446-11fd4400-1da9-11e9-97d5-32f42001aa72.png)

### Helpers
![helpers](https://user-images.githubusercontent.com/17257425/51503444-11fd4400-1da9-11e9-8616-b9a4ec08eadd.png)


