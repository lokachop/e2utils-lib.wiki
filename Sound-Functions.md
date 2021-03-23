# This is a list of the current sound functions in the library.


### Why use them?
- Simpler to read code
- Simpler sound management _(auto ID change to fix broken sounds)_ 
- helpful effects

### Number = Entity:ezSound(Sample:string,Volume,Pitch)
Assigns Number a sound instance, the sample is played from Entity with volume set as Volume and pitch set as Pitch

Optional variables:
- Entity 
- Pitch 
- Volume 

### Number:ezSoundPitch(Pitch)
Changes the pitch for the sound instance

### Number:ezSoundPitchGradient(PitchTarget,Time)
Changes the pitch of the sound instance to PitchTarget gradually for Time seconds

### Number:ezSoundStop()
Stops the sound instance

### Number:ezSoundSetSample(Sample:string)
Changes the sample from the sound instance to the defined one

### Number:ezSoundVolume(Volume)
Changes the volume of the sound instance to Volume

### Number:ezSoundVolumeGradient(VolumeTarget,Time)
Changes the volume of the sound instance to VolumeTarget gradually for Time seconds