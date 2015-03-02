Convert/change tag types/names, e.g. p => span.

## Usage/examples

Convert all `<p>` tags to `<span>`
```twig
{{ entry.body | retconChange( 'p', 'span' ) }}
```

Convert all `<div>` and `<span>` tags to `<p>`
```twig
{{ entry.body | retconChange( [ 'div', 'span' ], 'p' ) }}
```

Change all elements with the classname ".foo" to `<div>`
```twig
{{ entry.body | retconChange( '.foo', 'div' ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`  

**@toTag** String  
The tag type you want to convert to  
Examples: `"p"` `"div"` `"span"`