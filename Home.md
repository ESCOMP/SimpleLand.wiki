Welcome to the SimpleLand wiki!

THIS IS A WORK IN PROGRESS!!!! Updating instructions as I have the chance! 



Background Info:

The Simple Land Interface Model (SLIM) is an idealized land surface model that couples to CESM in place of CLM. A full model description is available in the supplementary information of Laguë et al. 2019: 
https://journals.ametsoc.org/jcli/article/32/18/5725/344078/Separating-the-Impact-of-Individual-Land-Surface

In the current format, SLIM works coupled with CESM2.1 - that is, if whatever configuration you're wanting (except for the land) can be set up with the code from CESM2.1 (e.g. CAM5, CAM6), you should be able to swap out CLM for SLIM using the code here. A few caveats on that:

- SLIM runoff isn't currently being passed to the coupler; if you're wanting to run with a dynamic ocean (not a slab ocean or fixed SSTs), we'll need to implement that. Straightforward enough for liquid water, but we'll likely have to devise some sort of "calving" scheme to avoid snow building up over Greenland/Antarctica. 

- I've typically used SLIM with a slab ocean, where the q-fluxes for the slab ocean come from a coupled CAM5 CESM simulation. These q-fluxes may or may not be suitable for your purposes. 

Notable details:

Building a SLIM-CESM run is very similar to building a normal CESM run, just with a bit more tweaking of your inputs than an out-of-the-box CESM configuration before you're ready to go! A quick summary of the notable differences from a "normal" CESM run:

- create your case using a "longname" compset, where you tell the model exactly what combination of atm/land/ocean/ice etc you'd like to use

- you're going to *tell* CESM to build with CLM, but since you're using the code from this repository, SLIM is actually sitting where CLM would otherwise sit. As far as the rest of CESM knows, it is still using CLM, but the actual CLM code has been entirely replaced by SLIM. One day, hopefully we'll make this interface a little smoother so you can tell CESM "build with CLM" or "build with SLIM" from the same codebase. 

- Right now, if you're running CLM simulations AND SLIM simulations, you need to keep two separate copies of the source code - one for CLM, and one for SLIM. 

- The input files for SLIM are not currently in the main input folder of CESM data on Cheyenne. But, the input files are small and are the main way the user modifies how SLIM looks, so you'll likely want to change this file to control what your land looks like. An example file is included on this page. 


Getting Started:

These steps should take you from the "download the code from github" step all they way to "yay, I'm running a SLIM-CESM simulation!"

(Step by step instructions coming soon...)

