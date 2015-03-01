This filter will remove anything but the elements matching the given selector(s).

## Usage/examples

Remove everything but img tags
```twig
{{ entry.body | retconOnly( 'img' ) }}
```

Remove everything but img and span tags
```twig
{{ entry.body | retconOnly( [ 'img', 'span' ] ) }}
```

Remove everything but elements with the classname ".foo"
```twig
{{ entry.body | retconOnly( '.foo' ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`