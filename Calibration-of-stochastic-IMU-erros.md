## 1. ABSTRACT 

As discussed before, inertial sensors have high random noise and time varying bias(some of the stochastic errors). Hence, an accurate stochastic error model is necessary to predict performance. The parameters of this stochastic model are classically obtained via Allan Variance analysis, then removed by the wavelet transform. 


## 2. Stochastic Errors 

Stochastic error term means :random, nonsystematic term, assumed to have a mean value of zero, and have a constant variance, and to be uncorrelated with its own past values.
we pick out five basic noise terms:

### Quantization noise

Quantization noise is one of the types of error introduced into analog signal that results from encoding it in digital form, and is represented by a slope of -1 in a log-log plot of an Allan deviation 
```math
\sigma(\tau)=Q_{z}.\frac{\sqrt{3}}{T}
```
> the magnitude of this noise (Qz) can be read at T=√3 .

### Angle (Velocity) random walk

The high frequency noise term that have correlation time much shorter than the sample time can contribute to the gyro angle (acceleration velocity) random walk,and is represented by a slope of -1 in a log-log plot of an Allan deviation 
```math
\sigma(\tau)=\frac{N}{\sqrt{T}}
```
> the magnitude of this noise (N amplitude of the white noise) can be read at T=1 .

### Bias instability

Bias instability is also known as "flicker noise", this is a low frequency bias fluctuation in the measured rate data. The origin of this noise is the electronics or other components susceptible to random flickering.
```math
\left\{
  \begin{array}{rcr}
    0 & ; & T\leq\frac{1}{f_{0}} \\
    0.664.B & ; & T\ge\frac{1}{f_{0}} \\
  \end{array}
\right.
```
> B can be determined with the region of slope 0.

### Rate random walk

This is a random process of uncertain origin :unamused: ,and is represented by a slope of +0.5 in a log-log plot of an Allan deviation.
```math
\sigma(\tau)=K.\sqrt{\frac{T}{3}}
```
> the magnitude of this noise (K) can be read at T=3 .

### Drift rate ramp

This error belongs to deterministic errors, and is represented by a slope of +0.5 in a log-log plot of an Allan deviation 
```math
\sigma(\tau)=R.\frac{T}{\sqrt{2}}
```
> the magnitude of this noise (K) can be read at T=√2 .

## The Allan variance

The Allan Variance (AV) is a method of representing root mean square (RMS) random drift 
error as a function of averaging time (Allan, 1966). As a time domain analysis technique, it is an accepted IEEE standard for inertial sensor specifications. If there are N samples data points with sampling interval Δt, then a group of n data points with n < (N-1)/2 can be created. Each group is called a cluster τ=nΔt, then average each cluster. This is a good example that describes the steps to be followed in order to [create an Allan deviation plot](https://www.nxp.com/files-static/sensors/doc/app_note/AN5087.pdf).

A typical AV plot is shown below. For example, it is well known that the random walk is a significant noise component in low cost inertial sensors. The angular(velocity) random walk coefficient can be identified at T = 1 with a straight line of slope -0.5 as shown below.
![allan_variance_base1](/uploads/1aecad552a0e9137556545ae5f70593f/allan_variance_base1.png)

##### TEST RESULTS
From the collected static data (about 4 hours static  data  record), we can get the the PSD plot of the Accelerometer and the gyroscope along the 3 axis as shown below.

![psd_analysis](/uploads/2e8723c81d0067c91f47f85b1cd365d5/psd_analysis.png)

The Allan deviation plot for gyro and accelerometer are shown below.

![allan_variance_accelerometer](/uploads/5e36e8cd00a3407d523aa399fd608ff3/allan_variance_accelerometer.png)

![allan_variation_gyroscope](/uploads/68f256c7a6e0c4a7f551977f6ad628bb/allan_variation_gyroscope.png)

> comment : AV analysis  has  been  widely  used  for  MEMS  stochastic  modelling, due to its simplicity and effectiveness. It is a great advantage that the noise terms  differ from region to region. And there is a relation between the AV and the PSD (because in the PSD the parameters are difficult to compute directly. Also it may be somewhat difficult for the non-system analyst to understand, since it is in the frequency domain.). Therefore, different noise coefficients can  be  easily  obtained  with  the  AV  plot. However, a long  static data record  may  be required,  even  dozens of hours, as we can see above even with 4 hours record the long-time slope is not fully determined.(I guess so)

### Wavelet Transform

Wavelets are mathematical functions that cut up data into different frequency components, and then study each component with a resolution matched to its scale [src](https://en.wikipedia.org/wiki/Wavelet). The advantage of using wavelet transform is that it gives the possibility to know in which exact time we have a frequency contrary to a Fourier methods. And the similarity between the two methods that the Fourier analysis decompose the signal using sine and cosine as its base functions ( that are infinite in time) whereas wavelet analysis can decompose a signal into low and high frequency components using a wide variety of base functions that's called wavelets.

In discrete time domain, the implementation of the wavelet transform is based on a bank of discrete time filters that have essentially half-band Low-pass and High-pass characteristics. The original signal is basically divided into two parts. The output of the low-pass filter is called the approximation (cA) of the original signal and the output of the high-pass filter is called the details (cD) of the original signal. This process is called the wavelet decomposition, and more and more decomposition are utilized (we call that multiple-level decomposition), the more we denoise our signal.

##### Experiment

The algorithm for experiment was created with python, the proposed denoising method was applied to a real data collected from the IMU lsd6mdu in static (4 hours of static data was collected) & dynamic mode.

As shown below(100 samples of static data), if we increase the number of levels the signal become smoother(provide significant reduction of the stochastic errors) but if we exaggerate the number of levels we begin to cutting off some of the useful frequency components.

![Ad_multiplelevels](/uploads/57db637e13dc9310876ee9f5ecfb96fc/Ad_multiplelevels.png)

The results shows that 20 levels of decomposition are enough to provide significant reduction of noise.

![raw_calib_filtered_data](/uploads/e467cfdf69cff9d0a748cad27d42f7be/raw_calib_filtered_data.png)

- dynamic mode (real time plot) : 

![delay2](/uploads/c361f070d373e435e34a3b40b8a3da8e/delay2.png)

in real time plot, this part of the graph 

![delay55](/uploads/dc5b7ad939812aa87646bb0152592601/delay55.png)

for the interested, below the results of the 4 hours collected data-set with different levels: 50,100,5000,50000 respectively.( error in the plot the x-axis present samples not time)

![ad_multiplelevels_4h](/uploads/ddad9c82b4f4de5343739e256b7f7028/ad_multiplelevels_4h.png)
