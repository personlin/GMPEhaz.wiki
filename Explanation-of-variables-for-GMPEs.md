|Variable name | Explanation | Note |
|--------------|-------------|------|
|Mag          | Moment magnitude     |     |
|Rjb          | Joyner and Boore distance (km)|    |
|Rrup         | Rupture distance (km)|     |
|Rhypo        | hypocentral distance (km)     |    |
|Rx           | Rx distance (km)     | Horizontal distance to top edge of rupture    |
|Ry0          | Ry0 distance (km)    | Horizontal distance off the end of rupture    |
|Prd          | Period (sec)         |PGA = 0.0 <BR> PGV = -1.0 <BR> PGD = -2.0|
|ftype        | Style of faulting| **Crustal Models**<BR>0 = Strike-slip<BR>0.5 = Oblique/Reverse<BR>1.0 = Reverse<BR>-0.5 = Oblique/Normal<BR>-1.0 = Normal<BR>**Subduction Models**<BR>0 = interface events <BR>1 = intraslab events <BR>|
|Dip          | Dip angle            |     |
|rupwidth     | Rupture width (km)   |     |
|depth        | Hypocentral depth (km)|    |
|Ztor         | Depth to the top of the rupture (km) |
|hwflag       | Hanging wall flag |0=Footwall<BR>1=hanging wall site|
|forearc      | Forearc flag certain subduction models|0=Forearc site location<BR>1=backarc site location|
|Vs30         | Vs30m value in m/sec |     |
|Vs30_class   | Flag to indicate if Vs30 value | 1=measured<BR> 0=estimated |
|sclass       | Site classification for Zh16Cru, Zh16Inter, <BR>Zh16Slab, Zh16Sub model | 0=Hard Rock<BR>1=SC I<BR>2=SC II<BR>3=SC III<BR>4=SC IV|
|Z1.0         | Depth to the 1.0km/sec (km) |
|Z1.5         | Depth to the 1.5km/sec (km) |
|Z2.5         | Depth to the 2.5km/sec (km) |
|regionflag   | Region adjustment flag for ASK14 model |0=Global<BR>1=Taiwan<BR>2=China<BR>3=Japan|
|regionflag   | Region adjustment flag for CY14 model  |0=Global<BR>1=Japan and Italy <BR>2=Wenchaun|
|regionflag   | Region adjustment flag for CB14 model  |0=California<BR>1=Japan<BR>2=China<BR>3=Italy|
|regionflag   | Region adjustment flag for BSSA14 model|0=Global<BR>1=China-Turkey<BR>2=Italy-Japan|
|regionflag   | Region adjustment flag for KAAH14 model |0=Turkey<BR>1=Iran|
|msasflag     | Aftershock flag for ASK14 model | 0=Mainshock<BR>1=Aftershock|
|basinflag    | Basin adjustments flag for BSSA14 model|0=No<BR>1=YES|
|q0           | Quality factor for GK16 model|                 |
|sourceclass  | Source type for Zh16Cru model |0=crustal<BR>3=Upper mantle|
|sourceclass  | Source type for Zh16Sub model |1=Subduction-Interface<BR>2=Subduction-Slab|
|sourcetype   | Source type for Chao2017 model |0=Crustal<BR>1=Subduction|