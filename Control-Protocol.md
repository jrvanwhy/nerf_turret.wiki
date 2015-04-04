# Miscellaneous
* **Mailboxes:** The first incoming and outgoing mailbox (0 and 0, respectively) is used for all protocol communication.
* **Program name:** The name of the program is nerf.rxe
* **Multiple commands:** Both incoming and outgoing commands may be concatenated together into a single mailbox message (for efficiency). For example, both the Set Yaw and Set Pitch commands may be sent in a single message by concatenating them.
* **Bounds checking:** If a position command is sent which commands an out-of-range position, the position target will be clamped between the minimum and maximum bounds.

# Host -> NXT Commands

### Set Yaw
* **ID:** 1
* **Description:** Sets the position target for the yaw controller.
* **Format:** 3 byte message: "0x01 LSB MSB". The position is a two's-complement 16 bit integer (with a little endian byte order).
* **Additional Information:** If the new setpoint is different from the previous setpoint, this will power on the motor to track the new target.

### Set Pitch
* **ID:** 2
* **Description/Format/Information:** Identical to the Set Yaw command, ID 1, except it applies to the pitch controller and has a different ID.

### Set Relative Yaw
* **ID:** 3
* **Description:** Sets the yaw controller's setpoint relative to the _current_ position of the yaw motors.
* **Format/Additional Information:** Same as for the Set Yaw command.

### Set Relative Pitch
* **ID:** 4
* **Description/Format/Information:** Identical to the Set Relative Yaw command, ID 3, except for pitch.

### Zero Yaw
* **ID:** 5
* **Description:** **NEEDS CLARIFICATION:** Does this set the zero point for the yaw controller to the current position or the current setpoint? Does it do something else? What should it do to the yaw limits -- adjust them to compensate for the new zero, or keep them the same relative to zero?
* **Format:** Just one byte: 0x05

### Shoot Once
* **ID:** 6
* **Description:** This will fire a single dart from the Nerf gun
* **Format:** Single byte: 0x06
* **Additional Information:** This will not do anything if the NXT believes the gun to be out of ammo. If already firing continuously, this will not do anything.

### Shoot Begin
* **ID:** 7
* **Description:** This will begin continuously shooting darts from the Nerf gun.
* **Format:** Single byte: 0x07
* **Additional Information:** This will not do anything if the NXT believes the gun to be out of darts. It will automatically stop shooting when the magazine has run out.

### Shoot End
* **ID:** 8
* **Description:** This will start shooting darts from the Nerf gun
* **Format:** Single byte: 0x08
* **Additional Information:** This will terminate a Shoot Once command early, even if the dart has not been fired yet.

### Intimidate
* **ID:** 9
* **Description:** This will cause the Nerf blaster's flywheel to spin up without firing darts.
* **Format:** Single byte: 0x09
* **Additional Information:** This will override a Shoot Once or Shoot Begin command, preventing firing while still spinning up the flywheel.