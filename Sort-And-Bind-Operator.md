## The sort problem

Sorting data for the observable cache side of Dynamic Data has always been a problematic area, and the current implementation of Sort is very expensive as it has to:

 1. Maintain an internal sorted list
 2. When changes are received, calculate index differences for new, updated, mutated and removed items.
 3. Include the index changes on the change object which forms part of the change set.
 4. Finally and this is the very worst part of it all, it transmits a copy of the internal sorted list on a specialised change set `ISortedChangeSet<TObject, TKey>`.  

Parts 1, 2 and 3 are required in order that the changes together with their indices are transmitted to enable down stream operators like `Bind` to be able apply those changes.  This alone is an expensive operation but it gets worse.  Binding is also expensive and for most scenarios there's a threshold where for a certain number of changes, it is cheaper to suspend  the `NotifyCollectionChanged` events, rebuild the observable collection and fire the `NotifyCollectionChangedAction.Reset` .  This is the reason for point 4, as in order to apply the reset Bind requires a complete set of state.  So basically every sort change results in the sorted list being cloned just in case the Bind operation requires a reset. This is an overblown, bloated and expensive solution.

Here's the offending object:

```cs
public interface ISortedChangeSet<TObject, TKey> : IChangeSet<TObject, TKey>
{
    // This is the container which contains a clone of inner state of the Sort operator.
    IKeyValueCollection<TObject, TKey> SortedItems { get; }
}
```

and additionally the change also carries any related indices.
```cs
// not the real implementation
public readonly record struct Change<TObject, TKey>(
	ChangeReason reason, 
	TKey key, 
	TObject current,
	// These are produced by Sort and only used by Bind, Virtualise and Page
	int CurrentIndex,
    int PreviousIndex);    
```
which again means the extra storage requirement on the change object when the only operators on the cache side of Dynamic Data which use these the results of Sort are `Bind`, `Virtualise` and `Page`.  So as a result of `Sort`, every single change requires more memory than it would have if sort had never existed, and for just three operators, two of which are rarely used. 

## The solution

How about we bypass Sort altogether, and instead supply the 3 sort dependent operators with a comparer - this solution is so obvious that I seriously cannot believe that I have never considered it until recently.  I think to a large degree, I have been inspired by the brilliant input  [@JakenVeina](https://github.com/JakenVeina) and [@dwcullop](https://github.com/dwcullop) has had with Dynamic Data lately. Between us we have started to imagine what the Dynamic Data 2 will look like, what is good, what is bad and how we would implement it from scratch to make if fit for the next 10 years.  

We cannot get rid of Sort overnight so I have introduced `SortAndBind` which combines the operations of `Sort` and `Bind`. This means there is no need to transmit state and subsequently the operator is much faster and has significantly less memory consumption.  It's functionality is almost identical to `Sort` followed by `Bind` but without the overheads.

```cs
// sort person by age then name.
var comparer = SortExpressionComparer<T>.Ascending(p => p.Age).ThenByAscending(p => p.Name);
var cache = new SoureCache<Person, string>();
	
// instead of this
var oldSlowWay myCache.Sort(comparer).Bind(var our myList);

// do this
var newFastWay = myCache.SortAndBind(var our myList, comparer);

// or sort and bind to an arbitary list
var myList = new List<Person>();
var newFastWay = myCache.SortAndBind(myList, comparer);
```
This should clearly be an easy transition and Sort will remain a part of Dynamic Data for the foreseeable future so these changes can be applied gradually.  The one caveat is that whereas `ObserveOn(MainThreadScheduler)` is typically applied after `Sort` and before `Bind` it should now be applied before `SortAndBind`.

The same treatment will be applied to `Virtualise` and `Page` very soon - watch this space.

I will also need to add overloads which enable the comparer to change ie. add `IObservable<IComparer<T>>` option.

## Additional Optimisations

The is an overload to additionally apply optimizations

```cs

// optionally apply any combination of the following.
var options =new SortAndBindOptions
            {
	        // Applied to ReadonlyObservableCollection only. 
	        // Can help speed up first time load if capacity is known
                InitialCapacity = 10_000,
                
                // Use binary search when the result of the comparer is a pure function.
                // This can work wonders but only is there are not inline mutations
                UseBinarySearch = true,
                
                //  When possible, should replace be used instead of remove and add.
                // Some control suites do not support replace.
                UseReplaceForUpdates = false,
			
		// The number of changes before a reset is fired.
		// Adjusting this can speed up the binding
		ResetThreshold = 30
            };

var newFastWay = myCache.SortAndBind(var our myList, comparer);
```
These should be self-explanatory.