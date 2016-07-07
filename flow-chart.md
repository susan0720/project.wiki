	1.load_image(input 1 Mat, output 1 Mat)
	  adjust size, change to gray
	2.load_image_compare(same as 1)
	3.detectKeypoint(input 1 Mat, output 1 Mat(with little circle on the image))
	  find keypoints, draw keypoints
	  internal : *use vector<keypoint> to store
				 *SiftFeatureDetector
				 *drawkeypoint
	4.KP_descriptor(input Mat, input vector<keypoint>, output Mat)
	  describe keypoints on the original picture
	  internal : *SiftDescriptorExtractor
				 *Mat.compute
	5.match_kp(2)
	select minimum distance
