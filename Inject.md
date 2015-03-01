Inject HTML or String value into matching selectors

## Usage/examples

Inject a string into all `<p>` tags
```twig
{{ entry.body | retconInject( 'p', 'Hello world!' ) }}
```

Inject a string into all `<p>` and `<span>` tags
```twig
{{ entry.body | retconInject( [ 'p', 'span' ], 'Hello world!' ) }}
```

Inject HTML into all elements with the classname ".foo"
```twig
{{ entry.body | retconInject( '.foo', '<div class="myInjectedContainer">Hello world!</div>' ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`  

**@toInject** String  
The content you want to inject.