# Audio Extension
### Extension Related to Unity's built-in Audio System

## Index
* [PlayFadeIn](#PlayFadeIn)
* [StopFadeOut](#StopFadeOut)

## PlayFadeIn

This extension will Play the AudioSource with a Fade-In effect. 

```cs
float fadeDur = 2;
float targetVol = 1;
myAudioSource.PlayFadeIn(fadeDur, EaseType.EaseOut, targetVol, ()=>{
    //This part executes when the audio fade-in is complete!
},);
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
| OnFadeInComplete| Action |What will happen when fade-in is complete, default is null |

## StopFadeOut

This extension will Stop the AudioSource with a Fade-Out effect. 

```cs
float fadeDur = 2;
float targetVol = 1;
myAudioSource.StopFadeOut(fadeDur, EaseType.EaseIn, targetVol, ()=>{
    //This part executes when the audio fade-out is started!
},
()=>{
    //This part is executed when the audio fade-out is complete
});
```
**General Syntax**
```cs
<audioSource>.StopFadeOut(fadeDuration, easeType, [OnFadeOutStart] ,[OnFadeOutComplete])
```

|Parameter| Datatype| Desc |
|--|--| --|
| fadeDuration| float| fade out time|
| easeType| EaseType| How will it Fade out?|
| targetVolume| float|fade out Volume defaults to 1|
| OnFadeOutStart| Action |What will happen when fade-out is start, default is null |
| OnFadeOutComplete| Action |What will happen when fade-out is complete, default is null |
