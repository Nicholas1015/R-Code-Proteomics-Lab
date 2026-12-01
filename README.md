# R-Code-Proteomics-Lab
install.packages(c("MALDIquant", "MALDIquantForeign")
+ library("MALDIquant")
Error: unexpected symbol in:
"install.packages(c("MALDIquant", "MALDIquantForeign")
library"

> install.packagesc("MALDIquant", "MALDIquantForeign")
Error in install.packagesc("MALDIquant", "MALDIquantForeign") : 
  could not find function "install.packagesc"

> install.packages(("MALDIquant", "MALDIquantForeign")
Error: unexpected ',' in "install.packages(("MALDIquant","

> install.packages(c("MALDIquant", "MALDIquantForeign"))
also installing the dependencies ‘base64enc’, ‘digest’, ‘readBrukerFlexData’, ‘readMzXmlData’, ‘XML’
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/base64enc_0.1-6.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/digest_0.6.39.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/readBrukerFlexData_1.9.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/readMzXmlData_2.8.4.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/XML_3.99-0.25.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'
package ‘base64enc’ successfully unpacked and SHA256 sums checked
package ‘XML’ successfully unpacked and SHA256 sums checked

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")

This is MALDIquant version 1.22.3
Quantitative Analysis of Mass Spectrometry Data
 See ‘?MALDIquant’ for more information about this package.
> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("C:/Users/rodri/OneDrive/Escritorio/Lab 1/G6_intact_lowLaser.mzML")
Error in import(path = path, type = "mzml", ...) : 
  ‘C:/Users/rodri/OneDrive/Escritorio/Lab 1/G6_intact_lowLaser.mzML’ doesn't exist or isn't readable!

> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("'/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML'")
Error in import(path = path, type = "mzml", ...) : 
  ‘'/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML'’ doesn't exist or isn't readable!

> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML")
Reading spectrum from ‘/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML’ ...
Found mzML document (version: 1.1).
Found 1 spectrum.
Processing spectrum 1/1 (id: file=_x0032_0261110_20_80kDa_A3_x002f_0_A3_x002f_1_x002f_1SLin_x002f_fid) ...
Look for '<fileChecksum>' position ...
Calculating sha1-sum for ‘/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML’: 07f44134e33292918d956605b95e9e220b1a9fc5
> 
> s
[[1]]
S4 class type            : MassSpectrum         
Number of m/z values     : 15936                
Range of m/z values      : 19999.914 - 79993.492
Range of intensity values: 6e+00 - 6.48e+02     
Memory usage             : 251.133 KiB          
File                     : /Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML

> 
> plot(s[[1]])
> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A1.mzML")
Reading spectrum from ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A1.mzML’ ...
Found mzML document (version: 1.1).
Found 1 spectrum.
Processing spectrum 1/1 (id: file=_x0032_0261110_54_121kDa_A1_x002f_0_A1_x002f_1_x002f_1SLin_x002f_fid) ...
Look for '<fileChecksum>' position ...
Calculating sha1-sum for ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A1.mzML’: 28dd0e1868968a843edafeb00508dd3fc2cfb7c5
> 
> s
[[1]]
S4 class type            : MassSpectrum          
Number of m/z values     : 7210                  
Range of m/z values      : 53997.617 - 120694.297
Range of intensity values: 4e+00 - 1.94e+02      
Memory usage             : 114.789 KiB           
File                     : /Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A1.mzML

> 
> plot(s[[1]])
> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A3.mzML")
Reading spectrum from ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A3.mzML’ ...
Found mzML document (version: 1.1).
Found 1 spectrum.
Processing spectrum 1/1 (id: file=_x0032_0261110_54_121kDa_A3_x002f_0_A3_x002f_1_x002f_1SLin_x002f_fid) ...
Look for '<fileChecksum>' position ...
Calculating sha1-sum for ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A3.mzML’: 0645b4004613dbb0f96517eb06b9dd54b4d50544
> 
> s
[[1]]
S4 class type            : MassSpectrum          
Number of m/z values     : 7210                  
Range of m/z values      : 53997.617 - 120694.297
Range of intensity values: 8.6e+01 - 2.382e+03   
Memory usage             : 114.789 KiB           
File                     : /Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A3.mzML

> 
> plot(s[[1]])
> ## import dataset
> install.packages(c("MALDIquant", "MALDIquantForeign"))
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquant_1.22.3.tgz'
trying URL 'https://cran.rstudio.com/bin/macosx/sonoma-arm64/contrib/4.6/MALDIquantForeign_0.14.1.tgz'

The downloaded binary packages are in
	/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T//RtmpcyWq1n/downloaded_packages
> library("MALDIquant")
> library("MALDIquantForeign")
> supportedFileFormats()
$import
 [1] "txt"       "tab"       "csv"       "fid"       "ciphergen" "mzxml"     "mzml"      "imzml"    
 [9] "analyze"   "cdf"       "msd"      

$export
[1] "tab"   "csv"   "msd"   "mzml"  "imzml"

> 
> 
> 
> s<-importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML")
Reading spectrum from ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML’ ...
Found mzML document (version: 1.1).
Found 1 spectrum.
Processing spectrum 1/1 (id: file=_x0032_0261110_54_121kDa_A4_x002f_0_A4_x002f_1_x002f_1SLin_x002f_fid) ...
Look for '<fileChecksum>' position ...
Calculating sha1-sum for ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML’: 7569acbad2b40e5e81bd719353c0e294c3d30126
> 
> s
[[1]]
S4 class type            : MassSpectrum          
Number of m/z values     : 7210                  
Range of m/z values      : 53997.617 - 120694.297
Range of intensity values: 8.9e+01 - 1.209e+03   
Memory usage             : 114.789 KiB           
File                     : /Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML

> 
> plot(s[[1]])
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> library(MALDIquant)
> sp <- smoothIntensity(s[[1]], method = "SavitzkyGolay", halfWindowSize = 50)
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = 100, SNR = 3)
> data.frame(mz = round(mass(pk)), intensity = intensity(pk), snr = snr(pk))
      mz intensity        snr
1  64580 943.01568 173.714935
2  83489  26.05549   4.799737
3  92716  49.84802   9.182609
4 101094  17.37043   3.199845
5 117994  91.81803  16.913996
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> library(MALDIquant)
> sp <- smoothIntensity(s[[1]], method = "SavitzkyGolay", halfWindowSize = 50)
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = 100, SNR = 3)
> data.frame(mz = round(mass(pk)), intensity = intensity(pk), snr = snr(pk))
      mz intensity        snr
