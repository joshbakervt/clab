a "stream" is a sequential flow of data that moves from one point to another

in the case of audio streams, this may move an audio signal that results from some signal processing algorithm to the digital-to-analog converter and then out of a set of computer speakers.

the only stream allowed by a computer is a numeric stream
- a flow of binary numbers combined to represent different numeric types

to generate such streams we can sample analog signals to digitize audio

digital audio signal: a sequence of numbers that represent the variation of air pressure to produce soudn

## synthesizing audio streams to an output

2 ways we could generate audio signals:
- using a C lib function to calculate the sine of a number
- calculating a single cycle of the wave, storing it in a table, and using table-lookup or wave-table synthesis to generate the signal

a basic helloworld.c program streams a string to the standard output
- in UNIX, almost all devices are considered to be a stream or a file (set of data)

standard output is associated with the console and the output is directed to the screen

but it's also possible to redirect the standard output to another device by calling the executable with the redirection character (`>`) followed by the device name

`$ hellowold > output.txt`

we can follow the logic by streaming a sequence of samples as text

refer to sinesample.c for C code

### functional analysis of sinesample.c

with the program writing the sample of a sine wave to standard output, next questions should be:

- will the sine wave be heard
- if so, what will its frequency and amplitude be
- what will the sampling frequency be

we can do this in 2 ways
- embed these parameters in the program
- parameterize them so that the user can configure them at runtime

here's the process flow
- get sample rate
- get duration
- calculator and get total number of samples
- get value of pi
- get frequency in Hz
- while samples are not fully processed
	- calculate the sinus of the current sample using sin(2(pi)ft)
	- stream current sample to standard output

the instantaneous time t is incremented by a sample period by means of the `j/SAMPLING_RATE` in which j expresses the index loop and the current sample number

 
