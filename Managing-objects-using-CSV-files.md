# Managing objects using CSV files

You can manage objects in DeepskyLog by composing a script with commands:

+ Every command uses one line in a CSV-file.
+ Every command consists of an instruction, an object and two columns of data.

A [small movie](https://github.com/DeepskyLog/Documents/blob/master/HowTos/Manage%20objects%20using%20CSV%20file.mp4?raw=true) where to upload the CSV-file. You need to be logged in as administrator to be able to do this!

The possible commands are:

+ **NO**: New Object, data1= catalog, data2=number in catalog

Example:

`NO;Kemble 2;Kemble;2`

+ **AN**: Alternative name, data1= catalog, data2=nummer in catalog

Example:

`AN;M 31;NGC;205`

+ **NN**: New name, gives a new name to an object

Example:

`NN;MCG -3+2+22;PGC;5646`

+ **RAN**: Remove Alternative Name

In the following example, you can see that the catalog is empty. This is because the alternative name does not have a catalog.

`RAN;M 31;;The Andromeda Galaxy`

`AN;M 31;;Andromeda Galaxy`
  
+ **PO**: Part Of

Example:

`PO;M 66;Arp;317`
 
+ **RPO**: remove part of

Example:

`RPO;M 66;Arp 317`
 
+ **RRO**: Remove object and replace observations of this object by observations of Object

Example:

`RRO;Kemble's Cascade;Kemble;1`

`AN;Kemble 1;;Kemble's Cascade`
 
+ **RA**: set RA,data1=empty,data2=ra in decimal notation (eg 12h30 = 12.5)

Example:

`RA;Arp 123;;12.5`
 
+ **DE**: set declination,data1=empty,data2=declination in decimal notation (eg 12d30 = 12.5)

Example:

`DE;Arp 123;;75.20`
 
+ **CON**: set constellation (attention: 3 CHARACTERS!)

Example:

`CON;M 31;AND`
 
+ **TYP**: set object type (attention 5 CHARACTERS!)

Example:

`TYP;M 31;;GALAX`
 
+ **MG**: magnitude, if not known, the value to add is 99.9

Example:

`MG;M 31;;5.0`
 
+ **SB**: surface brightness, if not known, the value to add is 99.9

Example:

`SB;M 31;;10.0`
 
+ **D1**: diameter 1 in Arc SECONDS!

Example:

`D1;M 31;;600`
 
+ **D2**: diameter 2 in arc seconds!
 
+ **PA**: position angle, if not know, use the value 999

Example:

`PA;M 31;;45`

+ **NOC**: New Object Complete, this will give all information in one go. 

Example:

`NOC;Arp 142;Arp;142;GALXY;HYA;9.629;2.76;13.9;99.9;90;48;999`

`NOC;object;catalog;index;type;constellation;ra;decl;mag;sb;diam1;diam2;pa` 

+ **DESC**: Object - [empty] - description text

Example:

`DESC;NGC 1;;NumberOneGalaxy`

**The script stops when an empty line is encountered!!**
 
## Examples 

### Create new objects
    NOC;MAC 0937+0246;MAC;0937+0246;GALXY;HYA;9.629;2.76;0;99.9;42;12;999
    NOC;Arp 142;Arp;142;GALXY;HYA;9.629;2.76;13.9;99.9;90;48;999
    NOC;Arp 143;Arp;143;GALXY;LYN;7.781333333;39.03166667;13.9;99.9;108;72;999
    NOC;Arp 144;Arp;144;GALXY;CET;0.1075;-13.41666667;14.4;99.9;60;42;999
    NOC;UGC 1840;UGC;1840;GALXY;AND;2.3855;41.37;13.8;99.9;84;60;999
    NOC;Arp 146;Arp;146;GALXY;CET;0.112333333;-6.636666667;16.3;99.9;42;36;999
    NOC;PGC 509;PGC;509;GALXY;CET;0.112333333;-6.636666667;16.3;99.9;18;12;999
    NOC;PGC 510;PGC;510;GALXY;CET;0.112333333;-6.636666667;16.3;99.9;42;36;999
    NOC;Arp 147;Arp;147;GALXY;CET;3.1885;1.313333333;14.3;99.9;30;24;999
    NOC;IC 298;IC;298;GALXY;CET;3.1885;1.313333333;14.3;99.9;30;24;999
    NOC;IC 298A;IC;298A;GALXY;CET;3.1885;1.313333333;15.1;99.9;0;0;999
### Set part-of
    PO;NGC 2937;Arp;142
    PO;NGC 2936;Arp;142
    PO;MAC 0937+0246;Arp;142
    PO;NGC 2445;Arp;143
    PO;NGC 2444;Arp;143
    PO;NGC 7828;Arp;144
    PO;NGC 7829;Arp;144
    PO;PGC 509;Arp;146
    PO;PGC 510;Arp;146
    PO;IC 298;Arp;147
    PO;IC 298A;Arp;147
### Create alternative names
    AN;MCG +5-31-135;Arp;139
    AN;UGC 3730;Arp;141
    AN;UGC 1840;Arp;145

## Codes for constellations
+ AND = "Andromeda";
+ ANT = "Antlia";
+ APS = "Apus";
+ AQR = "Aquarius";
+ AQL = "Aquila";
+ ARA = "Ara";
+ ARI = "Aries";
+ AUR = "Auriga";
+ BOO = "Bootes";
+ CAE = "Caelum";
+ CAM = "Camelopardalis";
+ CNC = "Cancer";
+ CVN = "Canes Venatici";
+ CMA = "Canis Major";
+ CMI = "Canis Minor";
+ CAP = "Capricornus";
+ CAR = "Carina";
+ CAS = "Cassiopeia";
+ CEN = "Centaurus";
+ CEP = "Cepheus";
+ CET = "Cetus";
+ CHA = "Chamaeleon";
+ CIR = "Circinus";
+ COL = "Columba";
+ COM = "Coma Berenices";
+ CRA = "Corona Australis";
+ CRB = "Corona Borealis";
+ CRV = "Corvus";
+ CRT = "Crater";
+ CRU = "Crux";
+ CYG = "Cygnus";
+ DEL = "Delphinus";
+ DOR = "Dorado";
+ DRA = "Draco";
+ EQU = "Equuleus";
+ ERI = "Eridanus";
+ FOR = "Fornax";
+ GEM = "Gemini";
+ GRU = "Grus";
+ HER = "Hercules";
+ HOR = "Horologium";
+ HYA = "Hydra";
+ HYI = "Hydrus";
+ IND = "Indus";
+ LAC = "Lacerta";
+ LEO = "Leo";
+ LMI = "Leo Minor";
+ LEP = "Lepus";
+ LIB = "Libra";
+ LUP = "Lupus";
+ LYN = "Lynx";
+ LYR = "Lyra";
+ MEN = "Mensa";
+ MIC = "Microscopium";
+ MON = "Monoceros";
+ MUS = "Musca";
+ NOR = "Norma";
+ OCT = "Octans";
+ OPH = "Ophiuchus";
+ ORI = "Orion";
+ PAV = "Pavo";
+ PEG = "Pegasus";
+ PER = "Perseus";
+ PHE = "Phoenix";
+ PIC = "Pictor";
+ PSC = "Pisces";
+ PSA = "Pisces Austrinus";
+ PUP = "Puppis";
+ PYX = "Pyxis";
+ RET = "Reticulum";
+ SGE = "Sagitta";
+ SGR = "Sagittarius";
+ SCO = "Scorpius";
+ SCL = "Sculptor";
+ SCT = "Scutum";
+ SER = "Serpens";
+ SEX = "Sextans";
+ TAU = "Taurus";
+ TEL = "Telescopium";
+ TRA = "Triangulum Australe";
+ TRI = "Triangulum";
+ TUC = "Tucana";
+ UMA = "Ursa Major";
+ UMI = "Ursa Minor";
+ VEL = "Vela";
+ VIR = "Virgo";
+ VOL = "Volans";
+ VUL = "Vulpecula";

## Codes for object types
+ ASTER = "Asterism";
+ BRTNB = "Bright nebula";
+ CLANB = "Cluster with nebulosity";
+ DS = "Double Star";
+ DRKNB = "Dark nebula";
+ EMINB = "Emission nebula";
+ ENRNN = "Emisson and Reflection nebula";
+ ENSTR = "Emission nebula around a ster";
+ GALCL = "Galaxy cluster";
+ GALXY = "Galaxy";
+ GLOCL = "Globular cluster";
+ GXADN = "Diffuse nebula in galaxy";
+ GXAGC = "Globular cluster in galaxy";
+ GACAN = "Cluster with nebulosity in galaxy";
+ HII = "H-II";
+ LMCCN = "Cluster with nebulosity in LMC";
+ LMCDN = "Diffuse nebula in LMC";
+ LMCGC = "Globular cluster in LMC";
+ LMCOC = "Open cluster in LMC";
+ NONEX = "Nonexistent";
+ OPNCL = "Open cluster";
+ PLNNB = "Planetary nebula";
+ REFNB = "Reflection nebula";
+ RNHII = "Reflection nebula and H-II";
+ SMCCN = "Cluster with nebulosity in SMC";
+ SMCDN = "Diffuse nebula in SMC";
+ SMCGC = "Globular cluster in SMC";
+ SMCOC = "Open cluster in SMC";
+ SNOVA = "Supernova";
+ SNREM = "Supernova remnant";
+ STNEB = "Nebula around star";
+ QUASR = "Quasar";
+ WRNEB = "Wolf Rayet nebula";
+ AA1STAR = "Star";
+ AA3STAR = "3 stars";
+ AA4STAR = "4 stars";
+ AA8STAR = "8 stars";