# rsn_interfaces

ROS 2 (Humble) messages and actions for the robotic scrub nurse (RSN) on the
xArm7. They are used by the `rsn` package
([MA_Huitao_Sun_RSN_xArm7_ACT](https://github.com/SPARC-FAU/MA_Huitao_Sun_RSN_xArm7_ACT)), which also describes the whole system and
how to build the workspace.

## Messages

| Message | Published by | Content |
|---|---|---|
| `HandState` | `zed_hand_node` (`/hand_state`), `d405_hand_node` (`/d405/hand_state`) | Per-frame hand observation: palm pose (hand frame), palm normal, finger direction, index fingertip, thumb tip and pinch, openness, MediaPipe confidence and the 21 raw landmarks. Sent for every processed frame; `valid = false` and NaN fields when no hand is found. This is the hand stream recorded for imitation learning. |
| `HandPoseWithFeatures` | `zed_hand_node` | Older, smaller hand message (position, palm normal, finger direction, openness), used for visualisation only. |

Frames: `/hand_state` is in the robot base frame (`link_base`), `/d405/hand_state`
in the D405 optical frame. All 3D values are in metres. Each field is documented
in the `.msg` file.

## Actions

| Action | Server | Client | Purpose |
|---|---|---|---|
| `RunHandover` | `handover_bt_node` | voice request, evaluation GUI | Run one full handover: perceive, pick up, deliver, release, retreat. The result `reason` says how it ended (`released`, `hand_not_found`, `release_timeout`, ...). |
| `DetectInstrument` | `instrument_detection_node` | handover behaviour tree | Find the requested instrument on the tray and return its grasp pose. |
| `DetectHand` | `zed_hand_node` | handover behaviour tree | Wait until the receiver's hand is seen stably and return its pose. |

## Build

```bash
cd ~/ros2_ws
colcon build --packages-select rsn_interfaces rsn
```

Rebuild `rsn` after any change here.

## License

Apache-2.0.
