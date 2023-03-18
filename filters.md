
Asset Compress comes with several built-in filters. Filters are used to transform assets before and/or after they are concatenated together.  Filters allow you to connect pre-processors like CoffeeScript, or LessCSS, as well as add minifiers like YUICompressor, or UglifyJs into your application.  Filters are configured in the [[Configuration]] file.

#### A note about compression filters

Compression filters e.g. CssMinFilter, JsMinFilter etc. will only compress the output unless disabled. When integrating into your application, you can enable debug mode which will disable output filters. For example, if your application had an `IS_DEBUG` constant, you could extend the `Factory` and redefine the compiler method:

```php
namespace App;

use MiniAsset\AssetCompiler;
use MiniAsset\Factory as BaseFactory;

class Factory extends BaseFactory
{
    public function compiler($debug = false)
    {
        return new AssetCompiler($this->filterRegistry(), IS_DEBUG);
    }
}
```

## Built in filters

AssetCompress inherits its filter catalog from [mini-asset](https://github.com/markstory/mini-asset). See the [mini-asset filter documentation](https://github.com/markstory/mini-asset/wiki/filters#built-in-filters) for the available filters and their options.