Asset List is a Scriptable Object and Editor Window that you can author via _Window/Vertx/Asset List_. 
It displays a formatted list of a type of asset in your project.

![Asset List window and inspector](http://vertx.xyz/Images/NUtilities/assetList.png)

### Authoring

#### Properties
Asset List uses [SerializedProperty](https://docs.unity3d.com/ScriptReference/SerializedProperty.html), and so only supports content that is serialised in Unity.  
Properties are not currently checked for height compatibility, so it is up to you to choose appropriately, and override the Display enum where appropriate.

#### Properties In Arrays
Arrays are handled as a special case, to display an element inside of them you must choose the array element itself. Nested arrays are not supported.  
There a couple of methods to filter which element data you wish to display:

**First** - The first element of the array is picked, and the _Drawing Property_ is displayed if possible.

**By Key** - Elements are iterated until the Key property matches against the query. The query is performed via Regex. The first element who's key property matches the query has the _Drawing Property_ displayed if possible.  
Eg. When drawing a material's Main texture you would choose the `m_SavedProperties.m_TexEnvs` array, set the Array Indexing to **By Key**, the Key to `first`, the Query to something like `\b(_BaseMap|_MainTex)\b`, and the Array Property Path to `second.m_Texture`

**By Index** - A specific element of the array is picked, and the _Drawing Property_ is displayed if possible.