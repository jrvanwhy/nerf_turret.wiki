# Miscellaneous
* **Mailboxes:** The first incoming and outgoing mailbox (0 and 0, respectively) is used for all protocol communication.
* **Program name:** The name of the program is nerf.rxe
* **Multiple commands:** Both incoming and outgoing commands may be concatenated together into a single mailbox message (for efficiency). For example, both the Set Yaw and Set Pitch commands may be sent in a single message by concatenating them.