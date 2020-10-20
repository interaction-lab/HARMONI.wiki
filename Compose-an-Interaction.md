# Interaction Script
## Description 
HARMONI enables to compose an interaction very easily. The interaction consists of different steps, that can be ran all together, or they can wait for another action to accomplish.
The _demo.json_ example is the following:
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
If the actions should start in parallel, you need to insert them into an array.
Each action contains the following fields:
- action_goal: enum (DO, REQUEST, START, STOP)
- resource_type: string (actuator, detector, sensor)
- wait_for: string (new: if you are waiting for the results of the previous module to start the action)

## Modify the interaction
To compose or modify the interaction, you only need to add a new action into the .json file. 
You can use VisualStudio Code for editing the json file, in the terminal run: `code`
For example, if you need to add a GUI into your interaction that start in parallel with speaker and face you can add it as follows:
~~~
[{"set": "sequence", 
  "steps": 
      [
        {"bot_micol": 
           {"action_goal": "REQUEST", "resource_type": "service", "wait_for": "new", "trigger": "\"hey\""}}, 
        {"tts_default": 
           {"action_goal": "REQUEST", "resource_type": "service", "wait_for": "new"}}, 
        [
         {"web_default": 
           {"action_goal": "DO", "resource_type": "actuator", "wait_for": ""}},
         {"face_mouth_default": 
           {"action_goal": "DO", "resource_type": "actuator", "wait_for": ""}}, 
         {"speaker_default": 
           {"action_goal": "DO", "resource_type": "actuator", "wait_for": "new"}}
        ]
       ]
  }
]
~~~