1  64580 943.01568 173.714935
2  83489  26.05549   4.799737
3  92716  49.84802   9.182609
4 101094  17.37043   3.199845
5 117994  91.81803  16.913996
> library(MALDIquant)
> sp <- smoothIntensity(s[[1]], method = "SavitzkyGolay", halfWindowSize = 50)
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = 100, SNR = 2)
> data.frame(mz = round(mass(pk)), intensity = intensity(pk), snr = snr(pk))
      mz intensity        snr
1  55684  11.13934   2.052001
2  64580 943.01568 173.714935
3  76967  16.09485   2.964867
4  83489  26.05549   4.799737
5  92716  49.84802   9.182609
6 101094  17.37043   3.199845
7 117994  91.81803  16.913996
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> library(MALDIquant)
> sp <- smoothIntensity(s[[1]], method = "SavitzkyGolay", halfWindowSize = 50)
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = 100, SNR = 4)
> data.frame(mz = round(mass(pk)), intensity = intensity(pk), snr = snr(pk))
      mz intensity        snr
1  64580 943.01568 173.714935
2  83489  26.05549   4.799737
3  92716  49.84802   9.182609
4 117994  91.81803  16.913996
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> library(MALDIquant)
> sp <- smoothIntensity(s[[1]], method = "SavitzkyGolay", halfWindowSize = 50)
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = 100, SNR = 1)
> data.frame(mz = round(mass(pk)), intensity = intensity(pk), snr = snr(pk))
       mz  intensity        snr
