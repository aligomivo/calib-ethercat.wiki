# Calibration of Deterministic IMU Errors 


## 1. ABSTRACT 


The LSM6DS3 is a MEMS navigation system that includes an accelerometer and gyroscope, as well as other navigation sensors. Commercial grade IMUs produce poor performance on their own, and before using filters and algorithms allowing to calculate the position, a calibration must first be applied to the device in order to eliminate deterministic error measurement.This wiki focuses on a separate calibration of each of the sensors - an accelerometer and a gyroscope . (there is also stochastic errors that will be discussed after in the non-linear part (the non-linear is modelled with a stochastic process))

## 2. Deterministic Error 


Deterministic errors are due to manufacturing and mounting defects and can be calibrated out from the data. we have three deterministic errors : the misalignment errors are the result of non-orthogonality of the sensor axes and are usually treated
as deterministic error. The scale factor represents the sensibility of the sensor, and it is the result of manufacturing tolerances or aging, in the case of the bias, the bias turn-on is constant, but it varies from turn-on to turn-on and is considered as a deterministic error. An additional factor that also affects the inertial sensors based on MEMS technology is the temperature. 

### 2.1 Fixed Bias


Gyroscopes and accelerometers inside an IMU all exhibit some finite measured output, even under the absence of rotation or acceleration. This is called bias error, 

#### Accelerometer Fixed Bias

The accelerometer fixed bias is the difference between the ideal 0g output and the 0g output reported by the sensor. And can be calculated by :
   - Placing the sensor module on a flat horizontal surface.(or an approximately horizontal surface )
   - Read the outputs and Rotate  the  sensor  module  180  degrees  on  the  surface  so  that  it  is  facing  the  opposite direction ( respectively for all axis )

![biais_imu](/uploads/bb11beb0612bf1970f4c4df831d62d7f/biais_imu.jpg)

   - Calculate the sensor module biases (Just the average value of the measurements on the aligned axes are used in this calculation):

```math
B_a=\begin{pmatrix}
b_x \\
b_y \\
b_z
\end{pmatrix}
; b_x=(\frac{a_{x,+}+a_{x,-}}{2})
;b_y=(\frac{a_{y,+}+a_{y,-}}{2})
;b_z=(\frac{a_{z,+}+a_{z,-}}{2})
```
The value calculated for local gravity was g = 9.81361 m/s² based on the geodetic coordinates of Wandercraft.
The fixed bias data for the accelerometer: 
```math
B_a=\begin{pmatrix}
-0.02451778 \\
0.10838041 \\
0.18118252
\end{pmatrix}
```

#### Gyroscope Fixed Bias

Gyroscopes can be used to measure the earth’s rotation rate while sitting still. To offset the effect of earth rate,the sense-axis is once again aligned in opposite orientations to find the bias:

```math
B_g=\begin{pmatrix}
w_x \\
w_y \\
w_z
\end{pmatrix}
; w_x=(\frac{w_{x,+}+w_{x,-}}{2})
;w_y=(\frac{w_{y,+}+w_{y,-}}{2})
;w_z=(\frac{w_{z,+}+w_{z,-}}{2})
```
The fixed bias data for the gyroscope : 
```math
B_g=\begin{pmatrix}
-0.00118746 \\
-0.00224213 \\
0.0034818 
\end{pmatrix}
```

### 2.2 Scale-factor error

Scale factor or sensitivity is the ratio between the measured output and the change in sense input. In general, scale factor is the slope of a straight line fitted by a least-squares method on a plot of the sensor output over the full input range. Scale-factor error is the ratio of the output error (deviation from the fitted straight line slope) over the input and is typically expressed as a percentage or ppm (parts per million). In both accelerometer and gyro, the scale-factor error will usually not be as large a contributor to total error as bias error is, but you may still need to correct it.

#### Accelerometer scale-factor error

The effect of accelerometer scale-factor error is similar to that of bias error, except that the error term increases as the input acceleration increases. And can be calculated by, once again, only uses the measurements taken on the aligned sense-axis :

```math
Sf_a=\begin{pmatrix}
S_{a,x} &0 &0 \\
0 &S_{a,y} &0  \\
0 &0 &S_{a,z}
\end{pmatrix}-I_{3,3}
; S_{a,x}=(\frac{a_{x,+}-a_{x,-}}{2g_l})
;S_{a,y}=(\frac{a_{y,+}+a_{y,-}}{2g_l})
;S_{a,z}=(\frac{a_{z,+}+a_{z,-}}{2g_l})
```
The value calculated for the scale-factor s presented below in parts per million : 

```math
Sf_a=\begin{pmatrix}
818.72 &0 &0 \\
0 &8300.11 &0  \\
0 &0 &1842.05
\end{pmatrix}
```

#### Gyroscope Scale Factor

To calculate the scale-factor of the gyroscope we have to rotate it in a constant speed and collect data , and due to missing of adequate materials this error have not been calculated.


### 2.3 Misalignment error

#### Accelerometer Misalignment

Accelerometer misalignment is calculated in a similar way to the scale factor, but instead of measuring along the gravity aligned axis, the two non-gravity axes are measured to find the cross-coupling.

