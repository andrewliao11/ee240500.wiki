# Final Proposal: KeyMan
- Objective:    
Build a car let always remember where your object placed. The car will classify the object into 10 categories and remember the corresponding location. Once you forget where your key, for example, you can let the robot **see** a similar thing, and it will lead you to where it is.

## List of software or hardware components
- OpenCV
- Webcam, Boe-Bot Robot, Nitrogen6x

## Schematic or flow diagram of your system
- RECORD mode
    - take a picture
    - classify to specific category
    - record its corresponding location (by relarive location, I'll set somewhere to be center)
- SEARCH mode 
    - take a picture, which is similar to your missing thing
    - clssify into specific category
    - Nitrogen6x lead the car to the corresponding location

##  Keypoint to the final project
- perform image classification on Nitrogen6x
- apply basic feature extraction(hand-craft feature) with opencv
- use bag-of-words representation for each image
- record the path 

## Expected trouble 
- bad performance on image classification, since we can't apply the technique of deep learning network on Nitrogen6x


