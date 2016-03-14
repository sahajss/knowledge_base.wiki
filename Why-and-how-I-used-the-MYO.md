#What is the MYO
##Why I used it
#How I used it
##Accelerating, reversing, and braking
asldjfalskfjd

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