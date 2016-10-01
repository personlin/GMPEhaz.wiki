|Variable name | Explanation | Note |
|--------------|-------------|------|
|Mag          | Moment magnitude     |     |
|Rjb          | Joyner and Boore distance (km)|    |
|Rrup         | Rupture distance (km)|     |
|Rhypo        | hypocentral distance (km)     |    |
|Rx           | Rx distance (km)     |     |
|Ry0          | Ry0 distance (km)    |     |
|Prd          | Period (sec)         |     |
|ftype        | style of faulting| **Crustal Models**<BR>0 = Strike-slip<BR>0.5 = Oblique/Strike-slip<BR>1.0 = Reverse<BR>-0.5 = Oblique/Normal<BR>-1.0 = Normal<BR>**Subduction Models**<BR>0 = interface events <BR>1 = intraslab events <BR>|
|Dip          | dip angle            |     |
|rupwidth     | rupture width (km)   |     |
|depth        | Hypocentral depth (km)|    |
|Ztor         | the depth to the top of the rupture (km) |
|hwflag       | hanging wall flag |0=Footwall<BR>1=hanging wall site|
|forearc      | Forearc flag certain subduction models|0=Forearc site location<BR>1=backarc site location|
|Vs30         | Vs30m value in m/sec |     |
|Vs30_class   | flag to indicate if Vs30 value | 1=measured<BR> 0=estimated |
|sclass       | site classification for Zh16Cru, Zh16Inter, Zh16Slab, Zh16Sub model | 0=Hard Rock<BR>1=SC I<BR>2=SC II<BR>3=SC III<BR>4=SC IV|
|Z1.0         | Depth to the 1.0km/sec (km) |
|Z1.5         | Depth to the 1.5km/sec (km) |
|Z2.5         | Depth to the 2.5km/sec (km) |
|regionflag   | region adjustment flag for ASK14 model |0=Global<BR>1=Taiwan<BR>2=China<BR>3=Japan|
|regionflag   | region adjustment flag for CY14 model  |0=Global<BR>1=Japan and Italy <BR>2=Wenchaun|
|regionflag   | region adjustment flag for CB14 model  |0=California<BR>1=Japan<BR>2=China<BR>3=Italy|
|regionflag   | region adjustment flag for BSSA14 model|0=Global<BR>1=China-Turkey<BR>2=Italy-Japan
|msasflag     | aftershock flag for ASK14 model | 0=Mainshock<BR>1=Aftershock
|basinflag    | Basin Adjustments flag for BSSA14 model|0=No<BR>1=YES|
|region       | region flag for KAAH14 model | 0=Turkey<BR>1 for Iran|
|q0           | Quality factor for GK16 model|                 |
|sourceclass  | source type for Zh16Cru model |0=crustal<BR>3=Upper mantle|
|sourceclass  | source tyoe for Zh16Sub model |1=Subduction - Interface<BR>2=Subduction - Slab|