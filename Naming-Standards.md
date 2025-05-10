# The way objects and models etc are named!

***
Throughout this project, two naming standards will be used: Pascal Case and Camel Case. Their usage is as below:

## Pascal Case
Pascal Case, with an underscore between words is used for all Directories, Filenames, and Object/Asset names. The underscore is included to increase readibility when there are multiple elements with similar names. Examples of this in the current project include:

<ul>
<li> <b>Obituary_GAME/Assets/Scenes</b> <i>(Directory)</i> </li>
<li> <b>Menu_Scene.unity</b> <i>(Filename)</i> </li>
<li> <b>Powered_Blue_Wire</b> <i>(Asset within Unity project/scene)</i> </li>
</ul>

## Camel Case
Camel Case is to be used for naming localised functions and variables within C# Scripts. For example:

<ul>
<li> private void <b>fireCannon</b> <i>(used only within the Enemy_Ranged C# script)</i> </li>
<li> public Vector3 <b>endPos</b>; <i>(used within the different door control C# scripts, with localised position data for each object instance)</i> </li>
</ul>

The exception to the use of Camel Case is for functions and other standardised/non-localised, externally defined elements, where Pascal Case is already in use. For example:

<ul>
<li> using <b>UnityEngine.UI</b> </li>
<li> private void <b>OnTriggerEnter</b>(Collider other) </li>
</ul>

## Exceptions
In case there need to be exceptions to the above, they should only be used with appropriate definition and documentation (ie within this wiki page) so that their use can be tracked and understood by all team members.
...