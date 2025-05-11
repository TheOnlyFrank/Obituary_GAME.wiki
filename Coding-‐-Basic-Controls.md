<p>Obituary can be played with keyboard/mouse or gamepad controls, implemented using Unity's New Input System.</p>

<p>This allows for each control key to be triggered within scripts through the use of a single naming designation and check function, rather than having to code multiple functions or if/then/else statements for each input method. Some examples of these key bindings can be found in the below table:</p>

<table>
  <tr>
    <th>In-game action</th>
    <th>Keyboard/Mouse Input</th>
    <th>Gamepad Input</th>
  </tr>
  <tr>
    <td>Aim/Facing</td>
    <td>Mouse Position</td>
    <td>Right Thumbstick</td>
  </tr>
  <tr>
    <td>Directional Movement</td>
    <td>WASD Keys</td>
    <td>Left Thumbstick</td>
  </tr>
  <tr>
    <td>Primary Weapon Attack</td>
    <td>Left Mouse Button</td>
    <td>Right Trigger</td>
  </tr>
  <tr>
    <td>Interact</td>
    <td>E Key</td>
    <td>Button (West)</td>
  </tr>
  <tr>
    <td>Flashlight</td>
    <td>Q Key</td>
    <td>Right Thumbstick (Press)</td>
  </tr>
</table>

From here it is simply a matter of checking if the relevant action type has been triggered, such as in the following example of turning on a Flashlight effect:

### if (playerInput.actions["Flashlight"].WasPressedThisFrame())

In this case, Unity's New Input System does the hard work of listening out for the input method and cross referencing with the different associated actions, rather than requiring extensive and separate checks written in C# to check for each possible input type.

...