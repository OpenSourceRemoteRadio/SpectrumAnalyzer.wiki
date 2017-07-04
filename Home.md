# Welcome to the SpectrumAnalyzer wiki!
# Update in progress
# Overview

Goertzel algorithm is technique that provides a means for efficient evaluation of individual terms of DFT. This is implemented in DSPBA. It calculates the frequency at one single bin which is provided as input.
Like the DFT, the Goertzel algorithm analyses one selectable frequency component from a discrete signal. Unlike direct DFT calculations, the Goertzel algorithm applies a single real-valued coefficient at each iteration, using real-valued arithmetic for real-valued input sequences. For covering a full spectrum, the Goertzel algorithm has a higher order of complexity than Fast Fourier Transform (FFT) algorithms but for computing a small number of selected frequency components, it is more numerically efficient. Goertzel algorithm computes only one DFT coefficient when compared to FFT and hence it uses less resources. It can also be used to find any frequency component unlike DFT. The equation used is shown below.

![Transfer Function](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/transfer_function.png)

It can be represented H(z) = H1(z).H2(z)

![Equation decomposition](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/decomposition.png)

This has been implemented as an IIR filter structure.

## Interface Register Details

The interface includes Avalon memory map slave and Avalon streaming interface. AV MM slave interface is used for triggering data capture, triggering the goertzel block and for getting the bin value. The Avalon streaming interface requires 32bit data where I and Q are concatenated. Carrier data multiplex cannot be given to this block since it supports single carrier data alone. Real data can be provided and in this case Q need to be provided as zeros.

## Architecture

Goertzel algorithm computes only one DFT coefficient when compared to FFT and hence it uses less resources. It can also be used to find any frequency component unlike DFT. The equation used is shown below

![Filter Implementation](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/filter_implementation.png)

Two difference equations that need to be implemented is shown below

![Equation 1](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/equation_1.png)

It is sufficient if we implement the above difference equation in the final step because we are interested in finding only the Nth Sample.

![Equation 2](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/equation_2.png)

The architecture consists of two blocks which are listed below
* Timing
* Filter

![Architecture](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/architecture.png)

## Timing

Timing block includes counter logic to provide proper control signals to filter block. It includes flush signal to flush the data from filter block and latch signal latch the final data.
The counter runs to length of the data and the b Coeff memory and W1 Coeff memory is confined to one single value which is the frequency bin point.

![b Coeff](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/b_coeff.png)

Based on the above equation the b Coeff memory is calculated where k is bin_point and N is the frequency bin length and it is configured in the register.

![W Coeff](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/w_coeff.png)

Based on the above equation the W1 Coeff memory is calculated where k is bin_point and N is the frequency bin length and it is configured in the register.

## Filter Block

The filter block just implements the below equation. It has both real and imaginary part and it is exact replicate of the block which is shown below.

![Filter Flock](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/filter_block.png)

Once S_k [n] and S_k [n-1] is obtained, it is replaced in the below equation to get the final output and it is implemented in firmware.

![Output Equation](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/output_equation.png)

## Programming Sequence

Programming sequence for Goertzel module is specified below. Please note that the input data over which Goertzel algorithm is run should be streamed in to the IP. User should provide, Sampling frequency, centre frequency, frequency bandwidth, ACLR1 and ACLR2 as input.
1.	Write the B coefficient component that need to be programmed – OFFSET ADD = 0x8;
2.	Trigger the start of data streaming of the memory streaming interface (data should be IQ concatenated) – OFFSET ADD = 0x0;
3.	Wait for few microseconds
4.	Trigger the start of data capture of the Goertzel capture interface module – OFFSET ADD = 0x0; BIT OFFSET = 0;
5.	Start the Goertzel DSP module block flush – OFFSET ADD = 0x4;
6.	Start the pattern streaming of the Goertzel capture interface module – OFFSET ADD = 0x0; BIT OFFSET = 1;
7.	Wait for few microseconds
8.	Read the output data: a. Y0 real component – OFFSET ADD = 0xC; b. Y0 imag component – OFFSET ADD = 0x10; c. Y1 real component – OFFSET ADD = 0x14; d. Y1 imag component – OFFSET ADD = 0x18;

## Sample Output

![Sample Out](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/sample_out.png)

## Tools and Tool versions used in developing this design
* Quartus, 16.1.0 build 196
* DSP Builder, 16.1.0

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N2F40I1SGES is

|-----------------------------------------------------------------|
| Resource | Resource usage |
|-----------------------------------------------------------------|
| Logic Utilization (In ALMs) | 673 |
| Registers - Total | 972 |
| Total DSP blocks | 4 |
| M20K blocks | 0 |
| Block memory bits | 0 |
|-----------------------------------------------------------------|

## FMAX
|--------------------------|--------------------|-------------------|
| Clock domains | Fmax(MHz) | Target frequency |
|--------------------------|--------------------|-------------------|
| DSP clock | 278.86MHz | 245.76 MHz |
|--------------------------|--------------------|-------------------|

## System Integration

![System Integration](https://github.com/OpenSourceRemoteRadio/SpectrumAnalyzer/blob/master/doc/images/system_integration.png)

The frequency component that need to be calculated is written in to the memory of timing module in the goertzel algorithm block. HPS streams data to the pattern buffer. This data is in turn looped back and captured at the capture buffer. Once the goertzel module is triggered, the output can be read and verified. Goertzel module gives the desired frequency tone for the provided input bin of frequencies.


