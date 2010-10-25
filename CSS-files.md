Asset Compress also helps compress CSS files. CSS files included with AssetCompress will be recursively parsed for @@import()@ statements.  The contents of the imported files will be inlined into the files.  This saves HTTP requests for additional CSS files.

pre..
@import('reset.css');
@import('branding.css');

p. The above would tell Asset Compress to find @reset.css@ and @branding.css@ in the defined searchPaths and inline those files where the @@import@ statement is.  Unlike traditional CSS imports, Asset Compress doesn't require that imports be at the top of a file.