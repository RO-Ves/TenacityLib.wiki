# TenacityOption Class
The TenacityOption class is the class which defines options, other than knowing what it has you should know that when selecting the dropdown mode the bool "Enabled" does not matter, same goes for Toggle mode where the string "SelectedDropdown" and List<string> "DropdownOptions" aren't used. Please avoid defining both when not needed:
```csharp
namespace TenacityLib
{
    public class TenacityOption
    {
        public string Name;
        public TenacityOptionType OptionType;
        public bool Enabled;
        public List<string> DropdownOptions = new List<string>();
        public string SelectedDropdown;

        public enum TenacityOptionType
        {
            Toggle,
            Dropdown
        }
    } 
}
```

First timers guide can be found [here]()