Utilities to generate c# code content from a template definition.

See [this](https://jacksondunstan.com/articles/3899) article for the basics.

***

`CodeUtility.GetAndReplaceTextAtFilePath`
Pass the path of a code template, and the mapping dictionary, and it will return the text with the mapping applied.
Ensure that the mapping dictionary is filled with the most encapsulating replacement text first. Eg. AAB before AB.

`CodeUtility.SaveAndWriteFileDialog`
Save dialog for writing some text content to the asset database.