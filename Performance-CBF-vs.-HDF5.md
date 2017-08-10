With thanks to Martin Savko from Soleil for provision of data in both HDF5 and CBF format:

 * 20 cores/node 
 * 20 nodes

i.e. standard set up 1800 frame set processed in ~ minute in both formats:

`Fast_DP installed in: /home/gw56/svn/fast_dp`
`Starting image: ../h5/200Hz_0.1dpf_1_master.h5`
`Reading ../h5/200Hz_0.1dpf_1_master.h5 took 5.02s`
`Running on: cs04r-sc-com99-12`
`Number of jobs: 36`
`Number of cores: 20`
`Processing images: 1 -> 1800`
`Phi range: 0.00 -> 180.00`
`Template: 200Hz_0.1dpf_1_??????.h5`
`Wavelength: 0.98012`
`Working in: /dls/mx-scratch/gw56/Eiger/Soleil/transthyretin/sci-6024-h5`
`All autoindexing results:`
`Lattice      a      b      c  alpha   beta  gamma`
     `oP  43.20  64.30  85.30  90.00  90.00  90.00`
     `mP  43.20  64.30  85.30  90.00  90.00  90.00`
     `aP  43.20  64.30  85.30  90.00  90.00  90.00`
`Mosaic spread: 0.14 < 0.20 < 0.32`
`Happy with sg# 16`
 `43.20  64.30  85.30  90.00  90.00  90.00`
`--------------------------------------------------------------------------------`
      `Low resolution  28.42  28.42   1.74`
     `High resolution   1.70   7.59   1.70`
              `Rmerge  0.035  0.018  0.905`
             `I/sigma  24.10  70.00   1.50`
        `Completeness   99.7   96.4   97.3`
        `Multiplicity    6.6    5.7    5.9`
              `CC 1/2  1.000  0.999  0.697`
  `Anom. Completeness   99.3   98.5   94.0`
  `Anom. Multiplicity    3.4    3.5    3.0`
   `Anom. Correlation -0.084 -0.460 -0.040`
               `Nrefl 178520   1955  11360`
             `Nunique  26928    346   1924`
           `Mid-slope  0.932`
                `dF/F  0.040`
          `dI/sig(dI)  0.760`
`--------------------------------------------------------------------------------`
`Merging point group: P 2 2 2`
`Unit cell:  43.21  64.36  85.26  90.00  90.00  90.00`
`Processing took 00h 01m 09s (69 s) [178520 reflections]`
`RPS: 2550.4`

vs.

`Fast_DP installed in: /home/gw56/svn/fast_dp`
`Starting image: ../cbf/200Hz_0.1dpf_1_00001.cbf`
`Running on: cs04r-sc-com99-07`
`Number of jobs: 20`
`Number of cores: 20`
`Processing images: 1 -> 1800`
`Phi range: 0.00 -> 180.00`
`Template: 200Hz_0.1dpf_1_#####.cbf`
`Wavelength: 0.98010`
`Working in: /dls/mx-scratch/gw56/Eiger/Soleil/transthyretin/sci-6024`
`All autoindexing results:`
`Lattice      a      b      c  alpha   beta  gamma`
     `oP  43.20  64.30  85.30  90.00  90.00  90.00`
     `mP  43.20  64.30  85.30  90.00  90.00  90.00`
     `aP  43.20  64.30  85.30  90.00  90.00  90.00`
`Mosaic spread: 0.14 < 0.20 < 0.29`
`Happy with sg# 16`
 `43.20  64.30  85.30  90.00  90.00  90.00`
`--------------------------------------------------------------------------------`
      `Low resolution  28.42  28.42   1.74`
     `High resolution   1.70   7.59   1.70`
              `Rmerge  0.035  0.018  0.899`
             `I/sigma  24.40  71.70   1.50`
        `Completeness   99.7   96.4   97.0`
        `Multiplicity    6.6    5.6    5.9`
              `CC 1/2  1.000  0.999  0.686`
  `Anom. Completeness   99.3   98.5   94.0`
  `Anom. Multiplicity    3.4    3.5    3.0`
   `Anom. Correlation -0.081 -0.218 -0.040`
               `Nrefl 178369   1944  11340`
             `Nunique  26919    346   1918`
           `Mid-slope  0.932`
                `dF/F  0.040`
          `dI/sig(dI)  0.766`
`--------------------------------------------------------------------------------`
`Merging point group: P 2 2 2`
`Unit cell:  43.21  64.36  85.26  90.00  90.00  90.00`
`Processing took 00h 01m 05s (65 s) [178369 reflections]`
`RPS: 2724.2`

This is using the "dectris-neggia.so" plugin. Absence of substantial performance penalty combined with the file system saving (4GB for HDF5 vs. 18 GB for CBF; both compressed with bz2 around 3.0GB) closes out any remaining disadvantages to using this format...