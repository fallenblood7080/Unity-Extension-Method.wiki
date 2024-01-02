# Audio Extension
### Extension Related to Unity's built-in Audio System

## Index
* [PlayFadeIn](#PlayFadeIn)

## PlayFadeIn

This extension will Play the AudioSource with a Fade-In effect. 

```cs
float fadeDur = 2;
float targetVol = 1;
myAudioSource.PlayFadeIn(fadeDur, EaseType.EaseIn, targetVol, ()=>{
    //This part executes when the audio fade-in is complete!
});
```
**General Syntax**
```cs
<audioSource>.PlayFadeIn(fadeDuration, easeType, [targetVolume], [OnFadeInComplete])
```

|Parameter| Datatype| Desc |
|--|--| --|
| fadeDuration| float| fade in time|
| easeType| EaseType| How it will Fade in?|
| targetVolume| float|fade in Volume defaults to 1|
| OnFadeInComplete| Action |What will happen when fade in is Compelete|
