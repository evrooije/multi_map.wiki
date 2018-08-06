#### Description
The update time of the HUD, e.g. the default of 0.25 means the HUD is updated every 1/4th of a second (0.25s).

#### Example

    multi_map.hud.update_time = 0.1

Sets the update time to a faster 0.1 seconds.
#### Notes
* Keep in mind that the updates to the HUD are sent to all online players in a multiplayer game. So updating more frequently with many players could result in increased network traffic, processing and possibly lag
* 0.2, 0.25 seconds seems to keep up with normal walking