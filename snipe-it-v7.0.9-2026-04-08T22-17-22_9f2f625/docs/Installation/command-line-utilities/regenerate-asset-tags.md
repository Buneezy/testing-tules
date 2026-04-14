---
title: Regenerate Asset Tags
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Though this is likely not something that would be necessary in most cases, Snipe-IT provides a command-line tool that allows you to regenerate all of your asset tags.

> ❗️ Important
>
> This action is data destructive. It will permanently overwrite all of your asset tags and cannot be undone.

From the Snipe-IT project root, via command line, run:

```text
php artisan snipeit:regenerate-tags
```

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Note
      </th>

      <th>
        Type
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `--start=`
      </td>

      <td>
        Override the next auto-increment in Admin > Asset Tags with this numeric value.
      </td>

      <td>
        Numeric value
      </td>
    </tr>

    <tr>
      <td>
        ` --output=`
      </td>

      <td>
        Display output.
      </td>

      <td>
        Options are `info`, `warn`, `error`, or `all`.
      </td>
    </tr>
  </tbody>
</Table>

After the asset tags are regenerated, you'll want to update your Admin > Asset Tags next auto increment setting.

If you ONLY need to reset the zero fill on your asset tags, (for example to transition from `00035` to `000000035`) but need the asset tags otherwise unchanged, you can run the following, AFTER completing a backup of your database:

```mysql
UPDATE assets SET `asset_tag`=LPAD(`asset_tag`, 9, '0');
```

where `9` is the width of the new zero filled number.

To preview what would change without actually updating the asset\_tags, you can run:

```mysql
SELECT asset_tag,LPAD(`asset_tag`, 9, '0') from assets WHERE asset_tag != LPAD(`asset_tag`, 9, '0');
```

If you wanted to renumber all of your asset tags based off of the ID, for example, you want all of your asset tags to be 9 digits, zero-filled, but it should use the ID of the asset row in the database as the basis, you could do something like this:

```text
UPDATE assets SET asset_tag = LPAD(`id`,9,'0');
```
