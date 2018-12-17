Improved autocomplete
Intelligent factoring
Fails fast
Tree Shaking : reduce the code in production

Webpack Bundler:
Integrating Webpack with Es6 through babel in srcServer.js

import webpack from 'webpack';
import config from '../webpack.config.dev';
const compiler = webpack(config);

app.use(require('webpack-dev-middleware')(compiler, {
    noInfo: true,
    publicPath: config.output.publicPath
}));




