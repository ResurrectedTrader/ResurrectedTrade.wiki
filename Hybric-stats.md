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
