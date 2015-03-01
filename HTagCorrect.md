Automatically corrects erroneous header hierarchy (e.g. if an `<h2>` tag appears after a `<h3>` tag, the former will be converted to `<h4>`.  

_**This method is coming soon**_

## Usage/examples

```twig
{{ entry.body | retconHTagCorrect }}
```