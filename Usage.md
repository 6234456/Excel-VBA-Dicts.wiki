The Dicts-Lib consists of two separate components, spreadsheet I/O and data process.

It follows the logic of the normal workflow: 
1. Locate and read the data (I/O)
2. Process the data in the memory (data process)
3. Update the spreadsheet correspondingly (I/O)

I always make the analoge of the Excel/VBA to the similar pair of HTML/JS. The selector part "$(..)" of the jquery corresponds to the I/O ( load-Function ) and the data process follows the same path as the conventional front-end solution.

The I/O parts are responsible for interaction between the target worksheet and data collection.
Among others, you can load, unload, dump the value from/to the worksheet at ease. Also, you can export the structured data in JSON-Format, which faciliates the seamless the communication between xl and web.

Regarding data process, various of the tools are at your disposal, such as data-cleaning with the null-values. The functions to manipulate the data structure, which are common to other functional programs, are added to the arsenal. Reduce, filter, map, groupBy with Regular-Expression support enormously reduce your bootstrap codes.

The source code is commented.

Try it out!