1   54659   7.608634   1.401603
2   55684  11.139337   2.052001
3   57605   8.276253   1.524586
4   64580 943.015684 173.714935
5   69697   7.334424   1.351090
6   71450   8.273594   1.524096
7   74117  10.524756   1.938788
8   76967  16.094853   2.964867
9   78256   8.970433   1.652463
10  79579  10.181066   1.875476
11  83489  26.055488   4.799737
12  92716  49.848015   9.182609
13  97645  10.739944   1.978428
14 101094  17.370434   3.199845
15 104474   8.849325   1.630153
16 105852   5.852196   1.078045
17 107516   6.048325   1.114175
18 110084   9.441672   1.739271
19 111429  10.265724   1.891071
20 113549   9.218584   1.698175
21 117994  91.818031  16.913996
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> ## =====================================================================
> ## Intact protein mass from all MALDI replicate spots  (CHEM 124, Lab 4)
> ##
> ## For every intact-protein MALDI file this script:
> ##   1. smooths the spectrum and removes the baseline
> ##   2. finds the [M+H]+ (1+) ion = tallest peak above min_1plus_mz
> ##   3. looks for the 2+ and 3+ ions of the same protein
> ##   4. converts every ion to neutral mass:  M = z * (m/z) - z * 1.007276
> ##   5. reports mean +/- SD per mass window and charge state,
> ##      plus the error vs. the reference mass (BSA)
> ## It also saves a labeled plot of each spectrum for your report.
> ## =====================================================================
> 
> library(MALDIquant)
> library(MALDIquantForeign)
> 
> ## ---------------- settings you might change ----------------
> data_dir     <- "/Users/johnmicheletos/Luci&Nick_2"
> file_regex   <- "kDa_.*\\.mzML$"  # only MALDI files (names contain "kDa"); skips Thor
> ref_mass     <- 66432             # BSA mature chain (UniProt P02769, res. 25-607), average mass, Da
> proton       <- 1.007276
> min_1plus_mz <- 50000             # the 1+ ion must be above this (stops a big 2+ being mistaken for the 1+)
> smooth_mz    <- 400               # smoothing half-window, in m/z units
> peak_mz      <- 800               # peak-picking half-window, in m/z units
> snr_min      <- 3                 # minimum signal-to-noise for a peak
> z_window     <- 0.06              # accept a 2+/3+ peak within +/-6% of where it is predicted
> save_plots   <- TRUE
> ## -----------------------------------------------------------
> 
> files <- list.files(data_dir, pattern = file_regex, full.names = TRUE)
> if (length(files) == 0) stop("No files matched - check data_dir and file_regex")
> cat("Files analysed:\n"); print(basename(files))
Files analysed:
[1] "20261110_20_80kDa_A3.mzML"  "20261110_54_121kDa_A1.mzML" "20261110_54_121kDa_A3.mzML"
[4] "20261110_54_121kDa_A4.mzML"
> 
> # convert a width in m/z units into a number of data points for this spectrum
> to_points <- function(spec, width_mz) {
+     step <- median(diff(mass(spec)))
+     max(3L, as.integer(round(width_mz / step)))
+ }
> 
> analyse_file <- function(f) {
+     spec <- importMzMl(f, verbose = FALSE)[[1]]
+     sp <- smoothIntensity(spec, method = "SavitzkyGolay",
+                           halfWindowSize = to_points(spec, smooth_mz))
+     sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
+     pk <- detectPeaks(sp, method = "MAD",
+                       halfWindowSize = to_points(sp, peak_mz), SNR = snr_min)
+     
+     mz <- mass(pk); it <- intensity(pk); sn <- snr(pk)
+     cand <- which(mz > min_1plus_mz)
+     if (length(cand) == 0) {
+         warning("No 1+ peak above ", min_1plus_mz, " in ", basename(f)); return(NULL)
+     }
+     
+     # 1+ ion = tallest peak above min_1plus_mz
+     i1 <- cand[which.max(it[cand])]
+     M1 <- mz[i1] - proton
+     idx <- i1; zs <- 1
+     
+     # 2+ and 3+ ions of the same protein (only if inside this file's m/z range)
+     for (z in 2:3) {
+         pred <- (M1 + z * proton) / z
+         hit  <- which(abs(mz - pred) / pred <= z_window)
+         if (length(hit) > 0) {
+             idx <- c(idx, hit[which.max(it[hit])]); zs <- c(zs, z)
+         }
+     }
+     
+     out <- data.frame(file = basename(f), z = zs, mz = round(mz[idx], 1),
+                       M = round(zs * mz[idx] - zs * proton, 1),
+                       intensity = round(it[idx], 1), snr = round(sn[idx], 1))
+     
+     if (save_plots) {
+         fig_dir <- file.path(data_dir, "figures")
+         dir.create(fig_dir, showWarnings = FALSE)
+         png(file.path(fig_dir, sub("\\.mzML$", "_peaks.png", basename(f))),
+             width = 1800, height = 1100, res = 200)
+         plot(sp, main = basename(f), sub = "", xlab = "m/z", ylab = "intensity")
+         labelPeaks(pk, index = idx, labels = paste0(zs, "+  ", round(mz[idx])),
+                    underline = FALSE, cex = 0.8)
+         dev.off()
+     }
+     out
+ }
> 
> res <- do.call(rbind, lapply(files, analyse_file))
> 
> # spot (A1, A3...) and mass window (54_121kDa...) from the file name
> res$spot    <- sub(".*_([A-Za-z][0-9]+)\\.mzML$", "\\1", res$file)
> res$window  <- sub("^[0-9]+_([0-9]+_[0-9]+kDa)_.*$", "\\1", res$file)
> res$err_Da  <- round(res$M - ref_mass, 1)
> res$err_pct <- round((res$M - ref_mass) / ref_mass * 100, 2)
> res$err_ppm <- round((res$M - ref_mass) / ref_mass * 1e6)
> 
> cat("\n=== Every ion found ===\n")

