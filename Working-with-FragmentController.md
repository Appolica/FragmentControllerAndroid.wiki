After you have [instantiated FragmentController](https://github.com/Appolica/FragmentControllerAndroid/wiki/Instantiating-FragmentController) you're ready to go using it.

## API
* `public PushBody.Builder pushBody()` - If you want to show a certain fragment, this is where you start from. This method returns a PushBody.Builder object that will help you with adding the fragment. Once you're done, the transaction will be committed by the FragmentController, without you bothering about it. <br>This is basically a wrapper of a single FragmentTransaction.