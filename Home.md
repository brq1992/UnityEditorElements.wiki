<br/>
<div style="text-align: center">stARkit-device SDK User Guider for Unity</div>
<br/>
<br/>
<div style="text-align: center; "><h4>Lenovo R&T Shanghai</h4></div>
<div style="text-align: center; "><h4>March. 2019</h4></div>
<div style="page-break-after: always;"></div>
<br/>

## Table of contents

1.   [What is device](#whatisdevice)

*   [What can device do](#cando)
 
*   [Features](#feature)

*   [Capability](#cap)
 
*   [Device Requirements](#require)
 
*   [Unity Settings](#unityset)
 
*   [How to play Demo](#demo)
 
*   [Quick Start](#start)
 
*   [Modules Tutorial](#modules)

*   [Scripting Reference](#script)



## 1. What is device
<h3 id="whatisdevice"></h3>

Skyblue devices. It mainly includes the support of DisplayEngine AR image display, 3dof head rotation tracking, 6dof position movement tracking,Gesture controller, plane finding or other functional modules.

## 2. What can device do
<h3 id="cando"></h3>
Device is a display engine that mixes reality on the mobile side.

- Gaze input
- Find plane
- Bluetooth controller
- Gesture controller
- Fingerprint
- Offline maps

## 3. Features
<h3 id ="feature"></h3>

- 3D mixed reality display  
- 3D object interaction  
- Rotate 360 degrees to watch  
- Unrestricted movement


## 4. Capability
<h3 id ="cap"></h3>
- low latency world tracking display <=20ms
- Compatible with all of lenovo AR glasses
- Multiple modes of interaction: gesture, gaze, controllor, voice



## 5. Device Requirements
<h3 id ="require"></h3>

#### Android
- daystAR G1
- daystAR G2
- skyblue 

## 6. Unity Settings
<h3 id ="unityset"></h3>

#### Android
- Anisortropic Texture ->per texture  
(Edit -> porject settings ->quality ->rendering)
     
![image](./Image/Anis_Tex.png)

- Anti Aliasing -> disabled  
(Edit -> porject settings ->quality ->rendering)   
  
![image](./Image/Anti_Alia.png)

- V Sync Count -> Don'tSync
(Edit -> porject settings ->quality ->other)
      
![image](./Image/V_Sync_Count.png)

- Player setting -> Rendering -> Multithreaded Rendering : disable
  
![image](./Image/Mult_Rend.png)

- Player setting -> Configuration ->Write Permission : External(SDCard) 
 
![image](./Image/Writ_Perm.png)


 
## 7. How to play Demo
<h3 id ="demo"></h3>

### FindPlanes
- Find and open the FindPlanes scene from the Project window( Sample/Glass/FindPlanes);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G1** supports).
- Click the start button to find the plane.
- Gaze is directed to the constant generated plane and click ok.
- Clicking the stop button will leave the current plane displayed.

### SkyblueHandleDemo
- Find and open the SkyblueHandleDemo scene from the Project window( Sample/Glass/SkyblueHandleDemo);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G2** supports).

### AndroidSystemFinger
- Find and open the AndroidSystemFinger scene from the Project window( Sample/Glass/AndroidSystemFinger);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G2** supports).

### GazeToCanvas
- Find and open the GazeToCanvas scene from the Project window( Sample/Glass/GazeToCanvas);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices.

### GazeToWorld
- Find and open the GazeToWorld scene from the Project window( Sample/Glass/GazeToWorld);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices.


### OfflineMap
- Find and open the OfflineMap scene from the Project window( Sample/Glass/  OfflineMap);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G1** supports).
- Perform multiple scans of the quasi - positioning area
- Select Export map.

![image](./Image/Offl_Map_Expo.png)

- Exit references re-enter the run.Select load map and rescan the relocation area.

![image](./Image/Offl_Map_Load.png)

### RGBDataExample
- Find and open the RGBDataExample scene from the Project window( Sample/Glass/  RGBDataExample);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **skyblue** supports).


### PointCloud
- Find and open the PointCloud scene from the Project window( Sample/Glass/  PointCloud);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G1** supports).

### ShowMeshExample
- Find and open the ShowMeshExample scene from the Project window( Sample/Glass/  ShowMeshExample);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices(Only this **daystAR G1** supports).


### GestureGuid
- Find and open the gestureGuid scene from the Project window( Sample/Glass/  gestureGuid);
- Add this scene in "**Build Settings**" under "**Scenes in Build**".
- Follow the building setup to build apk.
- Install and run apk on supported devices.

## 8. Quick Start
<h3 id ="start"></h3>

- Download and import the latest version of the [stARkit_device SDK](https://www.lenovo-mr.com/developer/tools/downLoad) (DaystAR G1 only supports 4.9 and later versions)
- Create a new scene and delete the default **Main Camera**.if Select **6dof** -> from the LarCamera to set the -> **tracking location** : true.   
  
![image](./Image/Trac_Posi_True.png)

- if Select **3dof**-> from the LarCamera to set the -> **tracking location** : true.

![image](./Image/Trac_Posi_Fals.png)

- if Select **gaze** input -> **LarCamera/EnableGazeInput** : true.

![image](./Image/Enab_Gaze_Inpu.png)

- Set Canvas **Render Mode** -> Wold Space. Set Canvas **Event Camera** -> **LarCamera/MainCamera**.

![image](./Image/Even_Came.png)

- The 3D Object interaction must inherit the [**GazeEventTrigger**](#GazeEventTrigger) interface or **EventTrigger** interface from the control script.  
  

	    using UnityEngine;
	    pubic class ObjectExample:GazeEventTrigger
	    {
	    public override void OnGazeClick(PointerEventData data)
	    {
	    Debug.Log("ObjectExample/OnGazeClick()");
	    }
	    }   
	     
	    //************************************************************
	     
	    using UnityEngine;
	    using UnityEngine.EventSystems;
	    pubic class ObjectExample:EventTrigger
	    {
	       public override void OnPointerClick(PointerEventData eventData)
	       {
	      Debug.Log("ObjectExample/OnPointerClick()");
	       }
	    }   
   


## 9. Modules Tutorial
<h3 id ="modules"></h3>

### LarCamera

LARSuite/Prefabs/LarCamera is for rendering 3D objects.

![image](./Image/LarCamera.png)

##### setting
`Track Position` Whether to switch from 3dof to 6dof.  
`eyeDepth` Set LarEye's RenderTexture Depth to the precision of the RenderTexture Depth buffer.  
`eyeAntiAliasing ` Set the anti-aliasing parameters for LarEye.  
`eyeHdr `  If HDR is enabled, set the format of RenderTexture and the HDR of LarEyede's camera to true.     
`overlayDepth`  Set LarOverlay RenderTexture Depth, RenderTexture Depth buffer accuracy. No effect for the time being.   
`overlayAntiAliasing` Setting LarOverlay antialiasing parameter is temporarily disabled.      
`overlayHdr` If HDR is enabled, set the format of RenderTexture and the HDR of LarEyede's camera to true.No effect for the time being.    
`vSyncCount` Sets the vsync number for devices and programs.
`masterTextureLimit`  Not working for a while.
`cpuPerfLevel` CPU performance level.   
`gpuPerfLevel` GPU performance level. 

 
`enableGazeInput` Is gaze input enabled? True is used.    
`HideEnableGazeInput` The gaze input icon is hidden.   
`Block` Set black screen effect. True to black screen.   
`cursorHideTime`  Time setting for cursor hiding when the device is not moving (hide cursor).      
`protectScreenTime` Setting the time to turn the screen saver on when the device is not moving (setting the nearClipPlane to the left and right of the camera to work).     
`protectScreeen` Whether screen saver is enabled. True is enabled.    
`powerOffTime `  Time setting for automatic device shutdown when the device is not moving (this function is not turned on temporarily).


### FindPlane
- Create a new scene and delete the default **Main Camera**.
- Drag **LARSuite/Prefabs/LarCamera**  into the Hierarchy.This is for rendering 3D objects. Select 6dof-> from the LarCamera to set the -> **tracking location** : true.  

![image](./Image/Trac_Posi_True.png)

- Drag **Sample/Glass/Prefabs/FindPlane**  into the Hierarchy. This is the UI that controls the call to the FindPlane interface. **FollowCamera** control UI is always in front of the view. [**FindPlaneExample**](#FindPlane) is responsible for the rendering and control of FindPlane.    

![Image](./Image/Find_Plan_Pref.png)

- `SetMovEnable (true)` and `SetCallBack(FindPlanesResultCallBack cb)` must be called before `StartFind()` can be called.

- `FindPlanesResultCallBack` returns data about the plane that you must use to generate the plane you want.

- [` PlaneData `](#FindPlane) and [` MeshRunable `](#FindPlane) you can imitate these two classes to generate the plane.

- All the point information is in the frame of **MainCamera**, and coordinate transformation should be paid attention to when using it.


### SkyblueHandle
- Create a new scene and delete the default **Main Camera**.
- Drag **LARSuite/Prefabs/LarCamera**  into the Hierarchy.This is for rendering 3D objects.
- Drag **LARSuite/Prefabs/SkyBlueHandleManager**  into the Hierarchy. [**SkyBlueHandleManager(Script)**](#SkyBlueHandleManager) is the bluetooth handle data receiving controller. Currently, the bluetooth handle only supports **daystAR G2**.

![image](./Image/Skyb_Hand_Mana.png)

**X_Sensitivity** : The sensitivity of X-axis gaze movement.  
**Y_Sensitivity** : The sensitivity of Y-axis gaze movement.

**Auto Boundary** : Is Gaze moving boundary calculated automatically according to fov.  
**X_Screen_Min** : X_Screen_Min is the minimum value of the screen X axis (range 0~0.5).  
**X_Screen_Max** : X_Screen_Max is the maxmum value of the screen X axis (range 0.5~1).    
**Y_Screen_Min** : Y_Screen_Min is the minimum value of the screen Y axis (range 0~0.5).  
**Y_Screen_Max** : Y_Screen_Max is the maxmum value of the screen Y axis (range 0.5~1).
**ShowBoundaryLine** : Is the gaze movement boundary shown at runtime.

- If your UI layout support unity Navigation function, you can call the `SkyBlueHandleManager. Instance. InteroperateToDirection()` to switch to the **direction key** control.
-  You can call the `SkyBlueHandleManager. Instance. InteroperateToGaze()` to switch to the **gaze** control.

### Fingerprint

- Create a new scene and delete the default **Main Camera**.
- Drag **LARSuite/Prefabs/LarCamera**  into the Hierarchy.This is for rendering 3D objects.
- Drag **LARSuite/Prefabs/FingerprintJAR**  into the Hierarchy. [**FingerprintJAR(Script)**](#FingerprintJAR) A is the fingerprint entry, verification and manager. Currently, the Fingerprint only supports **daystAR G2**.

- Record storage fingerprint
     

		public class Example : MonoBehaviour ,IFingerEnrollEvent
		{
			private string appNmae = "TestFingerprint";
			private string userName = "lenovo";
			private void Start()
			{	  
				FingerprintJAR.Instance.RegisterEnrollEvent(this);
				//Call the fingerprint entry function.
				FingerprintJAR.Instance.StartRecordFingerprints(appNmae,userName, CallBack);  
			}
		
			//Fingerprint results the callback.
			void CallBack(bool result)
			{
				Debug.Log("Record: " + result);
			}

			//Fingerprint progress
			public void EnrollProgress(int remaining)
			{
				Debug.Log("remaining: " + remaining);
			}
			
			//Reminder of nonstandard operation during fingerprint recording.
			public void EnrollHelp(string helpString)
			{
				Debug.Log("helpString: " + helpString);
			}
			
			//Error alerts during fingerprint recording
			public void EnrollError(string errString)
			{
				Debug.Log("errString: " + errString);
			}
			//The result of deleting a fingerprint
			public void Remove(bool success)
			{
			
			}
		}



- Fingerprint verification


		public class Example : MonoBehaviour, IFingerAuthEvent
		{
			private void Start()
			{
				FingerprintJAR.Instance.RegisterAuthEvent(this);
				//Call the fingerprint entry function.
				FingerprintJAR.Instance.StartRecongnizeFingerprint();
			}
	
			//Fingerprint verification successful
			public void AuthSuccess(string appName, string userName)
			{
				Debug.Log(" appName " + appName + "  userName  " + userName;);
			}
	
			//Reminder of nonstandard operation during fingerprint verification.
			public void AuthoFailed(string helpId)
			{
				Debug.Log("helpId: " + helpId);
			}
	
			//Error alerts during fingerprint verification
			public void AuthError(string errMsgId)
			{
				Debug.Log("errMsgId: " + errMsgId);
			}
			}



- Fingerprint management



	    public class Example : MonoBehaviour, IFingerEnrollEvent
	    {
	        private void Start()
	        {
	            FingerprintJAR.Instance.RegisterEnrollEvent(this);
	
	            //Get all fingerprint storage
	            List<string> names = FingerprintJAR.Instance.GetAllFingerUserName();
	
	            foreach (var item in names)
	            {
	                Debug.Log("UserName : " + item);
	            }
	
	            // Delete the first fingerprint store.
	            FingerprintJAR.Instance.RemoveFingerprint(names[0]);
	        }
	
	        // Fingerprint progress
	        public void EnrollProgress(int remaining)
	        {
	
	        }
	
	        //Reminder of nonstandard operation during fingerprint recording.
	        public void EnrollHelp(string helpString)
	        {
	
	        }
	
	        //Error alerts during fingerprint recording
	        public void EnrollError(string errString)
	        {
	
	        }
	
	        //The result of deleting a fingerprint
	        public void Remove(bool success)
	        {
	            Debug.Log("Remove :" + success);
	        }
	    }



### OffLineMapExample

- OfflineMap.SetExportMapCallBack(ExportMapCallBackFunc);                
- OfflineMap.SetLoadMapCallBack(LoadMapCallBackFunc, LoadMapComCallBackFunc);


	    using UnityEngine;
	    using LARSuite;
	    
	    public class OffLineMapExample : MonoBehaviour
	    {
	            void Start()
	            {
	                //Setting up callback functions for ExportMap and LoadMap
	                OfflineMap.SetExportMapCallBack(ExportMapCallBackFunc);
	                OfflineMap.SetLoadMapCallBack(LoadMapCallBackFunc, LoadMapComCallBackFunc);
	            }
	
	            public void ExportMapCallBackFunc(string path)
	            {
	                 print("The path to save slammap information is " + path);
	            }   
	                    
	            public void LoadMapCallBackFunc(int status)
	            {
	                 print("The LoadMap call status is " + status);
	            }
	
	            public void LoadMapComCallBackFunc()
	            {
	                 print("The LoadMap Call completion ");
	            }
	
	            public void ExportMap()
	            {
	                 OfflineMap.ExportMap();
	            }   
	                    
	            public void LoadMap()
	            {
	                 OfflineMap.LoadMap(OfflineMap.localPath);
	            }
	
	            public void ResetMap()
	            {
	                 OfflineMap.ResetMap();
	            }
	    } 

- OfflineMap.ExportMap();

- OfflineMap.LoadMap(string OfflineMapLocalPath);



## 10. Scripting Reference
<h3 id ="script"></h3>

- <a name="SkyBlueHandleManager">[**SkyBlueHandleManager**](./Scripts/SkyBlueHandleManager.html)</a> Class for handle control. Use this to control gaze move on the screen,triggers the determination and return events.

- <a name="FingerprintJAR">[**FingerprintJAR**](./Scripts/FingerprintJAR.html)</a> This class is the fingerprint control module, using it to control the fingerprint input and get the result callback, fingerprint verification and result callback, fingerprint delete rename.

- <a name="GazeTarget">[**GazeTarget**](./Scripts/GazeTarget.html)</a> Gaze target encapsulate gaze ray interaction target objet and the source camera.

- <a name="HandleManagerBase">[**HandleManagerBase**](./Scripts/HandleManagerBase.html)</a> Handle controls the parent class of the class. It contains the handle event and status receiving process, five key control and rotation control switch, handles event registration and cancellation.

- <a name="IFingerAuthEvent">[**IFingerAuthEvent**](./Scripts/IFingerAuthEvent.html)</a>  Fingerprint verification callback interface.Can do result processing in there.

- <a name="IFingerEnrollEvent">[**IFingerEnrollEvent**](./Scripts/IFingerEnrollEvent.html)</a> Fingerprint input callback interface class.Can do result processing in there.

- <a name="IGazeInputListener">[**IGazeInputListener**](./Scripts/IGazeInputListener.html)</a> An interface to listen GazeInputModule state change, like gaze enable/disable, gaze enter or exist GazeTarget.

- <a name="RGBData">[**RGBData**](./Scripts/RGBData.html)</a> Obtaining internal and external parameters of RGB.

- <a name="OffLineMap">[**OffLineMap**](./Scripts/OffLineMap.html)</a> Relocation function for slam map information processing.

- <a name="FindPlane">[**FindPlane**](./Scripts/FindPlane.html)</a> This class provides the data needed to find plane.

- <a name="PointCloud">[**PointCloud**](./Scripts/PointCloud.html)</a> This is a class of how to get point cloud data and process data.

- <a name="GazeEventTrigger">[**GazeEventTrigger**](./Scripts/GazeEventTrigger.html)</a>  A customize EventTrigger for gaze event. Pointer events are mapped to Gaze events now, we supply four Gaze event: GazeEnter, GazeClick, GazeMove, and GazeExist. 

- <a name="GestureInfo">[**GestureInfo**](./Scripts/GestureInfo.html)</a>  A
You can use this class to get the necessary information about the gesture.


<br/>
<br/>
<br/> 

[Report a problem on this page](../Report/Report.html)
<br/>
<br/>