_Please note that image transforms is only supported for local sources, for now._

## Usage

**Named transforms**
```twig
{{ entry.body | retconTransform( 'yourNamedTransform' ) }}
```
or
```twig
{{ entry.body | retcon( 'transform', 'yourNamedTransform' ) }}
```

**Inline transforms**
```twig
{{ entry.body | retconTransform( { width : 1024, height : 768, mode : 'fit' } ) }}
```
or
```twig
{{ entry.body | retcon( 'transform', { width : 1024, height : 768, mode : 'fit' } ) }}
```

### Parameters

**@transform** Mixed  
_Handle for named transform (String), or Array containing transform properties_

### Resources

<http://buildwithcraft.com/docs/image-transforms>