=== Every ion found ===
> print(res[, c("window", "spot", "z", "mz", "M", "snr", "err_Da", "err_pct", "err_ppm")],
+       row.names = FALSE)
    window spot z      mz       M   snr  err_Da err_pct err_ppm
  20_80kDa   A3 1 64204.2 64203.2 330.5 -2228.8   -3.36  -33550
  20_80kDa   A3 2 33221.1 66440.2 153.3     8.2    0.01     123
  20_80kDa   A3 3 22281.0 66840.1  22.2   408.1    0.61    6143
 54_121kDa   A1 1 64909.5 64908.5  85.8 -1523.5   -2.29  -22933
 54_121kDa   A3 1 64424.6 64423.6 211.5 -2008.4   -3.02  -30232
 54_121kDa   A4 1 64554.4 64553.4 162.7 -1878.6   -2.83  -28279
> 
> # mean +/- SD of M for each mass window and charge state
> summarise <- function(d, label) {
+     m <- mean(d$M)
+     data.frame(group = label, n = nrow(d), mean_M = round(m, 1),
+                sd_M = round(if (nrow(d) > 1) sd(d$M) else NA, 1),
+                err_Da = round(m - ref_mass, 1),
+                err_pct = round((m - ref_mass) / ref_mass * 100, 2),
+                err_ppm = round((m - ref_mass) / ref_mass * 1e6))
+ }
> groups <- split(res, list(res$window, res$z), drop = TRUE)
> summ <- do.call(rbind, lapply(names(groups), function(g) {
+     d <- groups[[g]]; summarise(d, paste0(d$window[1], ", ", d$z[1], "+"))
+ }))
> summ <- rbind(summ, summarise(res[res$z == 1, ], "all windows, 1+ only"))
> 
> cat("\n=== Average neutral mass M (Da) vs reference", ref_mass, "Da ===\n")

