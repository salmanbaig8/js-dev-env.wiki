 entry: [
    path.resolve(__dirname, 'src/index') //entry point 
  ],

Entry path resolver -> index.js

 loaders: [
      {test: /\.js$/, exclude: /node_modules/, loaders: ['babel']},
      {test: /\.css$/, loaders: ['style','css']}

Debugging:
  devtool: 'inline-source-map',
