### Activity flags
* standart (Default. The system always creates a new instance of the activity in the target task and routes the intent to it.)
* singleTop (If an instance of the activity already exists at the top of the target task, the system routes the intent to that instance through a call to its onNewIntent() method, rather than creating a new instance of the activity.)
* singleTask (The system creates the activity at the root of a new task and routes the intent to it. However, if an instance of the activity already exists, the system routes the intent to existing instance through a call to its onNewIntent() method, rather than creating a new one.)
* singleInstance (Same as "singleTask", except that the system doesn't launch any other activities into the task holding the instance. The activity is always the single and only member of its task.)
### Activity lifecycle
* onCreate (This method receives the parameter savedInstanceState, which is a Bundle object containing the activity's previously saved state. If the activity has never existed before, the value of the Bundle object is null.)
* onStart (The onStart() call makes the activity visible to the user, as the app prepares for the activity to enter the foreground and become interactive. )
* onResume (This is the state in which the app interacts with the user. The app stays in this state until something happens to take focus away from the app. Such an event might be, for instance, receiving a phone call, the user’s navigating to another activity, or the device screen’s turning off.)
* onPause (As long as the activity is still partially visible but not in focus, it remains paused.)
* onStop (When your activity is no longer visible to the user, it has entered the Stopped state, and the system invokes the onStop() callback. This may occur, for example, when a newly launched activity covers the entire screen. The system may also call onStop() when the activity has finished running, and is about to be terminated.)
* onSaveInstanceState
* onDestroy (Is called before the activity is destroyed. The system invokes this callback either because:
the activity is finishing (due to the user completely dismissing the activity or due to finish() being called on the activity), or
the system is temporarily destroying the activity due to a configuration change (such as device rotation or multi-window mode). You can distinguish between these two scenarios with the isFinishing() method.)
### Fragment lifecycle
* onAttach()
* onCreate(Bundle)
* onCreateView(Bundle)
* onActivityCreated(Bundle)
* onStart()
* onResume()
* onPause()
* onStop()
* onSaveInstanceState()
* onDestroyView()
* onDestroy()
* onDetach()
### View lifecycle

### Service methods
### Api updates
### Internals
layers
art
dalvik
jit

