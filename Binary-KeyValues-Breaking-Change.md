Beginning with SteamKit 1.6.4, binary KeyValues behaviour has been fixed, but this fix is a breaking change.

**If you use `KeyValue.ReadAsBinary` or `KeyValue.LoadFromFile(..., asBinary: true)`, the resulting structure has changed.** If you do not, you can likely ignore this article.

Due to a bug in the deserializer, the object structure used to have a dummy top-level `KeyValue` object, and the actual object was the sole child.

i.e. instead of:

    "ObjectName"
    {
        "Key1" "Value1"
        "Key2" "Value2"
    }

the object returned was:

    ""
    {
        "ObjectName"
        {
            "Key1" "Value1"
            "Key2" "Value2"
        }
    }

The object returned now follows the former structure, not the latter. If you were retrieving the child, through `kv.Children[0]`, `kv.Children.Single()` or similar, that code can now be removed - use the `KeyValue` object that you deserialized, not it's child.