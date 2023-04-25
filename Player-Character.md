# Functions of player character or components

## Void SetGodMode(Bool);
"Set player invincible from any type of damage"
***
## Bool IsInGodMode(Bool);
"Return true if player is in god mode"
***
## Void Kill();
"Kill Player "
***
## Bool Success AddHealPoint(Float value);
"* Add healPoints or remove HealPoints with a negative value [Clamp 0-100].
Return false if player status is not loaded or destroyed "
***
## Bool Success AddEnergy(Float value, Float left)
"Add Energy or remove Energy with a negative value [Clamp 0-100] mostly used to calculate the passive regeneration healing.
 Left is used to display a circular ui from 0 to 100 keep default value if you don't want to use it.
Return false if player status is not loaded or destroyed
"
***
## AActor HitActor, Float HitRange, PrimitiveObjectReference TraceLineForward(Float range, Bool ShowDebug, EtraceTypeQuery Channel);
"* Trace a line from camera position and return the first Actor hit. EtraceTypeQuery is a enum
 "
***
## AActor HitActor TraceLineTop(Float range);
"* trace line from player mesh to top of it and return first hit actor.
 "
***
# Functions of invV3 Component

## AddMoney(Int value);
"Add or remove money with a negative value [From Client]"
***
## S_AddMoney(Int value);
"Add or remove money with a negative value [From Server]"
***
