#What is the MYO
The MYO is an armband that uses EMG sensors to measure electrical activity from the users muscles to detect five gestures made by your hansd. It also uses a 9-axis IMU(inertial measurement unit) to sense the motion, orientation, and rotation of the users forearm. The MYO transmits this info over Bluetooth to the computer.
##Why I used it
For my project I created a driving simulator using the Oculus and MYO. For my project I needed to use something that could create a realistic driving motion. I was considering the leap motion, but found out that the MYO would be better because it already had pose detection built in and I could use the position information that the MYO provided to make the turning more accurate.
#How I used it
After doing some researching, I found that I didnt need to connect to the MYO to drive, but could instead just have the MYO acting as a keyboard and using motions and functions to indicate which keys were beng pressed. I then needed to be able to accelerate the car (up arrow), reverse the car(down arrow), reverse the car (space bar), and implement some way of turning the car left and right.
##Accelerating, reversing, and braking
To accelerate and reverse the car I needed either the up or down arrow to be held down, but I also needed a way 

    function onPoseEdge(pose, edge)
        if pose == "fist" and edge=="on" then
           currentPlayer:accelrev()
        end	
    end

asdfasdf

    function ResearchPlayer:accelrev()
		if(artoggle==0 ) then
			myo.keyboard("down_arrow", "up")
			myo.keyboard("up_arrow", "down")
			myo.debug("accel ")
		elseif(artoggle==1 ) then
			myo.keyboard("down_arrow", "down")
			myo.keyboard("up_arrow", "up")
			myo.debug("rev ")
		end
		artoggle=1-artoggle
    end

asdkfjaldf

    function onPeriodic()
        currentPlayer:accelrevtemp()
    end

Since keyboard("down") wasn't working, had to do this to keep up/down arrow held down
##Turning left and right realistically
salkfjalsfj

    function onPoseEdge(pose, edge)
	if pose == "fingersSpread" then
		myo.setLockingPolicy("none");
		myo.debug("setup")
		firstyaw=calYaw()
		firstpitch=calPitch()
	end
    end
calYaw and calPitch get current yaw and pitch of MYO

    function onPeriodic()
	myo.setLockingPolicy("none");
	realpitch=myo.getPitch()
	realyaw=myo.getYaw()

	if firstyaw~=0 then
		if realpitch+.25<firstpitch then
			currentPlayer:stop()
		else
			if firstyaw>0 then
				if realyaw>0 and realyaw<firstyaw then
					currentPlayer:goLeft()
				else
					currentPlayer:goRight()
				end
			else
				if realyaw<0 and realyaw>firstyaw then
					currentPlayer:goRight()
				else
					currentPlayer:goLeft()
				end
			end
		end
	end
    end
