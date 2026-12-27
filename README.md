# Ne3d_logden
Reconstruction of 3D electron density of the solar global corona using the log-density method from coronagraph pB observations

Instruction for use of <Ne3d_logden> on tomographic reconstruction of 
 3D electron density of the corona using the log-density method with polarized brightness (pB) observations 
 from STEREO/COR1
 by Tongjiang Wang (email: wangt@cua.edu)
Revision history:
  Dec 20, 2026 First releaase: F90 code on spheric grid (361x181x51 in lon, lat, r). 
The codes and reconstructed datasets for 2007-2014 are available in
    https://stereo-ssc.nascom.nasa.gov/DEV/cor1_tomography_data.shtml
The previously released codes for the linear method with radially weighted regularization are available 
    https://github.com/wang201806/Ne3dTomo
--------------------------------------------------------------------------------
 # Method
 The detailed method and applications to STEREO/COR1 data can be found in the publication:
 Wang, T., Jones, S., & Arge, C.N. "Reconstruction of the Global Three-dimensional Coronal Electron 
      Density Using the Log-density Tomography Method with Multiview Coronagraph Observations", 
      ApJ Letter, (2026) in Press

 
 # Required environment and Softwares
  Fortran 90 Compiler: ifx or gfortran in Linux OS
  The codes developed here (for spheric grid and cross validation) utilized m_mrgrnk.f90 
  in orderpack by Michel Olagnon (with CC0 1.0 Universal license; downloaded
  from http://www.fortran-2000.com/rank/)

 # Data preparation
   COR1 pB images are obtained from sets of three COR1 images taken at the polarizer angles
  (0,120,240) in sequence (see detailed descriptions in https://cor1.gsfc.nasa.gov/guide/).
   The dir "idl-prep/" includes the IDL routines for data processing including despikes, rebinning, 
   calculating the pB(r) background, the satellite position, and converting data from IDL format 
   into the Fortran readable format. See idl-prep/help_for_dataPrepare.txt for details.
        
    1) Compile and run F90 code in bash-shell
      Note: To ensure the code to run properly, you need to remove any restrictions on the stack size,
        In bash, use "ulimit -s unlimited". 

     a) run code [tomo_sph_logden.f90] for the log-density method (standard)
        ulimit -s unlimited
        ./make_logden
        time ./run.x < PARAM_CR2098-P1.txt
        The output [nsolu_p361t181r51_m0.05_pos.dat] is stored in CR2098-P1/  

     b) run code [tomo_sph_logden_rwt.f90] for the log-density method with radially weighted regularization 
        where the applied radial weighting factor is taken as w=1/pB_bg(r)
         ulimit -s unlimited
        ./make_logden_rwt
        time ./run_rwt.x < PARAM_CR2098-P1.txt 
      
     c) run code [tomo_sph_logden_cv.f90] for cross-validation (CV) for determining the optimal regularization parameter
          for the log-density reconstructions (ie. solutions from (a))
         ulimit -s unlimited
        ./make_logden_cv
        time ./run_cv.x <  param_sph_logden_cv3fold.txt
	The outputs Nav_fold3sp0.20_p361t181r51-[1-5].dat are the average solutions of 3 realizations 
             for the regularization parameters mu=[0.005, 0.01, 0.1, 0.5, 1.0]

       * To determine the optimal value for regularization parameter 
       In idl-pro/
       idl> pfit_cv,3, file="../cv_fold3sp0.20_p361t181r51.txt"      

        
     d) run code [tomo_sph_logden_omp.f90] with openMP for log-density method (standard)
       In bash
          ./make_logden_omp
	  
        Run the code in bash shell 
          ./run_omp.bsh     (default using 6 threads)
         The above shell batch runs the code and reads the initial parameters from "PARAM_CR2098-P1_omp.tex" 


     e) run code [tomo_sph_logden_cv_omp.f90] with openMP for cross-validation (CV) for determining the optimal regularization parameter
         ./make_logden_cv_omp
 	 ./run_cv_omp.bsh   (default using 6 threads)
         The above shell batch runs the code and reads the initial parameters from "param_sph_logden_cv3fold.txt"

     Note:
 	1) This version provides second-order smoothing 
        2) Since the computation of matrix R in spheric grid is very fast, saving the result
           for R is not necessary: set write_Rbuff=0, read_Rbuff=0. 
        3) Output: the solution is saved in a file with the default name [nsolu_p361t181r51_m0.05_pos.dat] in CR2098-P1/

    * To show the result
      In idl-prep/
      idl> .r cmp_nsolu_sph
      idl> cmp, 2.5, infile='CR2098/nsolu_p361t181r51_m0.05_pos.dat' 
      Show the density maps at r=2.5 Rsun and radial profile of the mean density  


   # Acknowledgement
    Important! Please cite the following paper to acknowledge the developer when  
    publishing the results, obtained from the original and modified codes. 
    
    Wang, T., Jones, S., & Arge, C.N. "Reconstruction of the Global Three-dimensional Coronal Electron 
      Density Using the Log-density Tomography Method with Multiview Coronagraph Observations", 
      ApJ Letter, (2026) in Press  (https://arxiv.org/abs/2612.37927)

    "Wang, T., Arge, C.N., & Jones, S., Improved Tomographic Reconstruction of 3D Global 
        Coronal Density from STEREO/COR1 Observations", Solar Physics, (2025) 300:46 
        DOI: 10.1007/s11207-025-02454-8
  

   # License
    All Copyrights (C) 2026 are reserved by Tongjiang Wang (wangt@cua.edu).

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version. Read the file LICENSE in detail. 

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details, 
    https://www.gnu.org/licenses/gpl-3.0.txt.

   
   # Report problems or bugs
     please contact Tongjiang Wang sending emails to wangt@cua.edu 
--------------------------------------------------------------------------------------------
