# FragmentProvider
Each fragment that FragmentController works with, is represented by the FragmentProvider interface. This interface has two methods:
* `Fragment getInstance()` - Called by FragmentController, to get an instance of the fragment you want to show, when it is adding it to the FragmentTransaction.
* `String getTag()` - FragmentController wants to get the tag for your fragment, which will be used for tagging both the fragment when adding it to the FragmentManager and for tagging the back stack entry.

One way to create a FragmentProvider for your fragment is by using FragmentProviderImpl class. You can use one of its two public consturctors:
* `public FragmentProviderImpl(Class<? extends Fragment> frClass)` - Create a FragmentProvider for your fragment, by giving only its class object. The class name will be used as a tag.
* `public FragmentProviderImpl(Class<? extends Fragment> frClass, String tag)` - Create a FragmentProvider for your fragment, by giving its class object and a tag.

### Example
Suppose you have a fragment, named HomeFragment:
```java
FragmentProvider frProvider = FragmentProviderImpl(HomeFragment.class);
```