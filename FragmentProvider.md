# FragmentProvider
Each fragment, that FragmentController works with, is represented by the FragmentProvider interface. This interface has two methods:
* `Fragment getInstance()` - Called by FragmentController, to get an instance of the fragment you want to show, when it is adding it to the FragmentTransaction.
* `String getTag()` - FragmentController wants to get the tag for your fragment, which will be used for tagging both the fragment when adding it to the FragmentManager and for tagging the back stack entry.
