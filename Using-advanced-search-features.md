# Stat groups

## Stat group min/max counts

By default, as seen here:

![image](https://user-images.githubusercontent.com/104942311/168426870-2cf76ca5-95ce-45c0-8be9-e95bf30567c7.png)

it will expect to find items that have both stats.

The `Min`/`Max` values on the header (rather than on the individual stats) controls how many of the stats
we expect to find from the group.

Namely:
* `Min: 1, Max: <blank>` - would match items which have atleast one of the two stats.
* `Min: <blank>, Max: 1` - would match items that only have one of the stats, i.e - exclude items that have both stats.
* `Min: <blank>, Max: <blank>` - equivalent to `Min: 2, Max: 2` in the scenario above.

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