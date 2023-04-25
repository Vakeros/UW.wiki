# All these functions below is callable from bp without any reference require

## GameStateUW gameState GetGameStateUW();
"Return the gamestate already cast to GameStateUW type"
***
## Vector4 time GetGameTime();
"Return {day, hours, mins, secs} as vector4 of current ingame time"
***
## Float duration GetIGSecDuration();
"Return real duration of 1 IGSec as float [currently set as 0.000125]"
***
## Void SetIGSecDuration();
"Set game speed by editing duration of a ingame sec"
***
## Void IsInputActionPressed(name input);
"Check if a input is currently pressed by player [Can only be called from the client himself]"
***
## Float DayStart DayStart();
"Return a float {hours.secs} when day start"
***
## Float NightStart DayStart();
"Return a float {hours.secs} when night start"
***
## HitResult OutHit TraceLineFromMouse2DVectorTo3DWorldVector();
"Return [HitResult](https://docs.unrealengine.com/4.27/en-US/BlueprintAPI/Collision/BreakHitResult/) based on mouse position [can only be call from client]"
***
## Bool IsPlayerFree();
"Return true if player is not doing action like falling/Climbing/SelectingItem/ClimbLadder/Looting/backPack or driver a car [can only be call from client]"
***
## Bool IsPlayerAiming();
"Return true if player is aiming with any items [can only be call from client]"
***
## Void AddScreenNotification(Bool IsPositive,Text Text);
"Add a positive or negative notification with Text [can only be call from client]"
***
## Bool IsActorVisibleOnScreen(AActor actor);
"Return true if actor is on screen location"
***
## Void AddProgressToAchievement(Name AchievementAPIName, Float Value);
"Increase the progression of a steam achievement"
***
## Void UnlockAchievement(Name AchievementAPIName);
"Increase the progression of a steam achievement"