=== Average neutral mass M (Da) vs reference 66432 Da ===
> print(summ, row.names = FALSE)
                group n  mean_M  sd_M  err_Da err_pct err_ppm
         20_80kDa, 1+ 1 64203.2    NA -2228.8   -3.36  -33550
        54_121kDa, 1+ 3 64628.5 251.0 -1803.5   -2.71  -27148
         20_80kDa, 2+ 1 66440.2    NA     8.2    0.01     123
         20_80kDa, 3+ 1 66840.1    NA   408.1    0.61    6143
 all windows, 1+ only 4 64522.2 295.3 -1909.8   -2.87  -28749
> 
> write.csv(res,  file.path(data_dir, "intact_mass_all_ions.csv"), row.names = FALSE)
> write.csv(summ, file.path(data_dir, "intact_mass_summary.csv"),  row.names = FALSE)
> cat("\nSaved intact_mass_all_ions.csv, intact_mass_summary.csv",
+     if (save_plots) "and labeled plots in /figures", "to", data_dir, "\n")

Saved intact_mass_all_ions.csv, intact_mass_summary.csv and labeled plots in /figures to /Users/johnmicheletos/Luci&Nick_2 
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/8b2bc664-07ab-4027-a396-743ac82605e2.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> library(MALDIquant); library(MALDIquantForeign)
> d     <- "/Users/johnmicheletos/Luci&Nick_2"
> spots <- c("A1", "A3", "A4")
> f     <- file.path(d, paste0("20261110_54_121kDa_", spots, ".mzML"))
> 
> par(mfrow = c(3, 1), mar = c(4, 4, 2, 1))   # 3 panels stacked
> for (i in seq_along(f)) {
+     s <- importMzMl(f[i], verbose = FALSE)[[1]]
+     plot(s, main = paste0("(", letters[i], ") Spot ", spots[i]), sub = "",
+          xlab = "m/z", ylab = "Intensity (a.u.)")
+ }
> par(mfrow = c(1, 1))                        # back to one plot at a time
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> s4 <- importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML")[[1]]
Reading spectrum from ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML’ ...
Found mzML document (version: 1.1).
Found 1 spectrum.
Processing spectrum 1/1 (id: file=_x0032_0261110_54_121kDa_A4_x002f_0_A4_x002f_1_x002f_1SLin_x002f_fid) ...
Look for '<fileChecksum>' position ...
Calculating sha1-sum for ‘/Users/johnmicheletos/Luci&Nick_2/20261110_54_121kDa_A4.mzML’: 7569acbad2b40e5e81bd719353c0e294c3d30126
> plot(s4, main = "Spot A4, m/z 54,000-121,000", sub = "",
+      xlab = "m/z", ylab = "Intensity (a.u.)")
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/33beb553-ed54-4f4d-b485-4d9fb9438408.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/e5d43139-1fee-43d8-b139-62b5002e2bd8.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
Error in readChar(con, 5L, useBytes = TRUE) : cannot open the connection
In addition: 
Warning message:
In readChar(con, 5L, useBytes = TRUE) :
  cannot open compressed file '/var/folders/67/tdx5ly2s2yddn3lhhlb507b80000gn/T/RtmpcyWq1n/rs-graphics-28013d4e-48f7-4c47-91b7-1b81c164e153/1f3e46ed-34e1-4e56-963b-2cba1f5c848b.snapshot', probable reason 'No such file or directory'
