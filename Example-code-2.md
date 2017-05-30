# Scripts(VR)

## Main Camera
* Mouse Look script for projecting an appropriate graphics image according to the user's point of view through the gyro data transmitted via the trinusVR

```
using UnityEngine;
using System.Collections;

/// MouseLook rotates the transform based on the mouse delta.
/// Minimum and Maximum values can be used to constrain the possible rotation

/// To make an FPS style character:
/// - Create a capsule.
/// - Add the MouseLook script to the capsule.
///   -> Set the mouse look to use LookX. (You want to only turn character but not tilt it)
/// - Add FPSInputController script to the capsule
///   -> A CharacterMotor and a CharacterController component will be automatically added.

/// - Create a camera. Make the camera a child of the capsule. Reset it's transform.
/// - Add a MouseLook script to the camera.
///   -> Set the mouse look to use LookY. (You want the camera to tilt up and down like a head. The character already turns.)
[AddComponentMenu("Camera-Control/Mouse Look")]
public class MouseLook : MonoBehaviour {

   public enum RotationAxes { MouseXAndY = 0, MouseX = 1, MouseY = 2 }
   public RotationAxes axes = RotationAxes.MouseXAndY;
   public float sensitivityX = 15F;
   public float sensitivityY = 15F;

   public float minimumX = -360F;
   public float maximumX = 360F;

   public float minimumY = -60F;
   public float maximumY = 60F;

   float rotationY = 0F;

   void Update ()
   {
      if (axes == RotationAxes.MouseXAndY)
      {
         float rotationX = transform.localEulerAngles.y + Input.GetAxis("Mouse X") * sensitivityX;

         rotationY += Input.GetAxis("Mouse Y") * sensitivityY;
         rotationY = Mathf.Clamp (rotationY, minimumY, maximumY);

         transform.localEulerAngles = new Vector3(-rotationY, rotationX, 0);
      }
      else if (axes == RotationAxes.MouseX)
      {
         transform.Rotate(0, Input.GetAxis("Mouse X") * sensitivityX, 0);
      }
      else
      {
         rotationY += Input.GetAxis("Mouse Y") * sensitivityY;
         rotationY = Mathf.Clamp (rotationY, minimumY, maximumY);

         transform.localEulerAngles = new Vector3(-rotationY, transform.localEulerAngles.y, 0);
      }
   }   
}
```

###  1. Grab
A sample script that contains the movement of fish objects, events based on hand gesture recognition

