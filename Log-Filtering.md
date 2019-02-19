Allows the user to make white-/blacklist filters for the in-game log.
Automatically calls [`enable_log_filtering`](#enable_log_filtering).

_NOTE: All filters are in the same filter mode_

## Methods
### set_log_filters
Arguments:
* filters (Object)

Removes all filters and replaces them with `filters`  
`filters` should always be in the following format:
```js
{
	'type': 'blacklist' | 'whitelist' | 'none',
	'filter_name': function(log, color) { // color is in rgb
		if (log matches filter) {
			return true;
		} else {
			return false;
		}
	}
};
```

### set_filter_type
Arguments:
* filter_type ('blacklist'|'whitelist'|'none')

Sets the filter type

### remove_log_filters
Arguments: None

Removes all filters

### add_log_filter
Arguments:
* name (String)
* filter_fn (Function)
* force (Boolean, optional)

Creates a new filter.  
`filter_fn` should return `true` if it passes your filter, or `false` if it does not.  
If a filter with the same name already exists it won't be overridden, unless `force` is set to `true`.

### remove_log_filter
Arguments:
* name (String)

Removes a filter with it's name `name`

### disable_log_filtering
Arguments: None

Sets the filter type to `'none'`

### enable_log_filtering
Arguments: None

Enables log filtering