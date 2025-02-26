# ucla_plha

**Meera L. Kota <meerakota@g.ucla.edu> and Scott J. Brandenberg <sjbrandenberg@g.ucla.edu>**  

## Description  

The ucla_plha Python package performs probabilistic liquefaction hazard analysis (PLHA) to quantify the annual rate of liquefaction in California. The code integrates probabilistic seismic hazard analysis (PSHA) using the Uniform California Earthquake Rupture Forecast, Version 3 (UCERF3, Field et al. 2017) source model and ground motion models from the NGAWest2 project (Bozorgnia et al. 2014) with liquefaction hazard analysis using probabilistic liquefaction triggering / manifestation models.

The ucla_plha code performs PLHA inside the hazard integral, which distinguishes it from other codes that decouple the PSHA from the PLHA. Performing PLHA inside the hazard integral means that a probabilistic liquefaction hazard analysis is performed for every event and every ground motion model used to develop the PSHA. This can involve millions of calculations, which are then synthesized to compute the annual rate of liquefaction. Other approaches (e.g., Kramer and Mayfield 2007) first perform a PSHA, use disaggregation results to identify a set of weighted magnitudes to use in the liquefaction hazard, and subsequently convolve the PSHA hazard curve with the liquefaction hazard. There are pros and cons of both approaches. The benefits of performing PLHA inside the hazard integral are (1) it is computationally efficient when ground motion demand and liquefaction capacity are represented by probability density functions of the same functional form (i.e., log-normal) because convolution can be performed quickly in closed-form, (2) it inherently accounts for the influence of magnitude on liquefaction because liquefaction assessment is performed for every event, and (3) disaggregation can be performed on the liquefaction hazard analysis. The cons are (1) computer code must be developed to integrate PSHA with PLHA (which is the purpose of the ucla_plha package), and (2) convolution becomes computationally expensive when ground motion demand and liquefaction capacity for a given event have different distribution functions. A benefit of decoupling PSHA and PLHA is that the PSHA can be performed using any available seismic hazard code, as long as a disaggregation is provided. The downside is that users must interpret disaggregation data at multiple return periods to identify a weighted set of magnitudes for performing liquefaction hazard analysis. This step is time consuming, involves judgment, and is a numerical approximation that asymptotically approaches the exact solution as the number of considered magnitudes approaches the number of distinct events considered in the PSHA.  

## Organizational Structure  

The ucla_plha code is organized as follows:

ucla_plha  
  /geometry  
    __init__.py  
    geometry.py  
  /ground_motion_models  
    __init__.py
    ask14.py
    bssa14.py
    cb14.py
    cy14.py
  /liquefaction_models
    __init__.py
    cetin_et_al_2018.py
    idriss_boulanger_2012.py
    ngl_smt_2024.py
  /source_models
    /fault_source_models
      /ucerf3_fm31
        fault_id.npy
        ruptures.pkl
        ruptures_segments.pkl
        tri_rjb.npy
        tri_rrup.npy
      /ucerf3_fm32
        fault_id.npy
        ruptures.pkl
        ruptures_segments.pkl
        tri_rjb.npy
        tri_rrup.npy
    /point_source_models
      /ucerf3_fm31_grid_sub_seis
        node_index.npy
        points.npy
        ruptures.pkl
      /ucerf3_fm31_grid_unassociated
        node_index.npy
        points.npy
        ruptures.pkl
      /ucerf3_fm32_grid_sub_seis
        node_index.npy
        points.npy
        ruptures.pkl
      /ucerf3_fm32_grid_unassociated
        node_index.npy
        points.npy
        ruptures.pkl
  __init__.py
  config.json
  plha.py


## Functions 

Functions available in the ucla_plha package are divided into subpackages
| function | description |
| -------- | ----------- |
| [```function1(**kwargs)```](#function1kwargs) | Compute some cool stuff  |
| [```function2(*args)```](#function2args) | More cool stuff |
| [```function3(*args)```](#function3args) | Even more |

## function1(**kwargs)  

Here is a description of function 1  

## function2(*args)  

Description of function 2  

## function3(*args)  

Description of function 3  

# References

Edward H. Field, Thomas H. Jordan, Morgan T. Page, Kevin R. Milner, Bruce E. Shaw, Timothy E. Dawson, Glenn P. Biasi, Tom Parsons, Jeanne L. Hardebeck, Andrew J. Michael, Ray J. Weldon, Peter M. Powers, Kaj M. Johnson, Yuehua Zeng, Karen R. Felzer, Nicholas van der Elst, Christopher Madden, Ramon Arrowsmith, Maximilian J. Werner, Wayne R. Thatcher; A Synoptic View of the Third Uniform California Earthquake Rupture Forecast (UCERF3). Seismological Research Letters 2017;; 88 (5): 1259–1267. doi: https://doi.org/10.1785/0220170045

Steven L. Kramer and Roy T. Mayfield; Return Period of Soil Liquefaction. Journal of Geotechnical and Geoenvironmental Engineering, 133 (7): 802-813. doi: https://doi.org/10.1061/(ASCE)1090-0241(2007)133:7(802).

Yousef Bozorgnia, Norman A. Abrahamson, Linda Al Atik, Timothy D. Ancheta, Gail M. Atkinson, Jack W. Baker, Annemarie Baltay, David M. Boore, Kenneth W. Campbell, Brian S.-J. Chiou, Robert Darragh, Steve Day, Jennifer Donahue, Robert W. Graves, Nick Gregor, Thomas Hanks, I. M. Idriss, Ronnie Kamai, Tadahiro Kishida, Albert Kottke, Stephen A. Mahin, Sanaz Rezaeian, Badie Rowshandel, Emel Seyhan, Shrey Shahi, Tom Shantz, Walter Silva, Paul Spudich, Jonathan P. Stewart, Jennie Watson-Lamprey, Kathryn Wooddell, Robert Youngs; NGA-West2 Research Project. Earthquake Spectra 2014;; 30 (3): 973–987. doi: https://doi.org/10.1193/072113EQS209M