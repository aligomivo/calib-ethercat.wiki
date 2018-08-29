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

![biais_imu](https://user-images.githubusercontent.com/36259353/44788791-84675080-ab8a-11e8-8a56-56a50b77d7bf.jpg)


   - Calculate the sensor module biases (Just the average value of the measurements on the aligned axes are used in this calculation):

<a href="https://www.codecogs.com/eqnedit.php?latex=B_a=\begin{pmatrix}&space;b_x&space;\\&space;b_y&space;\\&space;b_z&space;\end{pmatrix}&space;;&space;b_x=(\frac{a_{x,&plus;}&plus;a_{x,-}}{2})&space;;b_y=(\frac{a_{y,&plus;}&plus;a_{y,-}}{2})&space;;b_z=(\frac{a_{z,&plus;}&plus;a_{z,-}}{2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?B_a=\begin{pmatrix}&space;b_x&space;\\&space;b_y&space;\\&space;b_z&space;\end{pmatrix}&space;;&space;b_x=(\frac{a_{x,&plus;}&plus;a_{x,-}}{2})&space;;b_y=(\frac{a_{y,&plus;}&plus;a_{y,-}}{2})&space;;b_z=(\frac{a_{z,&plus;}&plus;a_{z,-}}{2})" title="B_a=\begin{pmatrix} b_x \\ b_y \\ b_z \end{pmatrix} ; b_x=(\frac{a_{x,+}+a_{x,-}}{2}) ;b_y=(\frac{a_{y,+}+a_{y,-}}{2}) ;b_z=(\frac{a_{z,+}+a_{z,-}}{2})" /></a>

The value calculated for local gravity was g = 9.81361 m/s² based on the geodetic coordinates of the place of the experiment.
The fixed bias data for the accelerometer: 

<a href="https://www.codecogs.com/eqnedit.php?latex=B_a=\begin{pmatrix}&space;-0.02451778&space;\\&space;0.10838041&space;\\&space;0.18118252&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?B_a=\begin{pmatrix}&space;-0.02451778&space;\\&space;0.10838041&space;\\&space;0.18118252&space;\end{pmatrix}" title="B_a=\begin{pmatrix} -0.02451778 \\ 0.10838041 \\ 0.18118252 \end{pmatrix}" /></a>

#### Gyroscope Fixed Bias

Gyroscopes can be used to measure the earth’s rotation rate while sitting still. To offset the effect of earth rate,the sense-axis is once again aligned in opposite orientations to find the bias:

<a href="https://www.codecogs.com/eqnedit.php?latex=B_g=\begin{pmatrix}&space;w_x&space;\\&space;w_y&space;\\&space;w_z&space;\end{pmatrix}&space;;&space;w_x=(\frac{w_{x,&plus;}&plus;w_{x,-}}{2})&space;;w_y=(\frac{w_{y,&plus;}&plus;w_{y,-}}{2})&space;;w_z=(\frac{w_{z,&plus;}&plus;w_{z,-}}{2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?B_g=\begin{pmatrix}&space;w_x&space;\\&space;w_y&space;\\&space;w_z&space;\end{pmatrix}&space;;&space;w_x=(\frac{w_{x,&plus;}&plus;w_{x,-}}{2})&space;;w_y=(\frac{w_{y,&plus;}&plus;w_{y,-}}{2})&space;;w_z=(\frac{w_{z,&plus;}&plus;w_{z,-}}{2})" title="B_g=\begin{pmatrix} w_x \\ w_y \\ w_z \end{pmatrix} ; w_x=(\frac{w_{x,+}+w_{x,-}}{2}) ;w_y=(\frac{w_{y,+}+w_{y,-}}{2}) ;w_z=(\frac{w_{z,+}+w_{z,-}}{2})" /></a>

The fixed bias data for the gyroscope : 

<a href="https://www.codecogs.com/eqnedit.php?latex=B_g=\begin{pmatrix}&space;-0.00118746&space;\\&space;-0.00224213&space;\\&space;0.0034818&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?B_g=\begin{pmatrix}&space;-0.00118746&space;\\&space;-0.00224213&space;\\&space;0.0034818&space;\end{pmatrix}" title="B_g=\begin{pmatrix} -0.00118746 \\ -0.00224213 \\ 0.0034818 \end{pmatrix}" /></a>

### 2.2 Scale-factor error

Scale factor or sensitivity is the ratio between the measured output and the change in sense input. In general, scale factor is the slope of a straight line fitted by a least-squares method on a plot of the sensor output over the full input range. Scale-factor error is the ratio of the output error (deviation from the fitted straight line slope) over the input and is typically expressed as a percentage or ppm (parts per million). In both accelerometer and gyro, the scale-factor error will usually not be as large a contributor to total error as bias error is, but you may still need to correct it.

#### Accelerometer scale-factor error

The effect of accelerometer scale-factor error is similar to that of bias error, except that the error term increases as the input acceleration increases. And can be calculated by, once again, only uses the measurements taken on the aligned sense-axis :

<a href="https://www.codecogs.com/eqnedit.php?latex=Sf_a=\begin{pmatrix}&space;S_{a,x}&space;&0&space;&0&space;\\&space;0&space;&S_{a,y}&space;&0&space;\\&space;0&space;&0&space;&S_{a,z}&space;\end{pmatrix}-I_{3,3}&space;;&space;S_{a,x}=(\frac{a_{x,&plus;}-a_{x,-}}{2g_l})&space;;S_{a,y}=(\frac{a_{y,&plus;}&plus;a_{y,-}}{2g_l})&space;;S_{a,z}=(\frac{a_{z,&plus;}&plus;a_{z,-}}{2g_l})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Sf_a=\begin{pmatrix}&space;S_{a,x}&space;&0&space;&0&space;\\&space;0&space;&S_{a,y}&space;&0&space;\\&space;0&space;&0&space;&S_{a,z}&space;\end{pmatrix}-I_{3,3}&space;;&space;S_{a,x}=(\frac{a_{x,&plus;}-a_{x,-}}{2g_l})&space;;S_{a,y}=(\frac{a_{y,&plus;}&plus;a_{y,-}}{2g_l})&space;;S_{a,z}=(\frac{a_{z,&plus;}&plus;a_{z,-}}{2g_l})" title="Sf_a=\begin{pmatrix} S_{a,x} &0 &0 \\ 0 &S_{a,y} &0 \\ 0 &0 &S_{a,z} \end{pmatrix}-I_{3,3} ; S_{a,x}=(\frac{a_{x,+}-a_{x,-}}{2g_l}) ;S_{a,y}=(\frac{a_{y,+}+a_{y,-}}{2g_l}) ;S_{a,z}=(\frac{a_{z,+}+a_{z,-}}{2g_l})" /></a>

The value calculated for the scale-factor s presented below in parts per million : 

<a href="https://www.codecogs.com/eqnedit.php?latex=Sf_a=\begin{pmatrix}&space;818.72&space;&0&space;&0&space;\\&space;0&space;&8300.11&space;&0&space;\\&space;0&space;&0&space;&1842.05&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Sf_a=\begin{pmatrix}&space;818.72&space;&0&space;&0&space;\\&space;0&space;&8300.11&space;&0&space;\\&space;0&space;&0&space;&1842.05&space;\end{pmatrix}" title="Sf_a=\begin{pmatrix} 818.72 &0 &0 \\ 0 &8300.11 &0 \\ 0 &0 &1842.05 \end{pmatrix}" /></a>

#### Gyroscope Scale Factor

To calculate the scale-factor of the gyroscope we have to rotate it in a constant speed and collect data , and due to missing of adequate materials this error have not been calculated.


### 2.3 Misalignment error

#### Accelerometer Misalignment

Accelerometer misalignment is calculated in a similar way to the scale factor, but instead of measuring along the gravity aligned axis, the two non-gravity axes are measured to find the cross-coupling.

<a href="https://www.codecogs.com/eqnedit.php?latex=Ms_a=\begin{pmatrix}&space;0&space;&m_{a,xy}&space;&m_{a,xz}&space;\\&space;m_{a,yx}&space;&0&space;&m_{a,yz}&space;\\&space;m_{a,zx}&space;&m_{a,zy}&space;&0&space;\end{pmatrix}=&space;\begin{pmatrix}&space;0&space;&a_{y,&plus;}-a_{y,-}&space;&a_{z,&plus;}&plus;a_{z,-}&space;\\&space;a_{x,&plus;}-a_{x,-}&space;&0&space;&a_{z,&plus;}&plus;a_{z,-}&space;\\&space;a_{x,&plus;}&plus;a_{x,-}&space;&a_{y,&plus;}-a_{y,-}&space;&0&space;\end{pmatrix}\frac{1}{2g_l}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Ms_a=\begin{pmatrix}&space;0&space;&m_{a,xy}&space;&m_{a,xz}&space;\\&space;m_{a,yx}&space;&0&space;&m_{a,yz}&space;\\&space;m_{a,zx}&space;&m_{a,zy}&space;&0&space;\end{pmatrix}=&space;\begin{pmatrix}&space;0&space;&a_{y,&plus;}-a_{y,-}&space;&a_{z,&plus;}&plus;a_{z,-}&space;\\&space;a_{x,&plus;}-a_{x,-}&space;&0&space;&a_{z,&plus;}&plus;a_{z,-}&space;\\&space;a_{x,&plus;}&plus;a_{x,-}&space;&a_{y,&plus;}-a_{y,-}&space;&0&space;\end{pmatrix}\frac{1}{2g_l}" title="Ms_a=\begin{pmatrix} 0 &m_{a,xy} &m_{a,xz} \\ m_{a,yx} &0 &m_{a,yz} \\ m_{a,zx} &m_{a,zy} &0 \end{pmatrix}= \begin{pmatrix} 0 &a_{y,+}-a_{y,-} &a_{z,+}+a_{z,-} \\ a_{x,+}-a_{x,-} &0 &a_{z,+}+a_{z,-} \\ a_{x,+}+a_{x,-} &a_{y,+}-a_{y,-} &0 \end{pmatrix}\frac{1}{2g_l}" /></a>

the calculated misalignment : 

<a href="https://www.codecogs.com/eqnedit.php?latex=Ms_a=\begin{pmatrix}&space;0&space;&3.21491530e-05&space;&4.45916040e-06&space;\\&space;-3.21491530e-05&space;&0&space;&-2.76899926e-05&space;\\&space;-4.45916040e-06&space;&2.76899926e-05&space;&0&space;\end{pmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Ms_a=\begin{pmatrix}&space;0&space;&3.21491530e-05&space;&4.45916040e-06&space;\\&space;-3.21491530e-05&space;&0&space;&-2.76899926e-05&space;\\&space;-4.45916040e-06&space;&2.76899926e-05&space;&0&space;\end{pmatrix}" title="Ms_a=\begin{pmatrix} 0 &3.21491530e-05 &4.45916040e-06 \\ -3.21491530e-05 &0 &-2.76899926e-05 \\ -4.45916040e-06 &2.76899926e-05 &0 \end{pmatrix}" /></a>

### 2.4 IMU Measurement Error Model

The complete sensor error model for the accelerometer is :

<a href="https://www.codecogs.com/eqnedit.php?latex=A_{out,31}=&space;B_a&space;&plus;&space;(I_{3,3}&space;&plus;&space;M_a&space;).A_{in,3,1}&space;&plus;&space;w_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A_{out,31}=&space;B_a&space;&plus;&space;(I_{3,3}&space;&plus;&space;M_a&space;).A_{in,3,1}&space;&plus;&space;w_a" title="A_{out,31}= B_a + (I_{3,3} + M_a ).A_{in,3,1} + w_a" /></a> 

with  <a href="https://www.codecogs.com/eqnedit.php?latex=w_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?w_a" title="w_a" /></a>
 is the white noise which is a stochastic error and I admit for the moment that by averaging the samples we eliminate it (what's not totally true but for the moment it acceptable )


the model became :
 
<a href="https://www.codecogs.com/eqnedit.php?latex=A_{out,31}=&space;(I_{3,3}&space;&plus;&space;M_a&space;)^{-1}(A_{in,3,1}&space;-&space;B_a&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A_{out,31}=&space;(I_{3,3}&space;&plus;&space;M_a&space;)^{-1}(A_{in,3,1}&space;-&space;B_a&space;)" title="A_{out,31}= (I_{3,3} + M_a )^{-1}(A_{in,3,1} - B_a )" /></a>

And error model for the gyroscope is 

<a href="https://www.codecogs.com/eqnedit.php?latex=W_{out,3,1}&space;=&space;W_{in,3,1}&space;-&space;B_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?W_{out,3,1}&space;=&space;W_{in,3,1}&space;-&space;B_g" title="W_{out,3,1} = W_{in,3,1} - B_g" /></a>

## 3. Results
### Accelerometer calibration

 >put the graphics with comments

![calibration_deterministic_errors](https://user-images.githubusercontent.com/36259353/44788456-9eecfa00-ab89-11e8-9677-f575554e88b4.png)



![acc_y_p_nc](https://user-images.githubusercontent.com/36259353/44788866-b11b6800-ab8a-11e8-97e6-1035008bc0ec.png)


![acc_y_p_cal](https://user-images.githubusercontent.com/36259353/44788887-bd9fc080-ab8a-11e8-820c-0dd179fbc639.png)



### Gyroscope calibration

 >create the graphics and put them with comments 

## 4. Thermal drift of Deterministic errors

Deterministic errors discussed above varies when operated under different temperatures.In real tests, we find that the IMU sensor errors, not only biases, but also scale factors and non-orthogonalities, may vary with temperature. There are two main approaches for thermal testing :
   - Soak method : Enclosed the IMU in the thermal chamber to stabilize at a particular temperature corresponding to the temperature of the thermal chamber and then record the data.
   - thermal Ramp : the IMU temperature is linearly increased or decreased for a certain period of time.

As we don't have a thermal chamber we are going to use the Ramp method, which removes the time-consuming process of stabilizing the sensor temperature.

I tested the IMU calibration results at more than 8 temperature points, by using a heating resistor to heat, and to maintain the temperature at a fixed point, I have confined the IMU with pieces of sponge to kept the temperature for a while.

![temp_experiment](https://user-images.githubusercontent.com/36259353/44789610-8b8f5e00-ab8c-11e8-91cf-391ba9cda600.png)


### Relationship between IMU errors and temperature

Figure 1 shows the results of the biases, Scale factor and misalignement errors of accelerometer with the Ramp method.

![bias_comparaison_final_acc_plot](https://user-images.githubusercontent.com/36259353/44789789-0d7f8700-ab8d-11e8-88d2-d79cf33d09cf.png)

![scale_factor_comparaison_plot](https://user-images.githubusercontent.com/36259353/44789816-1c663980-ab8d-11e8-8484-ee7f0bdb587a.png)

![bias_comparaison_final_gyro_plot](https://user-images.githubusercontent.com/36259353/44789840-2851fb80-ab8d-11e8-9788-f8b05dc4be5c.png)

It is clear that the IMU errors varied with the temperature,especially the fixed bias that reach 5% ( for the accelerometer ) and 8% ( for the gyroscope ) of change over the entire temperature range, and the scale factor 2% and for the misalignement error it seems that's not affected by temperature change (about 0.01% of change ).

In order to compensate for the thermal drift we will neglect the misalignement error changes with the temperature, and find a model for bias and scale factor errors. A third order polynomial was fitted to the calculated biases and scale factors to obtain a continuous temperature compensation .

<a href="https://www.codecogs.com/eqnedit.php?latex=y(T)&space;=&space;c_{0}&space;&plus;&space;c_{1}*T&space;&plus;&space;c_{2}*T^2&space;&plus;&space;c_{3}*T^3" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y(T)&space;=&space;c_{0}&space;&plus;&space;c_{1}*T&space;&plus;&space;c_{2}*T^2&space;&plus;&space;c_{3}*T^3" title="y(T) = c_{0} + c_{1}*T + c_{2}*T^2 + c_{3}*T^3" /></a>

where C0 , C1 , C2 and C3 are constants that will be determined with the least squares method  

Figure below shows the evolution over temperature of the bias and scale factor errors and the model proposed.

![bias_temp](https://user-images.githubusercontent.com/36259353/44789859-399b0800-ab8d-11e8-8688-d753d933dda5.png)

![sf_temp](https://user-images.githubusercontent.com/36259353/44789872-44ee3380-ab8d-11e8-8b8b-1bc986bd7ede.png)

![gyro_bias_evo_temp_equa](https://user-images.githubusercontent.com/36259353/44789893-51728c00-ab8d-11e8-966f-6babb54ed516.png)

Finally we generate the model below that compensate the thermal drift :

<a href="https://www.codecogs.com/eqnedit.php?latex=Y_{b}&space;=&space;E_{b}.X&space;&plus;&space;B_{b}&space;&&space;Y_{sf}&space;=&space;E_{sf}.X&space;&plus;&space;B_{sf}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y_{b}&space;=&space;E_{b}.X&space;&plus;&space;B_{b}&space;&&space;Y_{sf}&space;=&space;E_{sf}.X&space;&plus;&space;B_{sf}" title="Y_{b} = E_{b}.X + B_{b} & Y_{sf} = E_{sf}.X + B_{sf}" /></a>

where Ei is coefficient matrix and X is Temperature vector and Bi is the vector of different C0; i={b,sf}.  

the same experience for the same IMU in different board :

![diff_b_acc](https://user-images.githubusercontent.com/36259353/44789917-6818e300-ab8d-11e8-831c-646207198d20.png)
![diff_b_gyro](https://user-images.githubusercontent.com/36259353/44789932-70711e00-ab8d-11e8-9481-39f9f2484069.png)
![diff_sf_acc](https://user-images.githubusercontent.com/36259353/44789944-79fa8600-ab8d-11e8-940b-e80f0d9ece9e.png)

## Conclusion