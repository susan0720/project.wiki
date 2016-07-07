	1.load_image(input 1 Mat, output 1 Mat)
	  adjust size, change to gray
	2.load_image_compare(same as 1)
	3.detectKeypoint(input 1 Mat, output 1 Mat(with little circle on the image))
	  find keypoints, draw keypoints
	  internal : * use vector<keypoint> to store
				 * SiftFeatureDetector
				 * drawkeypoint  
          (SurfFeatureDetector::detect)
	4.KP_descriptor(input Mat, input vector<keypoint>, output Mat)
	  describe keypoints on the original picture
	  internal : * SiftDescriptorExtractor
				 * Mat.compute
	5.match_kp(input 2 Mat, output vector<DMatch>)
          input is the output of KP_descriptor(point out the keypoint on the original image)  
          internal : * FlannBasedMatcher.match  * BruteForceMatcher  * compare two different methods  

	select minimum distance
