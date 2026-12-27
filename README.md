# Ne3d_logden
Reconstruction of 3D electron density of the solar global corona using the log-density method from coronagraph pB observations

User Guidance for using 3D electron density products of the corona reconstructed using the log-density tomography
technique with pB images from STEREO/COR1A and COR1B, respectively (see fits files in COR1A/ and COR1B/ )
(First release on 12/20/2026)
-------------------------------------------------------------------
 In COR1A/ or COR1B/
    FITS/  including standard fits files for 3D electron density reconstructed for Carrington Rotations 
         CR2052 to CR 2154 respective to the Earth. There are two reconstructions in each CR, 
         corresponding to the first and second half of CR. For each reconstrcution period, two
 	 solutions are calculated with the regularization parameter, mu=0.5 and 0.05 
	 (e.g, the file "n3d_CR2053P1_m0.05.fits" is the density solution, reconstructed with 
 	 mu=0.05 for the first half of CR 2053. The 3D density is reconstructed on a spheric grid
	 361x181x51 in longitude, latitude, and radial distance. 

    GIF/   including gif images for density distributions at 2.5 Rsun for each reconstruction solution.
    MOV/   including mp4 movies for displaying density maps at 2.5 Rsun


  IDL-read/ providing an idl routine "rfits_n3d.pro" to read the fits file with information including
         the grid coordinates and filenames of original data used for the reconstruction. Examples 
	 for reading the fits data and showing the result are also included.

  Movie/   including mp4 movies displaying electron density maps at 2.5 Rsun for solutions with mu=0.5 and 0.05
	   reconstructed from COR1A and COR1B for comparison.
  
  Source-Code/ including the F90 source code package (Ne3d_logden_V1) for 3D density reconstructions using the log-density method.
	 The codes include the version for the computation on spheric grid with OpenMP. 
         In addition, this version of code package provides IDL procedures with 
	 examples to demonstrate how to prepare input data used by F90 code for density reconstructions.

  stereo-pos/ including text files giving information about spacecraft positions of STEREO-A and -B at 
         the middle time of each reconstruction period. The file "n3d_times.list" contains the start
         and end times for each reconstruction period for Carrington Rotations relative to the Earth.      	
------
The details on the inversion method, please refer to the publication of 
 Wang, T., Jones, S., & Arge, C.N. "Reconstruction of the Global Three-dimensional Coronal Electron Density Using the Log-density
Tomography Method with Multiview Coronagraph Observations", ApJ Letter, (2026) in Press  (https://arxiv.org/abs/2612.37927)


