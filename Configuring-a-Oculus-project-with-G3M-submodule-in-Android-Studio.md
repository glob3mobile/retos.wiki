# Installing and executing Oculus 1.0.0.0 Mobile SDK Project from Android Studio.

## Steps

**1. Start from a fresh Oculus 1.0.0.0 Mobile SDK copy. Import the whole copy as an Android Studio project.**
	
Although 6 demo samples are included, Oculus is intended to be used as a single project. You should have this into account while you are performing operations as adding libraries or rebuilding - making a demo.

**2. Define the NDK path.** To do so, add the property **ndk.dir = "path"** to the “local.properties” file that could be found in the project root.

**3. Copy missing file into Oculus360VideosSDK.** Apparently a native file, “turbojpeg.h”, was removed from Oculus360VideosSDK native sources folder (Src), but it is still necessary to compile the whole project, so you should copy it again, e. g., from the one in the Oculus360PhotosSDK subproject.

**4. Introduce your own Android and Build Tools versions.**  This should be done inside the build.gradle files for the six demo projects (Cinema, 360Photos, 360Videos, VrCubeFramework, VrCubeSurface and VrCubeNative). Your SDK and buildTools could be read at your Android SDK Manager application.

    compileSdkVersion 22
    buildToolsVersion '23.0.2'

**5. Define “tools-replace” properties for every demo.** This should be done inside its AndroidManifest.xml files, by adding:

    xmlns:tools="http://schemas.android.com/tools"

into the Manifest tag, and :

    tools:replace="android:label"

into the Application tag.

**6. Make / Rebuild project and choose one of the demo configurations to execute a demo.**

# Adding G3M libraries and code into an Oculus demo.

## Steps

**1. Start from a copy of one of the six demo projects.** We choose to do it from the VrCube-Framework. Don’t forget to add the project to the settings.gradle in the project root.

**2. If you are thinking about using the headset sensors values in your project, please follow the instructions. Otherwise, you are free to go to step 3:**

a. Include VrModel as a dependency for the project: this should be done in the “Android.mk” file you will found in the “JNI” folder. There, overwrite the LOCAL_STATIC_LIBRARIES line so it includes vrmodel:

    LOCAL_STATIC_LIBRARIES  += systemutils vrmodel vrsound vrlocale vrgui vrappframework libovrkernel

and add the following line at the end of the file:

    $(call import-module,VrAppSupport/VrModel/Projects/AndroidPrebuilt/jni)
	
b. Open the “VrCubeFramework.cpp” native source file to import the Scene class: 

    #include "SceneView.h"
	
c. Look for an inner class called VrCubeWorld in the file. In the public part of its definition, insert the following:

    OvrSceneView       Scene;

    static float theYaw;
    static float thePitch;
    static float theRoll;

d. Outside the class definition, add the following lines:

    float VrCubeWorld::theYaw = 0;
    float VrCubeWorld::thePitch = 0;
    float VrCubeWorld::theRoll = 0;


e. Overwrite the class constructor:

    VrCubeWorld::VrCubeWorld() :
      SoundEffectContext( NULL ),
      SoundEffectPlayer( NULL ),
      GuiSys( OvrGuiSys::Create() ),
      Locale( NULL ),
      Random( 2 )
    {
      
    }


f. Overwrite the OneTimeInit method:

    void VrCubeWorld::OneTimeInit( const char * fromPackageName, const char * launchIntentJSON, const char * launchIntentURI )
    {
      OVR_UNUSED( fromPackageName );
      OVR_UNUSED( launchIntentJSON );
      OVR_UNUSED( launchIntentURI );
    
      const ovrJava * java = app->GetJava();
      SoundEffectContext = new ovrSoundEffectContext( *java->Env, java->ActivityObject );
      SoundEffectContext->Initialize();
      SoundEffectPlayer = new OvrGuiSys::ovrDummySoundEffectPlayer();
    
      Locale = ovrLocale::Create( *app, "default" );
    
      String fontName;
      GetLocale().GetString( "@string/font_name", "efigs.fnt", fontName );
      GuiSys->Init( this->app, *SoundEffectPlayer, fontName.ToCStr(), &app->GetDebugLines() );
    
      const OvrStoragePaths & paths = app->GetStoragePaths();
    
      Array<String> SearchPaths;
      paths.PushBackSearchPathIfValid( EST_SECONDARY_EXTERNAL_STORAGE, EFT_ROOT, "RetailMedia/", SearchPaths );
      paths.PushBackSearchPathIfValid( EST_SECONDARY_EXTERNAL_STORAGE, EFT_ROOT, "", SearchPaths );
      paths.PushBackSearchPathIfValid( EST_PRIMARY_EXTERNAL_STORAGE, EFT_ROOT, "RetailMedia/", SearchPaths );
      paths.PushBackSearchPathIfValid( EST_PRIMARY_EXTERNAL_STORAGE, EFT_ROOT, "", SearchPaths );
    
      const char * scenePath = "Oculus/tuscany2.ovrscene";
      String SceneFile;
      
      if ( GetFullPath( SearchPaths, scenePath, SceneFile ) )
      {
         MaterialParms materialParms;
         materialParms.UseSrgbTextureFormats = false;
         Scene.LoadWorldModel( SceneFile.ToCStr(), materialParms );
         Scene.SetYawOffset( -M_PI * 0.5f );
      }
      else
      {
         LOG( "OvrApp::OneTimeInit SearchPaths failed to find %s", scenePath );
      }
    }

g. Overwrite the OneTimeShutdown method:

    void VrCubeWorld::OneTimeShutdown()
    {
      delete SoundEffectPlayer;
      SoundEffectPlayer = NULL;
    
      delete SoundEffectContext;
      SoundEffectContext = NULL;
    }