```math
Ms_a=\begin{pmatrix}
0 &m_{a,xy} &m_{a,xz} \\
m_{a,yx} &0 &m_{a,yz}  \\
m_{a,zx} &m_{a,zy} &0
\end{pmatrix}=
\begin{pmatrix}
0 &a_{y,+}-a_{y,-} &a_{z,+}+a_{z,-} \\
a_{x,+}-a_{x,-} &0 &a_{z,+}+a_{z,-} \\
a_{x,+}+a_{x,-} &a_{y,+}-a_{y,-}  &0
\end{pmatrix}\frac{1}{2g_l}
```
the calculated misalignment : 
```math
Ms_a=\begin{pmatrix}
0 &3.21491530e-05 &4.45916040e-06 \\
-3.21491530e-05 &0 &-2.76899926e-05  \\
-4.45916040e-06 &2.76899926e-05 &0
\end{pmatrix}
```
### 2.4 IMU Measurement Error Model

The complete sensor error model for the accelerometer is :
```math
A_{out,31}= B_a + (I_{3,3} + M_a ).A_{in,3,1} + w_a
```
with 

```math   
w_a 
``` 

is the white noise which is a stochastic error and I admit for the moment that by averaging the samples we eliminate it (what's not totally true but for the moment it acceptable )


the model became :
 
```math
A_{out,31}= (I_{3,3} + M_a )^{-1}(A_{in,3,1} - B_a )
```
And error model for the gyroscope is 

```math
W_{out,3,1} = W_{in,3,1} - B_g
```
## 3. Results
### Accelerometer calibration

 >put the graphics with comments

![acc_x_p|small](/uploads/1dd5f2beac454a35b9fbbc8cb96419b4/acc_x_p.png)
![acc_x_n|small](/uploads/7cd295c6a8b0240f104f86b38ac6eecb/acc_x_n.png)
![acc_y_p|small](/uploads/7bef99034f683271972acd14c77d4d3e/acc_y_p.png)
![acc_y_no|small](/uploads/d75f4feb1d0b553644161e95980db562/acc_y_no.png)
![acc_z_p|small](/uploads/d0c360fd972e30e991d4b8bdb6af04df/acc_z_p.png)
![acc_z_n|small](/uploads/f095cf4bb1dfe7d21f3a972b457c0b8a/acc_z_n.png)


![acc_y_p_nc](/uploads/776d7815b37a7317985382a14df9d6f7/acc_y_p_nc.png)

![acc_y_p_cal](/uploads/870b6012b8fba3cc04df71475f6b8f6f/acc_y_p_cal.png)


### Gyroscope calibration

 >create the graphics and put them with comments 

## 4. Thermal drift of Deterministic errors

Deterministic errors discussed above varies when operated under different temperatures.In real tests, we find that the IMU sensor errors, not only biases, but also scale factors and non-orthogonalities, may vary with temperature. There are two main approaches for thermal testing :
   - Soak method : Enclosed the IMU in the thermal chamber to stabilize at a particular temperature corresponding to the temperature of the thermal chamber and then record the data.
   - thermal Ramp : the IMU temperature is linearly increased or decreased for a certain period of time.

As we don't have a thermal chamber we are going to use the Ramp method, which removes the time-consuming process of stabilizing the sensor temperature.

I tested the IMU calibration results at more than 8 temperature points, by using a heating resistor to heat, and to maintain the temperature at a fixed point, I have confine the IMU with sponge's piece to kept the temperature for a while.

> 2 pictures (confined IMU and heating IMU)


 
 

### Relationship between IMU errors and temperature

Figure 1 shows the results of the biases, Scale factor and misalignement errors of accelerometer with the Ramp method.

![bias_comparaison_final_acc_plot](/uploads/8e826c8317a677ca9dd718e679ad9f0c/bias_comparaison_final_acc_plot.png)

![scale_factor_comparaison_plot](/uploads/a3e8d0d292dd64a971cbdefdae78fa70/scale_factor_comparaison_plot.png)

![bias_comparaison_final_gyro_plot](/uploads/ed6f61355a6f57364fca4b8edffcff24/bias_comparaison_final_gyro_plot.png)


It is clear that the IMU errors varied with the temperature,especially the fixed bias that reach 5% ( for the accelerometer ) and 8% ( for the gyroscope ) of change over the entire temperature range, and the scale factor 2% and for the misalignement error it seems that's not affected by temperature change (about 0.01% of change ).

In order to compensate for the thermal drift we will neglect the misalignement error changes with the temperature, and find a model for bias and scale factor errors. A third order polynomial was fitted to the calculated biases and scale factors to obtain a continuous temperature compensation .

```math
y(T) = c_{0} + c_{1}*T + c_{2}*T^2 + c_{3}*T^3
```
where C0 , C1 , C2 and C3 are constants that will be determined with the least squares method  

Figure below shows the evolution over temperature of the bias and scale factor errors and the model proposed.

![bias_temp](/uploads/666fcd1ab945e66e97eb0f002fca0456/bias_temp.png) 

![sf_temp](/uploads/539da6ddfe466dd0c80ca910933cf6a0/sf_temp.png)

![Gyro_bias_evo_temp_equa](/uploads/f153647356456fa8bf360ec1efef4b16/Gyro_bias_evo_temp_equa.png)


Finally we generate the model below that compensate the thermal drift :
```math
           Y_{b} = E_{b}.X + B_{b}       &     Y_{sf} = E_{sf}.X + B_{sf} 
```
where Ei is coefficient matrix and X is Temperature vector and Bi is the vector of different C0; i={b,sf}.  

the same experience for the same IMU in different board :
![diff_b_acc](/uploads/01d336d082f1abbd3596b6e8356dab7b/diff_b_acc.png)
![diff_b_gyro](/uploads/869c32cd3a80e1dbadf007b4677506e5/diff_b_gyro.png)
![diff_sf_acc](/uploads/36abacc9dcbcdf66bdd2d8ce25667ecd/diff_sf_acc.png)

## Conclusion