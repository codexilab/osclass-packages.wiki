## Set default package for accounts Company type

1. Go to 'Manage packages', click on 'Show filters'.

2. In User type select Company, then click on Apply filters.

![Filters of packages table](https://i.imgur.com/WbuJiv2.png)

3. Hover over the packages table, click on Set as default package link.

![Set as default package](https://i.imgur.com/nqxFUTU.png)

Now every time someone registers as a Company type account, they will automatically be assigned the default package for Company type accounts. This whole procedure also applies to User-type accounts.


***


## To assign package manually to a User

1. Go to Users section.

2. Hover over the users table, click on Assign package.

![Assing package](https://i.imgur.com/CcJCZ4D.png)

3. Select a package and click on Assign

![Select package](https://i.imgur.com/31XISeL.png)

When a package is assigned or reassigned, the used item counter returns to zero: [Used 0 / 100 Total].


***

## To assign packages massively

To assing packages massively from 'Mange users', uncomment the line 138 of main index.php file.
And the following code paste it in oc-admin/themes/modern/users/index.php since line 279:

	<?php osc_run_hook('extension_user_bulk'); ?>

![Assign packages massively](https://i.imgur.com/2y4td5S.png)