h: Overwrite the Configure method:

    void VrCubeWorld::Configure( ovrSettings & settings )
    {
      settings.PerformanceParms.CpuLevel = 2;
      settings.PerformanceParms.GpuLevel = 2;
    }


i: Overwrite the Frame method:

    Matrix4f VrCubeWorld::Frame( const VrFrame & vrFrame )
    {
      // Player movement.
      Scene.Frame( vrFrame, app->GetHeadModelParms() );

      // Update GUI systems after the app frame, but before rendering anything.
      GuiSys->Frame( vrFrame, Scene.GetCenterEyeViewMatrix() );

      //Updating my headset data;
      theYaw = Scene.GetEyeYaw();
      thePitch = Scene.GetEyePitch();
      theRoll = Scene.GetEyeRoll();

      return Scene.GetCenterEyeViewMatrix();
    }

j: Overwrite the DrawEyeView method.

    Matrix4f VrCubeWorld::DrawEyeView( const int eye, const float fovDegreesX, const float fovDegreesY, ovrFrameParms & frameParms )
    {
      OVR_UNUSED( frameParms );

      const Matrix4f viewMatrix = Scene.GetEyeViewMatrix( eye );
      const Matrix4f projectionMatrix = Scene.GetEyeProjectionMatrix( eye, fovDegreesX, fovDegreesY );
      const Matrix4f eyeViewProjection = Scene.DrawEyeView( eye, fovDegreesX, fovDegreesY );

      frameParms.ExternalVelocity = Scene.GetExternalVelocity();
      frameParms.Layers[VRAPI_FRAME_LAYER_TYPE_WORLD].Flags |= VRAPI_FRAME_LAYER_FLAG_CHROMATIC_ABERRATION_CORRECTION;

      GuiSys->RenderEyeView( Scene.GetCenterEyeViewMatrix(), viewMatrix, projectionMatrix );

      return eyeViewProjection;
    }


k: Finally, three new functions should be included into the “extern C” area at the end of the file. These functions could be used later from the Java code to retrieve the sensors values.

    float Java_com_oculus_vrcubeworld_MainActivity_getHeadSetYaw(JNIEnv * jni, jclass clazz) {
      return OVR::VrCubeWorld::theYaw;
    }
    
    float Java_com_oculus_vrcubeworld_MainActivity_getHeadSetRoll(JNIEnv * jni, jclass clazz) {
      return OVR::VrCubeWorld::theRoll;
    }
    
    float Java_com_oculus_vrcubeworld_MainActivity_getHeadSetPitch(JNIEnv * jni, jclass clazz) {
      return OVR::VrCubeWorld::thePitch;
    }

Please note that the function definition should be “Java_package_class_name(JNIEnv *jni, jclass clazz, ….. )”

**3. Import the G3MAndroidSDK project inside the Oculus project.** To do so, select the project root and then click on File->New->Import Module. A new window will appear in which you can select the G3MAndroidSDK project path as source. The importation process will generate a submodule for G3MAndroidSDK and another one for G3MSharedSDK.

Sometimes the importation process does not include G3MSharedSDK automatically. If that were your case, you could continue anyway. A module for G3MAndroidSDK will be generated, in which you can add a new source package. It is mandatory to name that package “org.glob3.mobile.generated”. Include all G3MSharedSDK files in that package to make the module work properly.

**4. Since G3MAndroidSDK is a library, the Activity tag in G3MAndroidSDK’s manifest should be removed.** Otherwise, your project will generate two non-working apk’s.

The application tag should be like the following:

     <application
       android:label="G3MAndroidSDK" >
    
     </application>

**5. Include G3MAndroidSDK as a submodule in Gradle files,** by introducing changes in both build.gradle and settings.gradle files from the Oculus project root.

A new line should be added into the “flatdir” area of the “build.gradle” file:

    dir "$rootProject.projectDir/g3MAndroidSDK/libs"

Into the “settings.gradle” file, the “include” line should be overwritten so it includes the ‘g3MAndroidSDK’ module:

    include ':', 'VrApi:Projects:AndroidPrebuilt', 'VrAppSupport:VrLocale:Projects:AndroidPrebuilt', 'VrAppSupport:VrSound:Projects:AndroidPrebuilt', 'VrAppSupport:SystemUtils:Projects:AndroidPrebuilt', 'VrAppSupport:VrGUI:Projects:AndroidPrebuilt','g3MAndroidSDK'

**6. Include G3MAndroidSDK as a dependency in your demo project.** To do so, include a new line in the “dependencies” area for the “build.gradle” file in your demo:

    compile project(':g3MAndroidSDK')

**7. Develop your G3M code as usual, in the Java source files section for the demo project.** Don’t forget to include a G3M layout in “res-layout” folder and your Oculus development signature in the “assets” folder.

If you are starting your G3M code from scratch and not using the demos, you will need to set the G3M layout over the Oculus’s default green screen. A snippet on how to do it is shown below these lines:

    private void oculusBridge (){
       /***
       * It will modify the standard Oculus scene to include a globe inside it ...
       */
    
      ViewGroup ct = (ViewGroup) this.findViewById(android.R.id.content);
      SurfaceView sw = (SurfaceView) ct.getChildAt(0);
      sw.setLayoutParams(new LinearLayout.LayoutParams(1,1,0));
      ct.removeView(sw);
      LayoutInflater l = getLayoutInflater();
      RelativeLayout r = (RelativeLayout) l.inflate(R.layout.g3mlayout, null);
      r.addView(sw);
      setContentView(r);
    }

**8. “Rebuild project” and execute your demo configuration.**
