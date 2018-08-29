## 1. ABSTRACT 

As discussed before, inertial sensors have high random noise and time varying bias(some of the stochastic errors). Hence, an accurate stochastic error model is necessary to predict performance. The parameters of this stochastic model are classically obtained via Allan Variance analysis, then removed by the wavelet transform. 


## 2. Stochastic Errors 

Stochastic error term means :random, nonsystematic term, assumed to have a mean value of zero, and have a constant variance, and to be uncorrelated with its own past values.
we pick out five basic noise terms:

### Quantization noise

Quantization noise is one of the types of error introduced into analog signal that results from encoding it in digital form, and is represented by a slope of -1 in a log-log plot of an Allan deviation 

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma(\tau)=Q_{z}.\frac{\sqrt{3}}{T}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma(\tau)=Q_{z}.\frac{\sqrt{3}}{T}" title="\sigma(\tau)=Q_{z}.\frac{\sqrt{3}}{T}" /></a>

> the magnitude of this noise (Qz) can be read at T=√3 .

### Angle (Velocity) random walk

The high frequency noise term that have correlation time much shorter than the sample time can contribute to the gyro angle (acceleration velocity) random walk,and is represented by a slope of -1 in a log-log plot of an Allan deviation

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma(\tau)=\frac{N}{\sqrt{T}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma(\tau)=\frac{N}{\sqrt{T}}" title="\sigma(\tau)=\frac{N}{\sqrt{T}}" /></a>
> the magnitude of this noise (N amplitude of the white noise) can be read at T=1 .

### Bias instability

Bias instability is also known as "flicker noise", this is a low frequency bias fluctuation in the measured rate data. The origin of this noise is the electronics or other components susceptible to random flickering.

<a href="https://www.codecogs.com/eqnedit.php?latex=\left\{&space;\begin{array}{rcr}&space;0&space;&&space;;&space;&&space;T\leq\frac{1}{f_{0}}&space;\\&space;0.664.B&space;&&space;;&space;&&space;T\ge\frac{1}{f_{0}}&space;\\&space;\end{array}&space;\right." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\left\{&space;\begin{array}{rcr}&space;0&space;&&space;;&space;&&space;T\leq\frac{1}{f_{0}}&space;\\&space;0.664.B&space;&&space;;&space;&&space;T\ge\frac{1}{f_{0}}&space;\\&space;\end{array}&space;\right." title="\left\{ \begin{array}{rcr} 0 & ; & T\leq\frac{1}{f_{0}} \\ 0.664.B & ; & T\ge\frac{1}{f_{0}} \\ \end{array} \right." /></a>

> B can be determined with the region of slope 0.

### Rate random walk

This is a random process of uncertain origin :unamused: ,and is represented by a slope of +0.5 in a log-log plot of an Allan deviation.

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma(\tau)=K.\sqrt{\frac{T}{3}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma(\tau)=K.\sqrt{\frac{T}{3}}" title="\sigma(\tau)=K.\sqrt{\frac{T}{3}}" /></a>

> the magnitude of this noise (K) can be read at T=3 .

### Drift rate ramp

This error belongs to deterministic errors, and is represented by a slope of +0.5 in a log-log plot of an Allan deviation 

<a href="https://www.codecogs.com/eqnedit.php?latex=\sigma(\tau)=R.\frac{T}{\sqrt{2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma(\tau)=R.\frac{T}{\sqrt{2}}" title="\sigma(\tau)=R.\frac{T}{\sqrt{2}}" /></a>

> the magnitude of this noise (K) can be read at T=√2 .

## The Allan variance

The Allan Variance (AV) is a method of representing root mean square (RMS) random drift 
error as a function of averaging time (Allan, 1966). As a time domain analysis technique, it is an accepted IEEE standard for inertial sensor specifications. If there are N samples data points with sampling interval Δt, then a group of n data points with n < (N-1)/2 can be created. Each group is called a cluster τ=nΔt, then average each cluster. This is a good example that describes the steps to be followed in order to [create an Allan deviation plot](https://www.nxp.com/files-static/sensors/doc/app_note/AN5087.pdf).

A typical AV plot is shown below. For example, it is well known that the random walk is a significant noise component in low cost inertial sensors. The angular(velocity) random walk coefficient can be identified at T = 1 with a straight line of slope -0.5 as shown below.

![allan_variance_base1](https://user-images.githubusercontent.com/36259353/44783807-10717c00-ab7b-11e8-9dad-ea273a5f55d1.png)


##### TEST RESULTS
From the collected static data (about 4 hours static  data  record), we can get the the PSD plot of the Accelerometer and the gyroscope along the 3 axis as shown below.

![psd_analysis](https://user-images.githubusercontent.com/36259353/44783831-2a12c380-ab7b-11e8-81d6-9fbf41e0d102.png)

The Allan deviation plot for gyro and accelerometer are shown below.


![allan_variance_accelerometer](https://user-images.githubusercontent.com/36259353/44783851-36971c00-ab7b-11e8-83b0-26887001dac3.png)


![allan_variation_gyroscope](https://user-images.githubusercontent.com/36259353/44783891-4d3d7300-ab7b-11e8-9e6b-58f50efc8bab.png)

> comment : AV analysis  has  been  widely  used  for  MEMS  stochastic  modelling, due to its simplicity and effectiveness. It is a great advantage that the noise terms  differ from region to region. And there is a relation between the AV and the PSD (because in the PSD the parameters are difficult to compute directly. Also it may be somewhat difficult for the non-system analyst to understand, since it is in the frequency domain.). Therefore, different noise coefficients can  be  easily  obtained  with  the  AV  plot. However, a long  static data record  may  be required,  even  dozens of hours, as we can see above even with 4 hours record the long-time slope is not fully determined.(I guess so)

### Wavelet Transform

Wavelets are mathematical functions that cut up data into different frequency components, and then study each component with a resolution matched to its scale [src](https://en.wikipedia.org/wiki/Wavelet). The advantage of using wavelet transform is that it gives the possibility to know in which exact time we have a frequency contrary to a Fourier methods. And the similarity between the two methods that the Fourier analysis decompose the signal using sine and cosine as its base functions ( that are infinite in time) whereas wavelet analysis can decompose a signal into low and high frequency components using a wide variety of base functions that's called wavelets.

In discrete time domain, the implementation of the wavelet transform is based on a bank of discrete time filters that have essentially half-band Low-pass and High-pass characteristics. The original signal is basically divided into two parts. The output of the low-pass filter is called the approximation (cA) of the original signal and the output of the high-pass filter is called the details (cD) of the original signal. This process is called the wavelet decomposition, and more and more decomposition are utilized (we call that multiple-level decomposition), the more we denoise our signal.

##### Experiment

The algorithm for experiment was created with python, the proposed denoising method was applied to a real data collected from the IMU lsd6mdu in static (4 hours of static data was collected) & dynamic mode.

As shown below(100 samples of static data), if we increase the number of levels the signal become smoother(provide significant reduction of the stochastic errors) but if we exaggerate the number of levels we begin to cutting off some of the useful frequency components.


![ad_multiplelevels](https://user-images.githubusercontent.com/36259353/44783909-5c242580-ab7b-11e8-94cc-2dfbf739c746.png)

The results shows that 20 levels of decomposition are enough to provide significant reduction of noise.


![raw calib_filtered_data](https://user-images.githubusercontent.com/36259353/44783922-69411480-ab7b-11e8-9e17-02140bca7764.png)


- dynamic mode (real time plot) : 

![delay2](https://user-images.githubusercontent.com/36259353/44783933-72ca7c80-ab7b-11e8-9fcc-ef8d55f3eca4.png)

in real time plot, this part of the graph 


![delay55](https://user-images.githubusercontent.com/36259353/44783951-7cec7b00-ab7b-11e8-9668-c157177c4037.png)

for the interested, below the results of the 4 hours collected data-set with different levels: 50,100,5000,50000 respectively.( error in the plot the x-axis present samples not time)


![ad_multiplelevels_4h](https://user-images.githubusercontent.com/36259353/44783965-8675e300-ab7b-11e8-80e8-b5b2779b4e2a.png)

