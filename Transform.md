_Please note that image transforms is only supported for local sources, for now._

## Usage & examples

**Named transforms**
```twig
{{ entry.body | retconTransform( 'yourNamedTransform' ) }}
```
```twig
{{ entry.body | retcon( 'transform', 'yourNamedTransform' ) }}
```
```twig
{{ craft.retconHtml.transform( entry.body, 'yourNamedTransform' ) }}
```
```php
<?php echo craft()->retconHtml->transform( $entry->body, 'yourNamedTransform' ); ?>
```

**Inline transforms**
```twig
{{ entry.body | retconTransform( { width : 1024, height : 768, mode : 'fit' } ) }}
```
```twig
{{ entry.body | retcon( 'transform', { width : 1024, height : 768, mode : 'fit' } ) }}
```
```twig
{{ craft.retconHtml.transform( entry.body, { width : 1024, height : 768, mode : 'fit' } ) }}
```
```php
<?php echo craft()->retconHtml->transform( $entry->body, array( 'width' => 1024, 'height' => 768, 'mode' => 'fit' ) ); ?>
```

**Full example**  
Input: `<img src="/uploads/images/image.jpg" />`  
Filter: `{{ content | retconTransform( 'someTransform' ) }}`  
Output: `<img src="/uploads/images/_someTransform/image.jpg />`  

## Parameters

**@transform** Mixed  
_Handle for named transform (String), or Array containing transform properties_

## Result
The transformed is applied to all (local) images; the transformed version is stored in the same folder as the original, under a subfolder named after the transform handle or a concatenation of transform properties (unless a different base path for transforms is set in the plugin's settings).

### Resources

<http://buildwithcraft.com/docs/image-transforms>