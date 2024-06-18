### Description
GamePrefs are the visual alternative to Unity's [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).
GamePrefs and their values are serialized to the editor, allowing the user to view and edit saved data within the inspector.

However, to allow GamePrefs to write to disk and to be editable in the editor, two separate types of GamePref instances are internally maintained.

_**Local GamePrefs**_
<br/>
Local GamePrefs are locally stored and retrieved from a asset file within the project folder.
Saved data in local GamePrefs are essentially read-only when in runtime.
<br/>
Use the GamePrefWindow to create and change the default values tied to local GamePrefs.

_**Persistent GamePrefs**_
<br/>
Persistent GamePrefs are created only at runtime and are written to the storage location specified by Application.[persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).
<br/>
Use the GamePrefWindow to change runtime values tied to persistent GamePrefs.

_**Combined GamePrefs**_
<br/>
WIP

***

<br/>

### Properties

Identifier
> A constant string value used internally to reference a GamePref's instance.

***

<br/>

### Public Methods

GetValue()
> Returns the value cached under the GamePref's identifier.

SetValue()
> Writes the value to cache using the GamePref's identifier.

***

<br/>

### Static Methods

GetValue()
> Return a value corresponding to a key, returns a default value if it doesn't exist.

SetValue()
> Store data stored using a retrievable key.

HasData()
> Returns true if the given key has persistent data, otherwise returns false.

DeleteAll()
> Removes all persistent GamePrefs from disk space. **Note:** This reverts all combined GamePrefs back to local.

Delete()
> Removes the persistent GamePref from disk space with a given key. **Note:** If the GamePref was combined, it will revert back to local.

Save()
> Writes all modified data to disk. **Note:** Save() is invoked by Application.quitting.

Load() 
> Loads persistent data from disk space.