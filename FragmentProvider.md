# FragmentProvider
Each fragment that FragmentController works with, is represented by the FragmentProvider interface. This interface has two methods:
* `Fragment getInstance()` - Called by FragmentController, to get an instance of the fragment you want to show, when it is adding it to the FragmentTransaction.
* `String getTag()` - FragmentController wants to get the tag for your fragment, which will be used for tagging both the fragment when adding it to the FragmentManager and for tagging the back stack entry.

One way to create a FragmentProvider for your fragment is by using FragmentProviderImpl class. You can use one of its two public consturctors:
* `public FragmentProviderImpl(Class<? extends Fragment> frClass)` - Create a FragmentProvider for your fragment, by giving only its class object. The class name will be used as a tag.
* `public FragmentProviderImpl(Class<? extends Fragment> frClass, String tag)` - Create a FragmentProvider for your fragment, by giving its class object and a tag.

## Examples
### Using FragmentProviderImpl
Suppose you have a fragment, named HomeFragment, here is a way to create a FragmentProvider for it:
```java
final FragmentProvider frProvider = FragmentProviderImpl(HomeFragment.class);
```

```java
final FragmentProvider frProvider = FragmentProviderImpl(HomeFragment.class, "HomeFragmentTag");
```
### Implementing FragmentProvider interface
Another way to create a FragmentProvider would be, of course, to implement it by yourself. We're not going to show you how to implement an interface (we assume that you already know how to do that), but instead, we are going to show you a trick using enum:

```java
public enum FragmentProviders implements FragmentProvider {
    HOME(HomeFragment.class, "HomeFragment"),
    SEARCH(SearchFragment.class, "FragmentTwo");

    private Class<? extends Fragment> fragmentClass;
    private String tag;

    FragmentProviders(Class<? extends Fragment> fragmentClass, String tag) {
        this.fragmentClass = fragmentClass;
        this.tag = tag;
    }

    @Override
    public Fragment getInstance() {
        try {
            return fragmentClass.newInstance();
        } catch (InstantiationException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        }

        return null;
    }

    @Override
    public String getTag() {
        return tag;
    }
}
```

```java
FragmentProvider homeProvider = FragmentProviders.HOME;
FragmentProvider searchProvider = FragmentProviders.SEARCH;
```
