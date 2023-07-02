RESOURCE SPECIFICATION.

MOTOR AND ADAPTER CALCULATION.


*ASSUMPTION:  DENSITY OF ACRYALIC SHEET=1.18g/cm^3
              ACCLERATION DUE TO GRAVITY(g)=9.806m/s^2

6.1]MOTOR SELECTION

a)FOR SERVO MOTOR 1(MG996R)
VOLUME 1 =l*b*h
         =27*0.4*4
         =43.2cm^3

VOLUME 2 =14*4*0.2
         =11.2cm^3

VOLUME 3 =3*1*2
         =6cm^3

VOLUME 4 =166*3*0.4
         =19.92cm^3

VOLUME 5 =2*2*2
         =8cm^3


MASS=DENSITY * VOULUME

Mg=90gm

M1=50.976gm

M2=350gm

M3=13.216gm

M4=7.08gm

M5=120gm

M6=23.50gm

M7=100gm

M8=9.2gm
             TOTAL MASS=763.972gm   or 0.7639kg

 -> FORCE CALULATION

force = m*g*u
      =0.7639*9.8*0.4
      =2.99kg m /s^2
  
By converting force into newton:
force =m*g*u*g*9.806
      =2.99*9.806
      =29.363N

->TORQUE CALCULATION

TORQUE=f*r*fos
       =29.363*0.023*1.5
       =1.013N/m
       =1.013/0.098
       =10.33 kg/cm


b]FOR SERVO MOTOR 2
  
TOTAL MASS = M3+M4+M5+M6+M7+M8+Mg
           =362.996gm
           =0.362kg

FORCE CALCULATION

FORCE=m*g*u
     =0.362*9.806*0.4
     =1.419kg m/s^2

By converting force intonewtn
force =m*g*u*9.806
      =1.419*9.806
      =13.914N

TORQUE CALCULATION

TORQUE=f*r*fos
      =13.914*0.023*1.5
      =0.480 N/m
      =0.480/0.098
      =4.89k g/cm
  

c]FOR DC MOTOR

TOTAL MASS=M6+M7+M8+Mg
          =222.7gm
          =0.2227 kg/cm

FORCE CALCULATION 

FORCE=m*g*u
     =0.2227*9.8*0.4
     =0.8729 kg m/s^2

By converting force to newton:

force =m*g*u*9.806
      =0.8729*9.806
      =8.56 N

TORQUE CALCULATION

TORQUE=f*r*fos
      =8.56*0.08*1.5
      =1.02 N/m
      =1.02/0.098
      =9.7 kg/cm


d]FOR SERVO MOTOR 

TOTAL MASS =M7+M8
           =109.2gm
           =0.110 kg

FORCE CALCULATION

FORCE =m*g*u
      =0.110*9.8*0.4
      =0.4312 kg m/s^2

By convertimg to newton
force=m*g*u*9.806
     =4.228N

TORQUE CALCULATION

TORQUE=f*r*fos
      =4.228*0.023*1.5
      =0.116 N/m
      =0.116/0.098
      =1.18 kg/cm