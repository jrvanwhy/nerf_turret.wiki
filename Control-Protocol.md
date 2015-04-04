# Miscellaneous
* **Mailboxes:** The first incoming and outgoing mailbox (0 and 0, respectively) is used for all protocol communication.
* **Program name:** The name of the program is nerf.rxe
* **Multiple commands:** Both incoming and outgoing commands may be concatenated together into a single mailbox message (for efficiency). For example, both the Set Yaw and Set Pitch commands may be sent in a single message by concatenating them.

# Host -> NXT Commands

### Set Yaw
* **ID:** 1
* **Description:** Sets the position target for the yaw controller.
* **Format:** 3 byte message: "0x01 LSB MSB". The position is a two's-complement 16 bit integer (with a little endian byte order).
* **Additional Information:** If the new setpoint is different from the previous setpoint, this will power on the motor to track to the new target.

### Set Pitch
* **ID:** 2
* **Description/Format/Information:** See the Set Yaw command, ID 1, above.