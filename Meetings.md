# Meeting 6.12.23

## Progress
 - [x] User in Hiwi machine
 - [x] Get EEG data via LSL (Need to be in same subnet)

Proposal to sync gamepad with EEG: Publish Gamepad values ([lable + gripper value] and [directions]) to LSL and use LabRecorder (pre compiled tool from LSL repo) to record the data to an XDF file.

It will "dump" all the data into a file, and it is a known file format for braindecode.

 - [x] Publish Gamepad data to LSL (almost done)

## Questions
I think some of the next steps would be to sample the data, open the file (with using pyxdf) and train a braindecode model. Is there anything else you see to be done as a next step?
 
While I am in Brazil is there anything you would recommend me to work on, since I will have no access to the EEG recorder? 
I thought about working on the training pipeline (move the example into the neuro-ceiling library) or going the nextstep and looking into Maniskill.

Next steps:
 - Record dummy data with real hardware so I can take to Brazil to improve the training pipeline
 - Setup a Maniskill env with more abstract actions

 - Install, Maniskill from Jans repo, with pip in the conda env and run it with gym (repo MT-GMM )

 - High level policy (movement goal)
 - Use move policy to translate to low level commands




