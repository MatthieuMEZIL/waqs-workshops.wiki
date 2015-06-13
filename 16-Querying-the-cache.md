With most of the IQueryable providers such as LINQ To Entities, a query is executed any time you need a value (in a foreach, on aggregate methods, etc)  

This is transparent.  

With IAsyncQueryable, calling the server is more explicit because you have to call the Execute method we used in previous workshops.  

However, using the cache is interesting  
* for performance reasons  
* to include added entities that are not existing in the server and so that cannot be returned by a server query  
* to exclude deleted entities that are still existing in the server and so that can be returned by a server query  
* to include your local unsaved changes in your query  

So querying the cache or mixing remote and cache queries makes sense in some scenarios.  

With WAQS, is you are not using the AsAsyncQueryable method on your entity set, you are querying the cache.  

In [workshop 13](https://github.com/MatthieuMEZIL/waqs-workshops/wiki/13-ByStepQuery) you created a way to search products by name with a ByStepQuery.  

If all products containing "a" are already loaded, you can use a cache query if you add a new character on your research.  

So in this scenario, we could use  

    _context.Products.Where(p => p.FullName.Contains(fullNameSearch))

However, in this case, it would be, of course, better to do the following code (at the beginning of set of FullNameSearch in ProductsWindowViewModel) because we already have the collection  

    var previousFullNameSearch = _fullNameSearch;
    _fullNameSearch = value;
    NotifyPropertyChanged.RaisePropertyChanged(nameof(FullNameSearch));
    if (! string.IsNullOrEmpty(previousFullNameSearch) && value != null && value.StartsWith(previousFullNameSearch) && ProductsByStepQuery.IsCompleted)
    {
        for (int i = 0; i < ProductsByStepQuery.Items.Count; )
        {
            var p = ProductsByStepQuery.Items[i];
            if (! p.FullName.Contains(_fullNameSearch))
            {
                ProductsByStepQuery.Items.RemoveAt(i);
            }
            else
            {
                i++;
            }
        }
        return;
    }

As for other workshops, you can get the code [here](https://github.com/MatthieuMEZIL/waqs-workshops/tree/master/Workshop16)