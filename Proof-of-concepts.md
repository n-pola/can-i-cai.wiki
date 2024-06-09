# Parse data from local files ✅

<table>
  <tr>
    <th colspan="2">Parse data from local files</th>
  </tr>
  <tr>
    <th valign="top">Description</th>
    <td>Parse required data from (structured) local files to a proper queryable Database which the backend consumes.</td>
  </tr>
  <tr>
    <th valign="top">Ressources</th>
    <td>
      <ol>
      </ol>
    </td>
  </tr>
  <tr>
    <th valign="top">Success Description</th>
    <td>We are able to parse components with their respective categories and manufacturers from structured local files (wether markdown, json, csv etc. needs to be determined) to an actual database.</td>
  </tr>
  <tr>
    <th valign="top">Failure Description</th>
    <td>We can't properly fill the desired Database from our datastructure</td>
  </tr>
  <tr>
    <th valign="top">Fallbacks/Alternatives</th>
    <td>
      <ol>
        <li>Define desired data in a static JSON file that gets served and consumed.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th valign="top">Dependencies</th>
    <td>
      <ol>
        <li>Definition of desired datastructures</li>
      </ol>
    </td>
  </tr>
</table>

# External Elements in SVG ✅
<table>
  <tr>
    <th colspan="2">External Elements in SVG</th>
  </tr>
  <tr>
    <th valign="top">Description</th>
    <td>Check if we are able to create workflow items as foreign Objets in an SVG plane to be able to zoom/pan it. </td>
  </tr>
  <tr>
    <th valign="top">Ressources</th>
    <td>
      <ol>
        <li>https://developer.mozilla.org/en-US/docs/Web/SVG/Element/foreignObject</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th valign="top">Success Description</th>
    <td>We can create our workflow components as divs with floats and css an so forth in a SVG in the webapp</td>
  </tr>
  <tr>
    <th valign="top">Failure Description</th>
    <td>It is not possible to create the workflow components as foreign items in SVG</td>
  </tr>
  <tr>
    <th valign="top">Fallbacks/Alternatives</th>
    <td>
      <ol>
        <li>Ditch the zoom/pan requirements and create editor with "vanilla" html semantics</li>
        <li>Try to create the workflow components with native SVG elements</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th valign="top">Dependencies</th>
    <td>
      <ol>
        <li>Lokale Entwicklungsumgebung einrichten</li>
      </ol>
    </td>
  </tr>
</table>
