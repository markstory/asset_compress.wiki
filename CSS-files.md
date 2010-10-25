Asset Compress also helps compress CSS files. CSS files included with AssetCompress will be recursively parsed for @import() statements.  The contents of the imported files will be inlined into the files.  This saves HTTP requests for additional CSS files.

pre..
@import('reset.css');
@import('branding.css');

p. The above would tell Asset Compress to find @reset.css@ and @branding.css@ in the defined searchPaths and inline those files where the @import statement is.  Unlike traditional CSS imports, Asset Compress doesn't require that imports be at the top of a file.


h4.  Filters

Filters can be configured in your [[ini file]] and are a set of classes implementing an interface that are applied to processed assets in the order they are declared.  Filters are great for compressing output with a tool like CSSMin.  More information on [[filters]]