創建vue.config.js
```                                              vue.config.js
module.exports = {}
```

vue.config.js格式
```
module.exports = {
  configureWebpack: {
    plugins: [
      new MyAwesomeWebpackPlugin()
    ]
  },
  chainWebpack: config => {
	
  }
}
```

配置別名alias
```                                              vue.config.js
const path = require('path');
function resolve (dir) {
    return path.join(__dirname, dir)
}
module.exports = {
    lintOnSave: true,
    chainWebpack: (config)=>{
        config.resolve.alias
            .set('@$', resolve('src'))
            .set('assets',resolve('src/assets'))
            .set('components',resolve('src/components'))
            .set('layout',resolve('src/layout'))
            .set('base',resolve('src/base'))
            .set('static',resolve('src/static'))
    }
}
```

使用compiler-included build
```                                              vue.config.js
configureWebpack: {
    resolve: {
      alias: {
	'vue$': 'vue/dist/vue.esm.js' 
      }
  }
},
```

vue.conf.js常用模板
```                                              vue.config.js
const path = require('path');
function resolve (dir) {
    return path.join(__dirname, dir)
}

module.exports = {
	configureWebpack: {
    resolve: {
      alias: {
	'vue$': 'vue/dist/vue.esm.js' // 'vue/dist/vue.common.js' for webpack 1
    }
  }
},
  chainWebpack: (config)=>{
    config.resolve.alias
      .set('@', resolve('src'))
      .set('assets',resolve('src/assets'))
      .set('components',resolve('src/components'))
      .set('layout',resolve('src/layout'))
      .set('base',resolve('src/base'))
      .set('static',resolve('src/static'))
   }
}
```