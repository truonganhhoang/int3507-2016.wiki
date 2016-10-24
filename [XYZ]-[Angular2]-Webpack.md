# Mục lục 
[Webpack là gì?](#whatiswebpack)  
* [Entries và Outputs](#inout) 
* [Multiple bundlers](#multi)
* [Loaders](#loaders)
* [Plugins](#plugins)

[Cấu hình Webpack](#config)  
* [Cấu hình chung] (#common)
* [Cấu hình môi trường phát triển] (#develop)
* [Cấu hình môi trường sản phẩm] (#production)
* [Cấu hình môi trường kiểm thử] (#test)

[Demo](#demo)  

<a name="whatiswebpack"/>
# Webpack là gì ?
![webpack](https://webpack.github.io/assets/what-is-webpack.png)
- Webpack là một bộ công cụ đóng gói module mạnh mẽ (module bundler).
 _(Một gói (bundler)  là một tệp tin JavaScript kết hợp từ nhiều thành phần (javascript, css, html...) có liên quan tới nhau, được đưa tới client trong một response từ một request tới server.)_
- Webpack thông qua mã nguồn của ứng dụng, tìm những câu lệnh import, xây dựng một biểu đồ phụ thuộc và tạo ra một (hoặc nhiều) gói. Với plugin "loadeds" Webpack có thể tiền xử lý và tối giản hóa các tệp tin non-JavaScript (không phải tệp tin JavaScript) như các tệp tin TypeScript, SASS và LESS.

<a name="inout"/>
## Entries và Outputs
Ta đưa vào Webpack một hoặc nhiều entry file (tệp tin đầu vào) và để chương trình tìm kiếm và kết hợp các mối quan hệ phụ thuộc giữa các entry. Trong ví dụ chúng ta bắt đầu từ root file của ứng dụng src/app.ts: <br>
**webpack.config.js (single entry)**
```
entry: {
  app: 'src/app.ts'
}
```
Webpack kiểm tra file, duyệt đệ quy các câu lệnh import <br>
**src/app.ts**
```
import { Component } from '@angular/core';

@Component({
  ...
})
export class AppComponent {}
 ```
Như ví dụ ta đã import @angular/core nên Webpack sẽ thêm câu lệnh này vào danh sách phụ thuộc để (có thể) include vào gói. Webpack mở @angular/core và duyệt theo các câu lệnh import đến khi xây dựng xong biểu đồ phụ thuộc từ app.ts
Sau đó nó sẽ xuất thành file đóng gói app.js như đúng trong cấu hình <br>
**webpack.config.js (single output)**
```
output: {
  filename: 'app.js'
}
```
Tệp tin đóng gói app.js là một tệp tin JavaScript chứa mã nguồn ứng dụng và các phụ thuộc quan hệ với nó. Chúng ta sẽ tải file js này sau bằng thẻ `<script>` trong file index.html

<a name="multi"/>
## MULTIPLE BUNDLES
Đôi khi chúng ta không muốn đóng gói cả một ứng dụng lớn. Chúng ta có thể phân chia mã nguồn cùng với các module thư viện hoạt động tương đối ổn định. Ta thay đổi cấu hình với 2 entry app.ts và vendor.ts: <br>
**webpack.config.js (two entries)**
```
entry: {
  app: 'src/app.ts',
  vendor: 'src/vendor.ts'
},

output: {
  filename: '[name].js'
}
```
 
Webpack cấu trúc hai biểu đồ phụ thuộc riêng biệt và tạo ra hai file đóng gói app.js chỉ chứa mã nguồn và vendor.js với tất cả các module phụ thuộc (thư viện).

![multi bundler](http://survivejs.com/webpack/images/bundle_01.png)

Phần [name] trong file ouput là một Webpack Placeholder có thể thay thế cho tên entry: lần lượt là app và vendor. Ta cần cài plugin để phần đặt tên file này hoạt động (sẽ giới thiệu trong phần sau).<br>
**src/vendor.ts**
 ```
 // Angular
import '@angular/platform-browser';
import '@angular/platform-browser-dynamic';
import '@angular/core';
import '@angular/common';
import '@angular/http';
import '@angular/router';

// RxJS
import 'rxjs';

// Other vendors for example jQuery, Lodash or Bootstrap
// You can import js, ts, css, sass, ...
 ```
<a name="loaders"/>
## Loaders
- Webpack có thể đóng gói bất cứ kiểu file nào: JavaScript, TypeScript, CSS, SASS, LESS, images, html, fonts
- Bản thân Webpack không hiểu được phải làm gì với file non-JavaScript nên ta cần dạy nó cách xử lý các loại file này thành JavaScript với loaders. Dưới đây là cấu hình loaders dành cho TypeScript và CSS:<br>
 **webpack.config.js (two entries)**
```
loaders: [
  {
    test: /\.ts$/
    loaders: 'ts'
  },
  {
    test: /\.css$/
    loaders: 'style!css'
  }
]
```
Khi Webpack gặp câu lệnh import như sau …
```
import { AppComponent } from './app.component.ts';
import 'uiframework/dist/uiframework.css';
```
 Nó sẽ áp dụng mẫu biểu thức chính quy test. Khi tên file trùng với mẫu biểu thức chính quy, Webpack sẽ xử lý file đó cùng với loader đi kèm. 
- File được import đầu tiên khớp với mẫu .ts nên Wepack sẽ xử lý nó với ts (typescript) loader. File import thứ hai không khớp nên bị bỏ qua.
- File import thứ hai khớp với mẫu .css thứ hai cùng với hai loader được móc nối với nhau bởi kí tự (!). Webpack sẽ áp dụng hai loader này từ phải qua trái, đầu tiên là css loader và tiếp theo là style loader

<a name="plugins"/>
## Plugins
Webpack có pipeline (bộ lọc) tích hợp sẵn với các giai đoạn được định nghĩa rõ ràng. Ta có thể bắt gặp pipeline với plugin như uglify (tối giản hóa tệp tin, loại bỏ dấu cách, các kí tự thừa..)
  ```
  plugins: [
  new webpack.optimize.UglifyJsPlugin()
]
  ```
<a name="config"/>
# Cấu hình Webpack
Xem tại [https://angular.io/docs/ts/latest/guide/webpack.html#!#configure-webpack](https://angular.io/docs/ts/latest/guide/webpack.html#!#configure-webpack)

<a name="common"/>
## Cấu hình chung 
Cấu hình chung trong file webpack.common.js.
Webpack là một công cụ NodeJS-based do đó cấu hình của nó là một file JavaScript bắt đầu bằng câu lệnh require
File cấu hình xuất ra một vài đối tượng, bắt đầu từ những entry<br>
**config/webpack.common.js**
```
var webpack = require('webpack');
var HtmlWebpackPlugin = require('html-webpack-plugin');
var ExtractTextPlugin = require('extract-text-webpack-plugin');
var helpers = require('./helpers');

module.exports = {
  entry: {
    'polyfills': './src/polyfills.ts',
    'vendor': './src/vendor.ts',
    'app': './src/main.ts'
  },

  resolve: {
    extensions: ['', '.js', '.ts']
  },

  module: {
    loaders: [
      {
        test: /\.ts$/,
        loaders: ['awesome-typescript-loader', 'angular2-template-loader']
      },
      {
        test: /\.html$/,
        loader: 'html'
      },
      {
        test: /\.(png|jpe?g|gif|svg|woff|woff2|ttf|eot|ico)$/,
        loader: 'file?name=assets/[name].[hash].[ext]'
      },
      {
        test: /\.css$/,
        exclude: helpers.root('src', 'app'),
        loader: ExtractTextPlugin.extract('style', 'css?sourceMap')
      },
      {
        test: /\.css$/,
        include: helpers.root('src', 'app'),
        loader: 'raw'
      }
    ]
  },

  plugins: [
    new webpack.optimize.CommonsChunkPlugin({
      name: ['app', 'vendor', 'polyfills']
    }),

    new HtmlWebpackPlugin({
      template: 'src/index.html'
    })
  ]
};

```
Ta chia ứng dụng  hành 3 gói:
- Polyfill: Đây là thuật ngữ dùng để chỉ các đoạn code được dùng để cung cấp một chức năng (hoặc công nghệ) của các trình duyệt hiện đại cho các trình duyệt cũ. Thông qua đó, các trang web sử dụng các công nghệ mới (như HTML5) có thể chạy ổn định trên các trình duyệt cũ chưa hỗ trợ.
- Vendor: các tệp tin vendor ta cần: Angular, lodash, bootstrap.css
- App: phần code ứng dụng

Nhưng hầu hết các câu lệnh import thường không có phần mở rộng của file. Do đó ta sẽ hướng dẫn Webpack phân giải các module file cần thiết bằng cách tìm ra được file khớp với
-	Một phần mở rộng rõ ràng (đại diện bởi một chuỗi trống '')
-	Hoặc phần mở rộng .js (cho các tệp JS thông thường và TypeScript đc biên dịch trước)
-	Hoặc phần mở rộng .ts

**config/webpack.common.js**
```
resolve: {
  extensions: ['', '.js', '.ts']
},
```

Sau đó ta xác định loader<br>
**config/webpack.common.js**
```
module: {
  loaders: [
    {
      test: /\.ts$/,
      loaders: ['awesome-typescript-loader', 'angular2-template-loader']
    },
    {
      test: /\.html$/,
      loader: 'html'
    },
    {
      test: /\.(png|jpe?g|gif|svg|woff|woff2|ttf|eot|ico)$/,
      loader: 'file?name=assets/[name].[hash].[ext]'
    },
    {
      test: /\.css$/,
      exclude: helpers.root('src', 'app'),
      loader: ExtractTextPlugin.extract('style', 'css?sourceMap')
    },
    {
      test: /\.css$/,
      include: helpers.root('src', 'app'),
      loader: 'raw'
    }
  ]
},
```
-	Ts – một loader biên dịch Typescript code thành ES5
-	angular2-template-loader  - load teamplate và stype của angular components
-	html – danh cho component teamplate
-	image/fonts – hình ảnh và font chữ cũng được đóng gói cùng
-	css – mẫu khớp với hầu hết các style ứng dụng, mẫu thứ hai xử lý các style nằm trong thuộc tính styleUrls metadata của component

Cuối cùng ta thêm vào 2 plugin:
**config/webpack.common.js**
```
plugins: [
  new webpack.optimize.CommonsChunkPlugin({
    name: ['app', 'vendor', 'polyfills']
  }),

  new HtmlWebpackPlugin({
    template: 'src/index.html'
  })
]
```
### COMMONSCHUNKPLUGIN
Plugin này giúp đóng gói app.js chỉ chứa mã nguồn ứng dụng và vendor.js chỉ chứa phần thư viện.
Phần mã nguồn ứng dụng imports mã nguồn thư viện. Webpack không đủ thông minh để phân loại chúng nên ta cần sử dụng plugin này.
### HTMLWEBPACKPLUGIN
Wepack tạo ra rất nhiều tệp tin js và css. Ta có thể tự thêm vào tệp tin index.html thủ công. Nhưng điều này gây ra nhiều phiền toái và có thể có lỗi. Webpack tự động thêm vào thẻ script và link thông qua plugin HtmlWebpackPlugin.
## Cấu hình hệ môi trường đặc thù
Tệp tin cấu hình wepack.commom.js đã thưc hiện hầu hết công việc. Ta tạo ra một tệp tin cấu hình riêng biệt dựa trên webpack.common bằng cách gọi đến các môi trường cụ thể

<a name="develop"/>
## Cấu hình môi trường phát triển webpack.dev.js
**config/webpack.dev.js**
```
var webpackMerge = require('webpack-merge');
var ExtractTextPlugin = require('extract-text-webpack-plugin');
var commonConfig = require('./webpack.common.js');
var helpers = require('./helpers');

module.exports = webpackMerge(commonConfig, {
  devtool: 'cheap-module-eval-source-map',

  output: {
    path: helpers.root('dist'),
    publicPath: 'http://localhost:8080/',
    filename: '[name].js',
    chunkFilename: '[id].chunk.js'
  },

  plugins: [
    new ExtractTextPlugin('[name].css')
  ],

  devServer: {
    historyApiFallback: true,
    stats: 'minimal'
  }
});
```

<a name="production"/>
## Cấu hình môi trường sản phẩm
**config/webpack.prod.js**
```
var webpack = require('webpack');
var webpackMerge = require('webpack-merge');
var ExtractTextPlugin = require('extract-text-webpack-plugin');
var commonConfig = require('./webpack.common.js');
var helpers = require('./helpers');

const ENV = process.env.NODE_ENV = process.env.ENV = 'production';

module.exports = webpackMerge(commonConfig, {
  devtool: 'source-map',

  output: {
    path: helpers.root('dist'),
    publicPath: '/',
    filename: '[name].[hash].js',
    chunkFilename: '[id].[hash].chunk.js'
  },

  htmlLoader: {
    minimize: false // workaround for ng2
  },

  plugins: [
    new webpack.NoErrorsPlugin(),
    new webpack.optimize.DedupePlugin(),
    new webpack.optimize.UglifyJsPlugin({ // https://github.com/angular/angular/issues/10618
      mangle: {
        keep_fnames: true
      }
    }),
    new ExtractTextPlugin('[name].[hash].css'),
    new webpack.DefinePlugin({
      'process.env': {
        'ENV': JSON.stringify(ENV)
      }
    })
  ]
});
```
Ta mong muốn triển khai ứng dụng trong môi trường sản phẩm thật. Các tệp tin đóng gói sẽ được xuất ra thư mục dist. Có thêm một vài plugin như sau:
-	NoErrorsPlugin: dừng bản built nếu có xảy ra lỗi
-	DedupePlugin: phát hiện và loại bỏ các file giống nhau
-	UglifyJsPlugin: tối giản hóa các gói
-	ExtractTextPlugin: trích xuất các file css nhúng như các file bên ngoài
-	DefinePlugin: xử dụng để xác định biến môi trường trong ứng dụng
Cuối cùng chạy 
```
npm run build
```
<a name="test"/>
## Cấu hình môi trường kiểm thử
**config/webpack.test.js**
```
var helpers = require('./helpers');

module.exports = {
  devtool: 'inline-source-map',

  resolve: {
    extensions: ['', '.ts', '.js']
  },

  module: {
    loaders: [
      {
        test: /\.ts$/,
        loaders: ['awesome-typescript-loader', 'angular2-template-loader']
      },
      {
        test: /\.html$/,
        loader: 'html'

      },
      {
        test: /\.(png|jpe?g|gif|svg|woff|woff2|ttf|eot|ico)$/,
        loader: 'null'
      },
      {
        test: /\.css$/,
        exclude: helpers.root('src', 'app'),
        loader: 'null'
      },
      {
        test: /\.css$/,
        include: helpers.root('src', 'app'),
        loader: 'raw'
      }
    ]
  }
}
```
<a name="demo"/>
# Demo
* Slide: [tại đây](https://drive.google.com/file/d/0B6E5FToRUMKrZWItbnV1a3dHWms/view?usp=sharing)