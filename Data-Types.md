In TPL-FW you can use the following Data Types for options (for examples about the usage, please check the "demo" folder of the framework):

## Boolean

* Possible values: **true, false**
* Default value (if not specified): **false**
* Presentation in WP-Admin: **checkbox**
* Return value of `tpl_get_option()`: **(boolean) true or false**
* Return value of `tpl_get_value()`: **"True" or "False"**

## Color

* Possible values: **#nnnnnn** (# + 6 hexadecimal digits that build up an RGB code, e.g. #47bf84)
* Default value (if not specified): **#000000**
* Presentation in WP-Admin: **color picker**
* Return value of `tpl_get_option()`: **#nnnnnn**
* Return value of `tpl_get_value()`: **#nnnnnn**

## Combined

* Possible values: **Specified by option parts**
* Default value (if not specified): **[ 0 => '' ]**
* Presentation in WP-Admin: **set of different other option types (parts) specified by the "parts" parameter**
* Return value of `tpl_get_option()`: **Array of part raw values**
* Return value of `tpl_get_value()`: **Array of part values**
* Return value of `tpl_value()`: **UL/LI list of part values**

### Special option parameters used by Combined type

* **(array of arrays) parts:** Array of different single type options

```php
// Example: registering a combined field
TPL_FW()->register_option( [
	"name"			=> 'event_start',
	"title"			=> __( 'Event Start', 'tpl-fw' ),
	"section"		=> 'some_section',
	"type"			=> 'combined',
	"parts"			=> [
		[
			"name"			=> 'date',
			"title"			=> __( 'Date', 'tpl-fw' ),
			"type"			=> 'date',
		],
		[
			"name"			=> 'hour',
			"title"			=> __( 'Hour', 'tpl-fw' ),
			"type"			=> 'number',
			"placeholder"	=> '0',
			"min"			=> 0,
			"max"			=> 23,
		],
		[
			"name"			=> 'minutes',
			"title"			=> __( 'Minutes', 'tpl-fw' ),
			"type"			=> 'number',
			"placeholder"	=> '0',
			"min"			=> 0,
			"max"			=> 59,
		],
	],
] );
```