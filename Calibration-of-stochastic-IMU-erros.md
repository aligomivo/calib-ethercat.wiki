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


