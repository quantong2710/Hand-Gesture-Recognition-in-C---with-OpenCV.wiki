Welcome to the Hand-Gesture-Recognition-in-C---with-OpenCV wiki!

This program is written in C++ and uses OpenCV, a well-known library of programming functions mainly aimed at real-time computer vision. There are 6 steps of implementation. The second version of OpenCV is compatible with Windows 10. The first version of OpenCV is not recommended because there are many outdated features.

The first step is manipulating the image to subtract background as much as possible. I applied a simple method that contains 3 procedures: cvtColor that is used to produce a grayscale copy of the image, Gaussian Blur that blurs the image using Gaussian filter, and thresholding method that is used to get the binary image. We also want to narrow down frame of getting hand gestures to one part of the screen so the sensor won’t get confused because other objects. Since the background is not always fully subtract depending on lighting condition, I created the contrast taskbar that the user can adjust to subtract the background as much as possible.

![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/hand1.jpg)
![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/hand2.jpg)
![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/hand3.jpg)

After getting a clear image of the hand, the second step is creating the convex hull and convexity defects for hand recognition. Finding the points of the convex hull and convexity defects are supported by OpenCV functions convexHull() and confexityDefects(). These functions’ details can be found on OpenCV website. Below is an instance of the implementation.

![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/hand4.png)

The third step is finding the center of the hand palm so we have a more accurate picture of the hand. Based on the distance between the convex hull vertices and the center of the hand palm, we can determine which vertices are fingertips and which vertices are only a part of the palm or adducted fingers. Through this, the number of extended fingers are counted and shown on the screen by OpenCV basic drawing functions. 

The forth step is calculating the angle of the fingers and the horizontal line cutting through the palm. For example, middle finger is likely to make a 90-degree angle with the horizontal line and thumb is likely to make 45-degree angle. By finger distinction, we are now able to recognize the hand gestures.

The fifth step is creating a set of hand gestures based on the number of extended fingers and the finger distinction. fingNum() returns the finger number. For example, the number of extended fingers are three. Counting from 1 to 5 as thumb to pinkie, three-four-five will create an “OK” sign, one-two-three will create a “German Three”, and one-two-five will create a “I Love You” sign.

In the last step, I create an authentication system that allows user to create a series of hand gestures as a password to lock the machine. If a user wants to unlock and access the machine again, the user must provide the same series of hand gestures. If the user takes more than four tries, the system will be suspended for 5 seconds. 

![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/sample-3.png)
![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/sample-german-3.png)
![](https://github.com/quantong2710/Hand-Gesture-Recognition-in-C---with-OpenCV/blob/master/sample-ok.png)