Graphics error: Plot rendering error
> ## Figure: spot A3, m/z 20,000-80,000, with the 1+, 2+ and 3+ ions labeled.
> ## Draws straight into a PNG file, so RStudio's Plots pane (and its broken
> ## history) is never used. The finished image opens in Preview.
> 
> library(MALDIquant)
> library(MALDIquantForeign)
> 
> graphics.off()   # closes RStudio's broken plot device; your data are untouched
> 
> f   <- "/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML"
> out <- "/Users/johnmicheletos/Luci&Nick_2/figures/Figure_20-80kDa_A3.png"
> dir.create(dirname(out), showWarnings = FALSE)
> 
> raw <- importMzMl(f, verbose = FALSE)[[1]]
> 
> # locate the three peaks (same settings as intact_mass_average.R)
> step <- median(diff(mass(raw)))
> sp <- smoothIntensity(raw, method = "SavitzkyGolay", halfWindowSize = round(400 / step))
> sp <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk <- detectPeaks(sp, method = "MAD", halfWindowSize = round(800 / step), SNR = 3)
> idx <- sapply(c(64204, 33221, 22281), function(x) which.min(abs(mass(pk) - x)))
> 
> labels <- list(
+     function(m) bquote("[M+H]"^"+"   ~ .(m)),
+     function(m) bquote("[M+2H]"^"2+" ~ .(m)),
+     function(m) bquote("[M+3H]"^"3+" ~ .(m))
+ )
> 
> png(out, width = 2000, height = 1200, res = 220)
> plot(raw, main = "Spot A3, m/z 20,000-80,000", sub = "",
+      xlab = "m/z", ylab = "Intensity (a.u.)",
+      ylim = c(0, max(intensity(raw)) * 1.15))
> for (i in 1:3) {
+     x <- mass(pk)[idx[i]]
+     y <- max(intensity(raw)[abs(mass(raw) - x) < 500])   # top of the raw peak
+     text(x, y, labels[[i]](format(round(x), big.mark = ",")), pos = 3, cex = 0.85)
+ }
> dev.off()
null device 
          1 
> 
> cat("Saved:", out, "\n")
Saved: /Users/johnmicheletos/Luci&Nick_2/figures/Figure_20-80kDa_A3.png 
> if (Sys.info()[["sysname"]] == "Darwin") system(paste("open", shQuote(out)))
> 
> ## Figure: spot A3, m/z 20,000-80,000, with the 1+, 2+ and 3+ ions labeled.
> > ## Draws straight into a PNG file, so RStudio's Plots pane (and its broken
Error: unexpected '>' in ">"

> ## Figure: spot A3, m/z 20,000-80,000, with the 1+, 2+ and 3+ ions labeled.
> > ## Draws straight into a PNG file, so RStudio's Plots pane (and its broken
Error: unexpected '>' in ">"

> library(MALDIquant); library(MALDIquantForeign)
> 
> raw  <- importMzMl("/Users/johnmicheletos/Luci&Nick_2/20261110_20_80kDa_A3.mzML", verbose = FALSE)[[1]]
> step <- median(diff(mass(raw)))
> sp   <- smoothIntensity(raw, method = "SavitzkyGolay", halfWindowSize = round(400 / step))
> sp   <- removeBaseline(sp, method = "SNIP", iterations = 100)
> pk   <- detectPeaks(sp, method = "MAD", halfWindowSize = round(800 / step), SNR = 1)
> 
> top <- order(intensity(pk), decreasing = TRUE)[1:10]
> data.frame(mz        = round(mass(pk)[top], 1),
+            intensity = round(intensity(pk)[top], 1),
+            snr       = round(snr(pk)[top], 1))
        mz intensity   snr
1  64204.2     479.6 330.5
2  33221.1     222.4 153.3
3  22281.0      32.2  22.2
4  43969.9      20.7  14.3
5  70460.6       5.4   3.7
6  76533.5       5.4   3.7
7  79459.2       4.7   3.2
8  72040.0       4.5   3.1
9  53214.0       4.0   2.8
10 37122.0       4.0   2.8
