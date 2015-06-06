## ArXiv query format

ArXiv has a nice, clearly defined format. Queries can target individual fields of the articles records, as follows:

<table>
<tbody valign="top">
  <tr>
    <td align="left">
    <strong>prefix</strong>
    </td>
    <td align="left">
    <strong>explanation</strong>
    </td>
  </tr>
  <tr>
    <td align="left">
    ti
    </td>
    <td align="left">
    Title
    </td>
  </tr>
  <tr>
    <td align="left">
    au
    </td>
    <td align="left">
    Author
    </td>
  </tr>
  <tr>
    <td align="left">
    abs
    </td>
    <td align="left">
    Abstract
    </td>
  </tr>
  <tr>
    <td align="left">
    co
    </td>
    <td align="left">
    Comment
    </td>
  </tr>
  <tr>
    <td align="left">
    jr
    </td>
    <td align="left">
    Journal Reference
    </td>
  </tr>
  <tr>
    <td align="left">
    cat
    </td>
    <td align="left">
    Subject Category
    </td>
  </tr>
  <tr>
    <td align="left">
    rn
    </td>
    <td align="left">
    Report Number
    </td>
  </tr>
  <tr>
    <td align="left">
    id
    </td>
    <td align="left">
    Id (use <tt>id_list</tt> instead)
    </td>
  </tr>
  <tr>
    <td align="left">
    all
    </td>
    <td align="left">
    All of the above
    </td>
  </tr>
</tbody>
</table>

These fields can be searched individually or combined with logical operators.

For example:

```
--query 'all:transcriptome'
--query 'au:"del maestro" AND ti:checkerboard'
```
