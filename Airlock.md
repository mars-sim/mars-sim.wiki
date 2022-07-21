## Airlock
`Revised : 21 Jul 2022`

### A. Introduction

This page discuss how we model the initial stage and the end stage of an Extra Vehicular Activity (EVA) operation within an airlock.

Operationally speaking, there is essentially two major parts that we have to tackle with, namely, the **ingress** and the **egress**.

### B. Airlock Chambers

There is a total of 4 chambers for donning and doffing an EVA suit in an EVA Airlock.

Each chamber can be utilized by a person. Thus a total of 4 persons can be using the airlock simultaneously.

Currently, all chambers are operating at the same state :

There are 4 possible states here
| # | State | 
| --- | ---| 
|1.| De-pressurized |
|2.| De-pressurizing |
|3.| Pressurizing |
|4.| Pressurized |

### C. EVA Egress

Owning to the difference in the atmosphere between the inside of the settlement and the outside world on Mars, a person must be thoroughly prepared in order to step out onto Mars surface.

When decided to carry out an EVA, the person must go through the following well-defined phases inside an available airlock before he/she may walk on Mars : 

| # | Task Phase | 
| --- | ---| 
| 1 | Request egress for an EVA| 
| 2 | Pressurize the Chamber | 
| 3 | Enter the airlock | 
| 4 | Walk to the Chamber | 
| 5 | Don the EVA Suit | 
| 6 | Pre-breathe the Suit's Air | 
| 7 | Depressurize the Chamber | 
| 8 | Leave the airlock | 

These steps were undertaken by a settler when performing the [ExitAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/ExitAirlock.java) sub task. 

