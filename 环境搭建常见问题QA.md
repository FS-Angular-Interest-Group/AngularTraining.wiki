* Q: gyp ERR! stack Error: Can't find Python executable "python", you can set the PYTHON env variable.
gyp ERR! stack     at Object.failNoPython (C:\Users\êÀÖæ\AppData\Roaming\npm\node_modules\@angular\cli\node_modules\node-gyp\lib\configure.js:483:19)  
A: 请先按照提示安装Python和设置Python环境变量，然后再尝试一下。  

* Q:ng server --open时候提示如下错误。  
node_modules appears empty, you may need to run `npm install`  
A:由于工程需要其他lib包支持，需要通过npm进行安装，而刚刚new出来的工程没有下载相关的包，需要安装提示在  
工程目录下执行npm install， 这个会执行比较长时间，需要稍微有些耐心， 如果一直卡住或失败的话，可以考虑换taobao源和安装cnpm尝试。  

* Q:[rxjs@^5.0.1 installed at node_modules\.5.4.2@rxjs
platform unsupported webpack-dev-server@2.4.5 ? chokidar@1.7.0 ? fsevents@^1.0.0 Package require os(darwin) not compatible with your platform(win32)
[fsevents@^1.0.0] optional install error: Package require os(darwin) not compatible with your platform(win32)]  
A:   
方案一： 
cnpm rebuild node-sass  
#不放心可以重新安装下  
cnpm install   
方案二： 
npm update  
npm install   
nodejs node_modules/node-sass/scripts/install.js  
npm rebuild node-sass  