# Interaction Script
## Description 
HARMONI enables to compose an interaction very easily. The interaction consists of different steps, that can be ran all together, or they can wait for another action to accomplish.
The _ demo.json _ example is the following:
~~~
[{"set": "sequence", 
  "steps": 
      [
        {"bot_micol": 
           {"action_goal": "REQUEST", "resource_type": "service", "wait_for": "new", "trigger": "\"hey\""}}, 
        {"tts_default": 
           {"action_goal": "REQUEST", "resource_type": "service", "wait_for": "new"}}, 
        [
         {"face_mouth_default": 
           {"action_goal": "DO", "resource_type": "actuator", "wait_for": ""}}, 
         {"speaker_default": 
           {"action_goal": "DO", "resource_type": "actuator", "wait_for": "new"}}
        ]
       ]
  }
]
~~~
The _set_ of interaction is composed by a _sequence_ of action. Each _steps_ is then defined into an array of dict.
Each action has the name of the module  (e.g., bot, tts, face_mouth, speaker) plus the id that you find in the `/HARMONI/harmoni_core/harmoni_decision/config/configuration.yaml`(e.g., default, micol).
The name is: $MODULENAME + "_" + $MODULEID.
Each action contains the following fields:
- action_goal: enum (DO, REQUEST, START, STOP)
- resource_type: string (actuator, detector, sensor)
- wait_for: string (new: if you are waiting for the results of the previous module to start the action)

