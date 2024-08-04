# How to add camera motion and to correct Spore's strange rotational mapping

This tutorial will who you to add camera motion to your exported animation. Here we focus on MMD camera motions because MMD animations are the most common freely available animation out there, and worked on by many animators, but the principles are relatively the same.

## Import the camera and rescale the model
 - In "Object Mode", select "Camera"

<img src="https://github.com/user-attachments/assets/6fd1fa25-6042-474a-98ae-056178b15111" width=30% height=30%>

 - Go to the MMD tools panel and import your camera motion .vmd file, your camera will look something like this:

<img src="https://github.com/user-attachments/assets/cc885128-88ca-4369-aba0-fb5322d93301" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/20f9e5aa-c459-49ce-a1a0-832798034639" width=30% height=30%>

"MMD_Camera" is the target of your camera, while "Camera" is the actual location of your camera.
  
 - Select the "MMD_Camera", then hold Ctrl and select your MMD armature (named "MMDModelo" here), then press "Ctrl+P" while hovering your mouse in the view port to parent the "MMD_Camera" to the armature.

<img src="https://github.com/user-attachments/assets/c600868d-bdc2-4da8-9fb8-a79a30849848" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/2fd2948b-402a-4d9f-9fb4-83346ad70c41" width=30% height=30%>

 - Select the MMD armature, and select "Object Properties"(the yellow square) on the navigation bar, and change the scale of X Y Z all to 0.2 (this is the optimal scale I work with that I think works with most motions and with the provided test creature)

<img src="https://github.com/user-attachments/assets/a8104c2d-7ee7-4677-869a-aadf4f732ee0" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/407446b1-ba6f-443e-b47d-c1030b7878dc" width=30% height=30%>

 - Select the "MMD_Camera", go to "Object Constraint Properties"

<img src="https://github.com/user-attachments/assets/78d1978a-083e-422b-ad48-fc976d6be5b6" width=30% height=30%>

 - Adjust the position of the camera target and tilt angle:
   - Add location constraint, select the "Target" with "ModeloMMD_arm", leaving the "Bone" option empty, deselect X and Y "Axis", and set the value to about 0.275 (with adjustment depending on the specific motions):

<img src="https://github.com/user-attachments/assets/e8d987ba-2097-4993-a83b-0a0eb9ea732d" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/2a326819-2c6e-40b1-852f-08cc396876ff" width=30% height=30%>

   - Add rotation constraint, select the "Target" with "ModeloMMD_arm", leaving the "Bone" option empty, deselect Y and Z "Axis", and set the value to about 0.1 (increase if the camera keep clipping through the floor in Spore):

<img src="https://github.com/user-attachments/assets/fa5d2916-2518-4dba-918a-a1e466c4f4b8" width=30% height=30%>
<img src="https://github.com/user-attachments/assets/64e82387-c53d-4691-afad-4c88fd103cff" width=30% height=30%>

## Add the "camera bone" 
 - Select your dancer model armature, go to "Edit Mode"

<img src="https://github.com/user-attachments/assets/912fbf0a-bbef-41a5-aa34-f295d12e8a7f" width=30% height=30%>

 - Press Shift+A to create a new bone

<img src="https://github.com/user-attachments/assets/e47958a6-8ea2-49c2-a186-26782121c8c6" width=30% height=30%>

 - Rename it to something else, I usually name mine "Spore_cam"

## Add the camera bone location constraint
## Add the camera bone rotation constraint
