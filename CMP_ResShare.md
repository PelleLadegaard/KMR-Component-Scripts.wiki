# CMP_ResShare

This script allows players to create up to one active shared warehouse that shares resources with other team members. This  means that every shared warehouse in a team contains exactly the same resources at all times, and if a player increases/decreases the amount of wares in their shared warehouse, that action will performed as well on the shared warehouses of the other team members.

Shared warehouses are identified by always being slightly damaged, which keeps it in a state of permanently burning. This is done to have some sort of visual indicator which warehouse is a shared warehouse, and which warehouse isn't. When the warehouse is being damaged by enemies you can repair it up to the initial damage factor. Make sure to stop repairing your warehouse when it's done repairing, or it will be a constant distraction for your workers.

Shared warehouses can be built by typing `/make_shared` in the chat, and then building a warehouse. The first warehouse to finish building will then be set in a state of sharing.

## Commands

Command | Description | Parameters | Returns
--- | --- | --- | ---
make_shared | <sub>The next warehouse to be finished building will share its resources with the shared warehouses of the other team members. This command fails when the player calling it already owns a shared warehouse. You can cancel this command before a warehouse has been built by calling the `cancel_shared` command.</sub>
cancel_shared | <sub>Your order to turn your next warehouse to be finished building will be cancelled. <br/> **NOTE:** You can't turn a shared warehouse back into a regular warehouse when it has been built, so be sure to call this command in time when you change your mind.</sub>
set_iterations | <sub>Sets the amount of wares types to "sync" per tick. This can be used to either increase accuracy by raising the iteration count or performance by lowering the iteration count. <br/> The default iteration count is 5. <br/> **aIts** - The amount of ware types to sync per tick. </sub> | <sub>aIts : Integer _(1..28)_</sub>
get_iterations | <sub>Retrieves the amount of ware types synced per tick currently set.</sub> | | <sub>Integer</sub>

## Extensions

Extension | Description
--- | ---
[CMP_Notes](https://github.com/PelleLadegaard/KMR-Component-Scripts/wiki/CMP_Notes) | Displays notifications using the overlay instead of messages.