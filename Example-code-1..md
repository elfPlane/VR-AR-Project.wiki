# Scripts(AR)

###  1. Hand gesture recognition
A sample script that recognizes hand gestures and triggers events on AR objects

```
using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;// scenemanagement import
using Leap;


public class fhsht_2 : MonoBehaviour {

   Controller controller;
   Hand grabHand = null;
   Hand openHand = null;
   private Transform tr;
   bool gestureControl = false;
   public bool TouchFlag=  false;
   public bool grabFlag = false;
   public AudioClip grab_sound;
   private AudioSource source = null;
   public AudioClip Dance;
   public bool countr = false;
   public bool startcheck = false;
   public bool checkbit = false;
   private Animator animator;
   bool grabloc = false;

   // Use this for initialization
   void Start () {
      controller = new Controller();
      tr = GetComponent<Transform>();
      source = GetComponent<AudioSource> ();
      this.source = this.gameObject.GetComponent<AudioSource> ();
      animator = this.gameObject.GetComponent<Animator>();
      Invoke ("stac", 0.2f);
   }

   // Update is called once per frame
   void Update () {
      Frame frame = controller.Frame();
      Grabbing (frame);
   }

   void OnCollisionEnter(Collision other)
   {
      if (TouchFlag == false) {
         TouchFlag = true;
      }
      
      Invoke ("trm", 2.0f);

   }

   void Grabbing(Frame frame){

      if (TouchFlag == true) {
         if (frame.Hands.Count == 1) {// one hand 
            Hand crtHand = frame.Hands [0];

            if (crtHand.IsLeft) {// left hand
               if (crtHand.PalmNormal.z > 0.2) {
                  gestureControl = true;

                  if (crtHand.GrabStrength < 0.5) {// palm
                     return;
                  } else if (crtHand.GrabStrength > 0.6) {// grab
                     // Get the fish
                     source.PlayOneShot(grab_sound, 0.5f);

                     if (TouchFlag == true) {
                        grabloc = true;
                        if (countr == false && startcheck == true && grabloc == true) {
                           checkbit = true;
                           countr = true;
                           animator.SetBool ("IsDance", true);
                           Invoke ("StopEmotion", 12.0f);
                           source.PlayOneShot (Dance, 12.0f);
                           Invoke ("Loading", 10.0f);
                        }
                        Invoke ("grlog", 1.0f);
                     }
                     return;
                  }
               } else {
                  gestureControl = false;
                  print ("초기화");
               }
            } else if (crtHand.IsRight) {// right hand
               // print("팜 노말" + crtHand.PalmNormal.z);
               if (crtHand.PalmNormal.z > 0.2) {
                  gestureControl = true;
                  if (crtHand.GrabStrength < 0.5) {// palm

                     return;
                  } else if (crtHand.GrabStrength > 0.6) {// grab
                     source.PlayOneShot(grab_sound, 0.5f);
                     if (TouchFlag == true) {
                        grabloc = true;
                        if (countr == false && startcheck == true && grabloc == true) {
                           checkbit = true;
                           countr = true;
                           animator.SetBool ("IsDance", true);
                           Invoke ("StopEmotion", 12.0f);
                           source.PlayOneShot (Dance, 12.0f);
                           Invoke ("Loading", 10.0f);
                        }
                        Invoke ("grlog", 1.0f);
                     }                  
                     return;
                  }
               } else {
                  gestureControl = false;
                  print ("초기화");
               }
            }
         } else if (frame.Hands.Count == 2) {// two hand
         }
      }
   }

   // Update is called once per frame
   void bitc() {
      countr = false;
   }

   void stac() {
      startcheck = true;
   }
   void Loading(){
      SceneManager.LoadScene ("Mission01(Fish)");   
   }

   void grlog(){
      grabloc = false;
   }
   void trm(){
      TouchFlag = false;
   }
}
```

###  2. Event
A sample script of an event for a hand gesture and a link to a VR

```
using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;// scenemanagement import

public class fisht : MonoBehaviour {
   private AudioSource source = null;
   public AudioClip Dance;
   public bool countr = false;
   public bool startcheck = false;
   public bool checkbit = false;
   private Animator animator;

   // Use this for initialization
   void Start () {
      this.source = this.gameObject.GetComponent<AudioSource> ();
      animator = this.gameObject.GetComponent<Animator>();
      Invoke ("stac", 0.7f);
   }

   // Update is called once per frame
   void Update () {

   }

   void OnCollisionEnter(Collision other)
   {
      if (countr == false && startcheck == true && other.gameObject.tag == "Magichand") {
         checkbit = true;
         countr = true;
         animator.SetBool ("IsDance", true);
         Invoke ("StopEmotion", 12.0f);
         source.PlayOneShot (Dance, 3.0f);
         Invoke ("recall", 3.0f);
         Invoke ("recall", 6.0f);
         Invoke ("recall", 9.0f);
         Invoke ("Loading", 8.0f);
      }
   }

   // Update is called once per frame
   void bitc() {
      countr = false;
   }

   void stac() {
      startcheck = true;
   }
   void Loading(){
      SceneManager.LoadScene ("Mission01(Fish)");   
   }
   void recall(){
      source.PlayOneShot (Dance, 3.0f);
   }
}
