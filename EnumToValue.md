`EnumToValue` and `EnumToValueDictionary` are two classes for the display and management of key-value pairs involving Enum keys.

```cs
public enum Status
{
	None = 0,
	Poison = 1,
//	Bleed = 2,
	Freeze = 3,
	Ensnare = 4,
}

[Serializable]
private class ImplementationGroup : EnumToValueDictionary<Status, StatusEffectImplementation> { }

[HideFirstEnumValue]
[SerializeField] private ImplementationGroup implementations = null;
```

![The Enum To Value Inspector UI.](http://vertx.xyz/Images/NUtilities/enumToValue.png)

Here is an example that uses all the features.

The enum is not sequential, so instead of using the light-weight `EnumToValue` class, we must use `EnumToValueDictionary`.

We don't want to display the first enum, None, in the inspector, so we apply the `HideFirstEnumValue` attribute to the field.