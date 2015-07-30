# Getting Started with cvTile

## Building the library
See the README file after cloning the library for build instructions.

## Using Tiler to step through a large image
    
Approximate Code, complete example coming soon.  
Note, namespaces:
  * cv : OpenCV
  * cvt : cvTile

-----------
	 {
	
		cvt::Tiler read_tiler;
		cvt::Tiler write_tiler;
		
		if (cvt::NoError  !=  read_tiler.open(sourceFileString))
		     // HANDLE ERROR
		
		// Get the raster size (for output creation), and the pixels for measurement statistics
		cv::Size2i rSize = read_tiler.getRasterSize();
		unsigned long numPixels = rSize.area();
		
		// Set a tile Size for input (reading) and output (writing) 
		cv::Size2i tSize(256,256);
		read_tiler.setCvTileSize(tSize);
		write_tiler.setCvTileSize(tSize);
		
		if (cvt::NoError != write_tiler.create(outFileString, "GTiff", 
					rSize, numOutputBands, cvt::Depth16U))
			// HANDLE ERROR
		
		// Instantiate an algorithm object
		cvt::gpu::GpuAlgorithmSubclass alg(deviceID, ... );
		
		// Loop through all the tiles in the image
		// NOTE: Loop can be instantiated as a threadpool pattern for CPU parallelization
		for(int i = 0; i < read_tiler.getCvTileCount(); ++i) {
			// We are reading an uint16 (16 bit integral type image)
			const cvt::cvTile<unsigned short> tile = 
				read_tiler.getCvTile<unsigned short>(i);
			
			// Run the algorithm 
			cvt::cvTile<unsigned short> resultTile = alg(tile);
			
			// Write the output tile to the output raster
			write_tiler.putCvTile( resultTile  , i);
		}
		// Finalize the output file
		// get the ProjectionReference and GeoTransform
		write_tiler.copyMetadata(read_tiler);
		write_tiler.close();
		read_tiler.close();
	 }
-----------

# Building extensions

