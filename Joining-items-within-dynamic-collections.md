Previous I have shown how dynamic data can combine collections using logical And, Or, Xor and Except functions (see [Composite Collections](https://github.com/RolandPheasant/DynamicData/wiki/Composite-Collections)).  More recently there have also been SQL style joins introduced which allow the combining of objects from multiple observable collection sources using SQL join semantics.

First, create 2 observable collections like this 
```
var person  = new SourceCache<Person, int>(p => p.Id);
var address = new SourceCache<Address, int>(a => a.Id);
```

These collections are made observable by calling the ```Connect()``` method

```
var personObservable =  person.Connect();
var addressObservable =  address.Connect();
```

The results of the underlying data can be combined as follows

```
var personWithAddress = personObservable.InnerJoin(addressObservable , a => a.PersonId, (personKey, person, address) =>
	            {
	                return new PersonWithAddress(person, address);
	            })
```
This examples show an InnerJoin. As data changes in Person or in Address a PersonWithAddress object will be produced when there is a matching record in both data sources.

There are also operators for FullJoin, LeftJoin and RightJoin,  all of these follow the same the rules as SQL joins.  These operators produces one-to-one data mappings. In the future there will also be variants of these operators which produce one-to-many mappings.
