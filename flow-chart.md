	1.load_image(input 1 Mat image_org1, output 1 Mat image1)
	  adjust size, change to gray
	2.load_image_compare(same as 1)(image_org2, image2)
	3.detectKeypoint(input 1 Mat, output 1 vector<keypoint>)
	  find keypoints, store in vector
	  internal : * SiftFeatureDetector
				 * drawkeypoint  
          (SurfFeatureDetector::detect)
	4.KP_descriptor(input Mat, input vector<keypoint>, output Mat description)
	  describe keypoints on the original picture
	  internal : * SiftDescriptorExtractor
				 * Mat.compute
	5.match_kp(input 2 Mat, output vector<DMatch>)
          input is the output of KP_descriptor 
          internal : * FlannBasedMatcher.match  
                     * BruteForceMatcher  
                     ** compare two different methods  

	6.(optional:needed if FlannBasedMatcher algorithm is chosen)
          minimum_distance(input 1 Mat, input KP_descriptor, output vector<Dmatch>)
          input is output of KP_descriptor(description)
          反覆找到最小值 至少有6個匹配的點
          