> Note that [r5356](https://github.com/mars-sim/mars-sim/commit/13244965a3237e798ccb78e8021ad677415172c0) replaced the old 5 task phases with the above 8 new task phases. 

### D. EVA Ingress

Similarly, when done for an EVA, the person must go through the following well-defined phases inside an available airlock in order to be released back into the settlement environment :  

| # | Task Phase | 
| --- | ---| 
| 1 | Request Ingress from EVA | 
| 2 | Depressurize the Chamber | 
| 3 | Enter the airlock | 
| 4 | Walk to a Chamber | 
| 5 | Pressurize the Chamber | 
| 6 | Doff the EVA suit | 
| 7 | Clean up | 
| 8 | Leave the Airlock | 

These steps were undertaken by a settler when performing the [EnterAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/EnterAirlock.java) sub task. 

> Note that [r5352](https://github.com/mars-sim/mars-sim/commit/2fb626c649b319865f1f8f757d4abb736126dd00) replaced the old 5 task phases with the above 8 new task phases. 

[r5375](https://github.com/mars-sim/mars-sim/commit/fd01d1b0dcad38fbda91c31c9b115bcb5ea43a5c) automated the locking and unlocking of inner and outer door and reduced the number of task phases in both ingress and egress.

### E. Zones 

Whether it's ingress or egress, there's a total of 5 zones that a person has to step through.

| # | Zone | Purpose |
| --- | --- | --- |
| 0 | Outside Interior Door | Inside the settlement or vehicle |
| 1 | Inside Interior Door | the area waiting for the Interior Door to open |
| 2 | In a Chamber | where the occupant dons or doff the EVA suit |
| 3 | Inside Exterior Door |  the area waiting for the Exterior Door to open  |
| 4 | Outside Exterior Door | Outside the settlement or vehicle | 

For egress, 
A person first arrives at an EVA airlock within the settlement.
At zone 0, a person waits for the interior door to open. 
At zone 1, a person waits to enter into one of the 4 chambers. 
At zone 2, a person dons an EVA suit and fills up with resources.
At zone 3, a person waits for the Exterior Door to open.
At zone 4, a person is officially on the surface of Mars. 

For Ingress, 
A person first arrives right outside an EVA airlock.
At zone 4, a person waits for the exterior door to open. 
At zone 3, a person waits to enter into one of the 4 chambers. 
At zone 2, a person doff an EVA suit and empty its resources.
At zone 1, a person waits for the Interior Door to open.
At zone 0, a person leaves the airlock portion of the building and is officially inside a settlement.

### F. Q & A

Q : Operationally speaking, when should a chamber be re-pressurized during an EVA ingress ?

A : It's not needed until someone who is at Task Phase 5 "Pressurize the Chamber" of an EVA ingress. 

This would cause the pressure of the chamber to be equalized to that of the settlement so that he may proceed with doffing the EVA suit.

### G. Airlock Operator

Since we have 4 possible airlock states, we need to designate a person to be in charge of the airlock state change.

This person is designated as the *airlock operator*. There can only be one person who is within zone 0-4 to be assigned with this responsibility. 

This operator is like a team leads. What he wants to do (whether he wants to do an EVA egress or ingress) cause the airlock's state to change.

If he's doing EVA egress, the airlock will have to be pressurized before he and his team can walk inside.

Later on, after he has donned on the EVA suit, he will direct the airlock to be depressurized so that his team can step out onto the surface of Mars.

As of build 5678, we use the following code snippet to signify that someone is interesting in *activating* the airlock, as seen in the `requestEgress()` in `ExitAirlock`

```
			if (!airlock.isActivated()) {
			    // Only the airlock operator may activate the airlock
			    airlock.setActivated(true);
			}
```

Then in `Airlock`'s `timePassing()` below, one would check for all occupant's ids and to see if a proper airlock operator has been elected : 
```
	/**
	 * Time passing for airlock. Checks for unusual situations and deal with them.
	 * Called from the unit owning the airlock.
	 *
	 * @param pulse
	 */
	public void timePassing(ClockPulse pulse) {

		if (activated) {

			double time = pulse.getElapsed();
			
			if (transitioning) {
				// Starts the air exchange and state transition
				addTime(time);
			}

			if (pulse.isNewMSol()) {
				// Check occupants
				checkOccupantIDs();
				// Check the airlock operator
				checkOperator();
			}
		}
	}
```

Note that the `activated` must be true in order to proceed with checking if the operator exist and elect someone if no one is the operator.

Let say the last EVA team had just left the airlock and so the airlock was in the depressurized state. 

In the end of the `requestEgress()` in `ExitAirlock`, the person who has been elected as the operator will need to do something as follow 

```
		if (!airlock.isActivated()) {
			// Only the airlock operator may activate the airlock
			airlock.setActivated(true);
		}

		if (airlock.isOperator(id)) {
					
			logger.log(person, Level.FINE, 4_000, "Ready to pressurize the chamber.");
					
			if (!airlock.isPressurized() || !airlock.isPressurizing()) {
				// Get ready for pressurization
				setPhase(PRESSURIZE_CHAMBER);
			}
		}

```

So the operator will call `setPhase(PRESSURIZE_CHAMBER)` to go to the next Task Phase in the next cycle.

In `pressurizeChamber()` method in `ExitAirlock`, he will authorize the airlock's timePassing() to proceed with the pressurization.

### H. The Logistics

Note that other team members who are with him in the airlock will NOT need to go to `PRESSURIZE_CHAMBER` TaskPhase.

They will wait in the `REQUEST_EGRESS` TaskPhase. 

When the chamber has been pressurized and ready, they will step into the `ENTER_AIRLOCK` Task Phase directly.

```
	if (airlock.isPressurized() && !airlock.isInnerDoorLocked()) {
		// If airlock has already been ressurized,
		// then it's ready for entry
				
		logger.log(person, Level.INFO, 4_000,
		"Chamber already pressurized for entry in " 
		+ airlock.getEntity().toString() + ".");

		// Skip PRESSURIZE_CHAMBER phase and go to the ENTER_AIRLOCK phase
		setPhase(ENTER_AIRLOCK);
	}
```

### I. Airlock Activation

In some pre-3.4.0 commits, we further refine the airlock operation.

In `pressurizeChamber()` phase, the operator who has the `ExitAirlock` task would need to allow the airlock to be transitioning its state within the `timePassing()` in `Airlock`, thus calling `airlock.setTransitioning(true)` as follows : 

```
			if (!airlock.isActivated()) {
				// Only the airlock operator may activate the airlock
				airlock.setActivated(true);
			}
			
			if (airlock.isOperator(id)) {
				// Command the airlock state to be transitioned to "pressurized"
				airlock.setTransitioning(true);	
			}
```

### J. EVA Pre-Breathing

Also, in build [6994](https://github.com/mars-sim/mars-sim/commit/8671314c9486705ed5324fcc571cecedb5e55147), we consider the situation as follows : 

1. If other occupants have done at least half the prebreathing, then it's difficult for a new occupant to show up and enter the chamber and start donning the EVA suit and be able to catch up or sync up with the activities of earlier occupants.

2. In this case, this person will walk away and cancel his current task and be free to do other things. 

In future, a standard daily EVA schedule would be created for normal EVA operations, instead of having impromptus EVA operation all the time. 

This will effectively prevent the occasional conflicts of using the chambers, especially when ingress and egress happen at the same time and the right airlock state can be difficult to be determined. 


