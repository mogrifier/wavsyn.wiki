# Editor

The editor lets you load and save sounds, select a program to edit, and control all program parameters. 

description, 

usage

# Audio Processor

The audio processor is very powerful. It is designed as a batch script runner. You just choose an input directory with audio files, a process to run, and an output directory where the new files will be written. 

## Processes
* convert a batch of 16-bit audio files to 8-bit for use in the Mirage. **Use any sample you can find!** If works with *.wav files OR raw PCM audio files (that is, no wav header). It does NOT work with stereo files (Mirage is mono). The wav header must be 44 bytes.
* convert 32-bit floating point wav files (mono) or raw PCM to 8-bit. Assumes a 100 byte header, if any.
* extract all wave samples from a Mirage disk. **This is useful if you want to take a Mirage sample and use it in another sampler.** Removes all 6 sound chunks from a mirage disk image and writes as 6 separate 64KB files of 8-bit, unsigned PCM data. File names are based on image file name with a suffix indicating the sound they came from.
* write a mirage disk image from 384KB source audio files. **Create a Mirage disk without sampling.** Files must be unsigned 8 bit, mono, PCM and each main sample must be 64KB or less. The wav header will be removed if present. This creates a 440KB disk image file (extension .edm) for use with Omniflop or conversion to HFE.
* convert a disk image to hfe format for use with a floppy disk emulator. **You need to have HxCFloppyEmulator installed AND on your PATH.** No spaces are allowed in the file path or name!

A typical workflow for using the audio processor would be to take some 16-bit samples, convert to 8-bit, and then write them to a disk image.

description, 

usage