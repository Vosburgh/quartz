---
title: Weapon Sway
description: A brief summary of the page's contents.
tags:
  - godot
  - fps
  - tutorial
  - feature
date: 2025-07-03
draft: "false"
---

# Weapon Sway

## Summary

Given a scene structure like so:

```gdscript 
head/camera                          # Camera node
head/camera/RightHandSlot            # Anchor point (sway_weapon.gd)
head/camera/RightHandSlot/Flashlight # Example held item
head/camera/RightHandSlot/HandGun    # Example held item
```

A weapon sway effect can be achieved by attaching a script to `head/camera/RightHandSlot` with the following:

```gdscript
#sway_weapon.gd
extends Node3D

@export var smooth: float = 5.0 
@export var sway_multiplier: float = 0.05 # reduces mouse input to a value closer to radians 

var mouse_input: Vector2

func _unhandled_input(event: InputEvent) -> void:
	# Capture mouse input
	if event is InputEventMouseMotion:
		mouse_input = event.relative
		
func _process(delta: float) -> void:
	weapon_sway(delta)
	
func weapon_sway(delta: float) -> void:
	# Lerps mouse back to rest over time because we're capturing relative mouse input change
	mouse_input = lerp(mouse_input, Vector2.ZERO, smooth * delta)

	# Lerps rotation towards the target rotation pitch/yaw
	rotation.x = lerp(rotation.x, -mouse_input.y * sway_multiplier, smooth * delta)
	rotation.y = lerp(rotation.y, -mouse_input.x * sway_multiplier, smooth * delta)
	
	# Clamp rotation within a nice range
	rotation.y = clamp(rotation.y, deg_to_rad(-30), deg_to_rad(30))
	rotation.x = clamp(rotation.x, deg_to_rad(-30), deg_to_rad(30))
```

## Key Points
1. Capture Mouse Input in relative units
1. Constantly lerping mouse_input to `[0,0]` simulates a spring and ensures zero is reached.
1. Lerp respective rotation axis by the relative mouse input (in pixel units) by a sway multiplier (to reduce into something useful in radians).
1. Clamp rotation of x/y to `[-30,30]`, otherwise with fast enough movement the sway will loop around.

## Caveats
- Because we constantly lerp `head/camera/RightHandSlot`'s `rotation.x` and `rotation.y` to 0, we must ensure the starting rotation's must be also be `0,0`.

Therefore anything to be swayed must be a child of this node.

---

_Last updated: 2025-07-03_