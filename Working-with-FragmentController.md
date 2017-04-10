After you have [instantiated FragmentController](https://github.com/Appolica/FragmentControllerAndroid/wiki/Instantiating-FragmentController) you're ready to go using it.

## API
* `PushBody.Builder pushBody()` - If you want to show a certain fragment, this is where you start from. This method returns a PushBody.Builder object that will help you with adding the fragment. Once you're done, the transaction will be committed by the FragmentController, without you bothering about it. <br>This is basically a wrapper of a single FragmentTransaction.
* `void push(PushBody body)` - If you have built a PushBody object but haven't pushed it yet, this is how you can do that. This method will commit the transaction wrapped in the body.
* `void popAsync(boolean withAnimation)` - Pop a single entry from the child {@link FragmentManager}'s back stack. If there is only the root fragment in the back stack, it will be considered as there is nothing to pop.
* `boolean pop(boolean withAnimation)` - Same as FragmentController#popAsync(boolean) but performs the operation immediately, so there is no need of calling FragmentManager#executePendingTransactions() afterwards. Returns true if something was popped at all, false otherwise.
* `void popToAsync(FragmentProvider provider, boolean inclusive, boolean withAnimation)` - 
* `boolean popTo(FragmentProvider provider, boolean inclusive, boolean withAnimation)` - 