```
using UnityEngine;
using System.Collections;
using Leap;

public class Grab_bass : MonoBehaviour {

   Controller controller;
   Hand grabHand = null;
   Hand openHand = null;
   private Transform tr;
   bool gestureControl = false;
   public bool TouchFlag=  false;
   public bool grabFlag = false;
   public bool moveFlag = true;
   private Fish_ScoreUI gameUI_score;
   private Fish_NameUI gameUI_name;
   private Fish_ExplanationUI gameUI_Explanation;
   public AudioClip grab_sound;
   private AudioSource source = null;

   // Use this for initialization
   void Start () {
      controller = new Controller();
      tr = GetComponent<Transform>();
      source = GetComponent<AudioSource> ();
      Destroy(this.gameObject, 20);
      gameUI_score = GameObject.Find ("Fish_UI").GetComponent<Fish_ScoreUI> ();
      gameUI_name = GameObject.Find ("Fish_UI").GetComponent<Fish_NameUI> ();
      gameUI_Explanation = GameObject.Find ("Fish_UI").GetComponent<Fish_ExplanationUI> ();
   }

   // Update is called once per frame
   void Update () {

      //Fish Movement
      if(moveFlag)
         transform.Translate(Vector3.forward*7.0f*Time.deltaTime); 

      Frame frame = controller.Frame();
      Grabbing (frame);
   }

   void OnCollisionEnter(Collision other)
   {
      TouchFlag = true;
   }

   void Grabbing(Frame frame){

      if (TouchFlag == true) {
         if (frame.Hands.Count == 1) { // one hand 
            Hand crtHand = frame.Hands [0];

            if (crtHand.IsLeft) { // left hand
               if (crtHand.PalmNormal.z > 0.2) {
                  gestureControl = true;

                  if (crtHand.GrabStrength < 0.5) { // palm
                     grabFlag = true;
                     transform.Translate (Vector3.forward * (float)1);
                     TouchFlag = false;
                     return;
                  } else if (crtHand.GrabStrength > 0.8) { // grab
                     // Get the fish
                     source.PlayOneShot(grab_sound, 0.5f);
                     if (grabFlag == true) {
                        Destroy (this.gameObject);
                        gameUI_score.DispScore (1);
                        gameUI_name.DispName ("Bass");
                        gameUI_Explanation.DispExplanation ("배스는 물의 흐름이 없는 호수나 하천에 새우 종류나 작은 어류를 먹는다. " +
                           "수컷은 둥지를 만들어 암컷을 유인하여 알을 낳게 하고, 알을 낳은 후에는 둥지를 보호한다.");
                        TouchFlag = false;
                        grabFlag = false;
                     }
                     else
                        transform.Translate(Vector3.forward*0.0f*Time.deltaTime);                     
                     return;
                  }
               } else {
                  gestureControl = false;
                  print ("초기화");
               }
            } else if (crtHand.IsRight) { // right hand               
               if (crtHand.PalmNormal.z > 0.2) {
                  gestureControl = true;
                  if (crtHand.GrabStrength < 0.5) { // palm
                     TouchFlag = false;
                     transform.Translate (Vector3.forward * (float)1);
                     grabFlag = true;
                     return;
                  } else if (crtHand.GrabStrength > 0.8) {// grab
                     source.PlayOneShot(grab_sound, 0.5f);
                     if (grabFlag == true) {
                        Destroy (this.gameObject);
                        gameUI_score.DispScore (1);
                        gameUI_name.DispName ("Bass");
                        gameUI_Explanation.DispExplanation ("배스는 물의 흐름이 없는 호수나 하천에 새우 종류나 작은 어류를 먹는다. 수컷은 둥지를 만들어 암컷을 유인하여 알을 낳게 하고, 알을 낳은 후에는 둥지를 보호한다.");
                        TouchFlag = false;
                        grabFlag = false;
                     }
                     else{                        
                        StartCoroutine ("wait");
                        return;
                     }                  
                     return;
                  }
               } else {
                  gestureControl = false;
                  print ("초기화");
               }
            }
         } else if (frame.Hands.Count == 2) { // two hand

         }
      }
   }

   IEnumerator wait() {
      moveFlag = false;
      yield return new WaitForSeconds (3.0f);
      moveFlag = true;
   }
}
```

###  2. SpawnPoint
Example script that fish appear.

```
using UnityEngine;
using System.Collections;

public class BassSpawnPoint : MonoBehaviour {

   public Transform[] points;
   public GameObject BassPrefab;
   public float createTime = 2.0f;
   public int maxBass = 2;
   public bool isGameOver = false;

   // Use this for initialization
   void Start () {

      points = GameObject.Find ("BassSpawnPoint").GetComponentsInChildren<Transform> ();

      if (points.Length > 0) {
         StartCoroutine (this.CreateBass ());
      }

   }

   IEnumerator CreateBass()
   {
      while( !isGameOver)
      {
         int BassCount = (int)GameObject.FindGameObjectsWithTag ("Bass").Length;

         if(BassCount < maxBass)
         {
            yield return new WaitForSeconds (createTime);

            int idx = Random.Range(1, points.Length);

            Instantiate (BassPrefab, points [idx].position, points [idx].rotation);
         }else{
            yield return null;
         }
      }
   }
}
```

###  3. UI
Example script showing fish's score

```
using UnityEngine;
using UnityEngine.UI;
using System.Collections;
using UnityEngine.SceneManagement;// scenemanagement import

public class Fish_ScoreUI : MonoBehaviour {

   public Text txtScore;
   private int totScore = 0;

   // Use this for initialization
   void Start () {

      DispScore (0);
   
   }

   void Update () {

      if (totScore >= 100) {
         SceneManager.LoadScene ("Loading2");   
      }

   }
   
   public void DispScore(int score) {

      totScore += score;
      txtScore.text = totScore.ToString ();
   }
}
