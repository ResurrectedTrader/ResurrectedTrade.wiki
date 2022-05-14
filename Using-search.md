# General rule of thumb

All of the different search filters are logical `AND` operations, so for example `Quality` and `Ethereal` both independent filters 
that both need to be satisfied for the item to match them.

This means there is no way to search for `Magic OR Ethereal` items. These would have to be conducted as separate searches.

The exception to the rule is filters that allow selecting multiple values, for example `Item Tier` allows selecting multiple values.
The different values within the same filter are logical `OR`s, which means that if you were to select `Exceptional` and `Elite` options, as well as `Ethereal`, the search would look for `(Exceptional OR Elite) AND Ethereal` items.

# Sorting

In the search results, you can sort items by some given stat by clicking on it, or clicking on items price, or listing age.

# Break-down view

You can hold down Ctrl key down while hover over items descriptions to see a breakdown of the items stats, and where they come from:

![image](https://user-images.githubusercontent.com/104942311/168430127-0390d787-4474-42c5-8d5c-166d7078af34.png)



# Value range filters

Default value for a range includes all values, so `Min: <blank>, Max: <blank>` actually means `Min: -Infinity, Max: +Infinity`

Ranges for singular values, for example `Strength required` simply expect the value to fall within the given range, 
so `Min: <blank>, Max 154` would expect the `Strength required` value to fall between `[-Infinity, 154]` (inclusive at both ends).

Values that have a range (for example `+10-20 Minimum damage`), would expect the lower bound to be above the minimum, and upper bound to be below the maximum.

For example `Min: 5, Max: 40` value filter for range `+10-20 Minimum damage` translates to `5 <= 10 AND 20 <= 40`

This applies to to ALL ranges, except for stat group min/max counts that are explained below.

# Hybrid stats

## Filtering

Note some stats are hybrid, for example `All Resistances +#` is actually 4 different stats, one for each resistance type, but all with the same value, hence the display gets grouped into `All Resistances +#`.

When searching for `All Resistances +#`, it looks for items where the value of all individual resistances are equal.

Namely an item like this:

![image](https://user-images.githubusercontent.com/104942311/168429297-6908c1f0-99d7-408d-9bfd-0efd9a8a8f7d.png)

Which in theory is `All Resistances +10` and `Fire Resist +17%`, would not pass `All Resistances +X` filter, as the stat values for each resistance are not equal.

You would search for these sort of items by filtering by each individual resistance separately:

![image](https://user-images.githubusercontent.com/104942311/168429495-b7aa49fb-ed12-4b73-b227-93c7d6a403aa.png)

## Sorting

When sorting by these hybrid stats, the sort only applies to one of the stats in the hybrid stat, so sorting by `All Resistances +#` will most likely filter by `Lightning Resist +#%`, so depending on your other filters, you might see unexpected results.

For example if I search for:

![image](https://user-images.githubusercontent.com/104942311/168429231-6cb9320d-349f-4a4c-84a1-138c2462344a.png)

and sort by `All Resistances +#`, I would see the following sort order:

![image](https://user-images.githubusercontent.com/104942311/168429598-000d4d95-b01d-4703-9a44-5fa0b4f39440.png)

Where the middle item does not have `All Resistances +#`, but has the same stat as the hybrid stat consists of.

# Stat groups

Stat groups are also `AND`ed between them.

## Stat group min/max counts

By default, as seen here:

![image](https://user-images.githubusercontent.com/104942311/168426870-2cf76ca5-95ce-45c0-8be9-e95bf30567c7.png)

it will expect to find items that have both stats.

The `Min`/`Max` values on the header (rather than on the individual stats) controls how many of the stats
we expect to find from the group, which effectively means that all stats are logical `AND`s.

Namely:
* `Min: 1, Max: <blank>` - would match items which have atleast one of the two stats.
* `Min: <blank>, Max: 1` - would match items that only have one of the stats, i.e - exclude items that have both stats.
* `Min: <blank>, Max: <blank>` - equivalent to `Min: 2, Max: 2` in the scenario above. Note that this is different behaviour to value range filters, and only applies to counts for the stat group.

## Stat group negation

![image](https://user-images.githubusercontent.com/104942311/168426990-70f74052-efc4-44d5-bb6b-9dcc28b9fb3c.png)

Similar logic applies for negation, namely the condition of the group is inverted.

So in the scenario above, it would exclude items that have ALL of the stats in the group. 

You can also set `Min: 1` which would exclude items that have ANY of the stats, or `Min: 2` which would exclude items that have any 2 of the stats declared in the group.

## Combining it all together

![image](https://user-images.githubusercontent.com/104942311/168427196-acf6a6e5-877c-43ff-909f-3ccee9e0eae2.png)


In this scenario we'd try to find items that have:

* Either of `2+ Cold sKills` or `2+ Sorceress Skills`
* Two of `10+ FCR`/`10+ All res`/`Any Faster Run/Walk`
* Does not have `+ to Mana`

All of the stat groups are logical `AND` operations.