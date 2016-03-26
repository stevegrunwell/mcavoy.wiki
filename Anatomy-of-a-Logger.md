The `Logger` class is the foundation of McAvoy and provides a consistent API – regardless of *where* the data is actually being stored – to save and then later retrieve visitor search queries.

> **Note:** Version 0.1.* of McAvoy is hard-coded to use the `DatabaseLogger` Logger class, but version 0.2.0 will introduce the ability to register custom Loggers. Please follow [#17](https://github.com/stevegrunwell/mcavoy/issues/17) for details.

## Structure

All Loggers extend the abstract `Logger`, which defines the API by which McAvoy can interact with the Logger.

Throughout the codebase, `get_logger()` is called to retrieve a Logger instance, then the public methods are called on the logger object.

For example, this is the `init()` function from [the main plugin file](https://github.com/stevegrunwell/mcavoy/blob/develop/mcavoy.php), which gets the appropriate Logger and calls its `init()` method:

```php
/**
 * Initialize the plugin.
 */
function init() {
	$logger = get_logger();
	$logger->init();
}
add_action( 'init', __NAMESPACE__ . '\init' );
```

Individual Loggers can then override the `Logger::init()` method to perform any necessary initialization routines.

## Logger methods

The following is a list of class methods defined in the abstract `Logger` class. Sub-classes may introduce additional methods or properties as needed.

### *public* `activate()`

Operations to run when the plugin is activated, invoked during the [`register_activation_hook()`](https://developer.wordpress.org/reference/functions/register_activation_hook/) callback.

By default, this method is empty but is not abstract as it's not required by subclasses.

#### Arguments

*None.*

#### Return

*Void.*


### *abstract public* `delete_queries()`

Flush the saved queries.

This method is required, as it implements the logic as to how saved search queries are removed from storage.

#### Arguments

*None.*

#### Return

*Void.*


### *public* `init()`

Initialize this logger.

This method should call any internal methods necessary to prepare this logger.

By default, this method will call the internal `add_hooks()` method. It's recommended that if a logger overrides `init()` it concludes by calling `parent::init()`:

```php
public function init() {
  $this->do_something_specific_to_this_logger();

  parent::init();
}
```

#### Arguments

*None.*

#### Return

*Void.*


### *abstract public* `get_queries( [(array) $args = array()] )`

Retrieve saved search queries from storage.

#### Arguments

<dl>
<dt>(array) $args</dt>
<dd>Arguments to override the query defaults. For a full list, please see <a href="#protected-get_args-array-args--array-"><code>Logger::get_args()</code></a>.</dd>
</dl>

#### Return

`McAvoy_Query` A `McAvoy_Query` object representing the query.


### *abstract public* `save_query( (string) $term, (array) $metadata )`

Save a search query.


#### Arguments

<dl>
<dt>(string) $term</dt>
<dd>The search term.</dd>
<dt>(array) $metadata</dt>
<dd>An associative array of meta data that should be saved with the query.</dd>
</dl>

#### Return

*Void.*


### *protected* `add_hooks()`

Hook this logger into WordPress.

It's not recommended that subclasses override this method, as doing so could break forwards compatibility with McAvoy's API. Instead, simply call `add_hooks()` from within the public `init()` method.

#### Arguments

*None.*

#### Return

*Void.*


### *protected* `get_args( [(array) $args = array()] )`

Retrieve all possible parameters for displaying search terms.

The passed `$args` will go through [`wp_parse_args()`](https://developer.wordpress.org/reference/functions/wp_parse_args/) to set the defaults, so the resulting array will be guaranteed to have all valid keys defined.

#### Arguments

<dl>
<dt>(array) $args</dt>
<dd>Optional. Arguments to merge into the defaults. Default is an empty array.<dl>
<dt>(int) $limit</dt>
<dd>The maximum number of (unique) queries to return. Default is 50.</dd>
<dt>(int) $page</dt>
<dd>The page of results to return. Default is 1.</dd>
<dt>(string) $orderby</dt>
<dd>The column results should be ordered by. Default is 'created_at'.</dd>
<dt>(string) $order</dt>
<dd>Either 'asc' or 'desc'. Default is 'desc'.</dd>
</dl></dd></dl>

#### Return

(array) An array of parameters.