## This script allows easy integration of data coming from other systems through CSV files.

It has been created for the architecture team of La Poste and they kindly accepted to share it with everyone under the MIT license:

>Permission is hereby granted, free of charge, to any person
>obtaining a copy of this software and associated documentation
>files (the "Software"), to deal in the Software without
>restriction, including without limitation the rights to use,
>copy, modify, merge, publish, distribute, sublicense, and/or sell
>copies of the Software, and to permit persons to whom the
>Software is furnished to do so, subject to the following
>conditions:
>
>The above copyright notice and this permission notice shall be
>included in all copies or substantial portions of the Software.
>
>THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
>EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
>OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
>NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
>HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
>WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
>FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
>OTHER DEALINGS IN THE SOFTWARE.

Each CSV file is described through a configuration object that you can later load and sync. Most of the mapping informations (Id, Name, Documentation, Properties...) can be expressed through the name of a column from the CSV file or through a function (which allows more advanced computation).

Each source of information (data source) has its own object which contains:
- The label describing the datasource (label)
- The path of the CSV file (csv)
- The ArchiMate concept type used when importing (targetType)
- The function which extracts "logical" id from an ArchiMate element, or null if element should be skipped (getId)
- The function which stores external id into an ArchiMate element (setId)
- The column name (or function) used to get (or compute) a unique id (id)
- The column name (or function) used to get (or compute) element's name (name)
- The column name (or function) used to get (or compute) element's documentation (documentation)
- A mapping of external attributes to elements' properties (propMapping)
- A description of external relations to map to ArchiMate relationships (relations)

Template:
````js
var xxx = {
  'label': '',
  'csv': __DIR__+'xxx.csv',
  'targetType': '',
  'targetFolder': getFolder('layer', 'folderName'),
  'getId': function(element) {
    // Do something to extract id
  },
  'setId': function(element, row) {
    // Do something to store id
  },
  'id': '', // Can also be a function
  'name': '', // Can also be a function
  'documentation': '', // Can also be a function
  'propMapping': {
    'Property_name': 'Column_name',
    'Property_name': 'Column_name'
  },
  'relations': {
    'Relation_Label': {               // can be changed, will be used in logs
      'column': '',                   // column name
      'reference': dataSourceObject,  // reference of the referenced data dource object
      'targetType': '',               // ArchiMate relationship type
                                      //  see https://github.com/archimatetool/archi-scripting-plugin/wiki/jArchi-Collection#object-selector-type
      'accessType': '',               // sets access type if targetType='access-relationship'
                                      //  see https://github.com/archimatetool/archi-scripting-plugin/wiki/jArchi-Object#accesstype
      'isReversed': true|false        // sets direction of the relationship
    },
    // You can add other relations if needed
  }
};
````

Once configured, you can load and sync elements with a simple call:
````js
loadAndSync(datasource);
loadAndSync(anotherDatasource);
````

And when elements have been synced, you can sync relationships with a simple call:
````js
syncModelRelationships(datasource);
````

The provided script is configured to load Regions, Sub-regions and Countries from the country-codes dataset. Simply download both script and dataset from this gist and try it on a new or existing model. This should provide enough information for you to start customizing it.