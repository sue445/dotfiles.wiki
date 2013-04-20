# GAErminal(GAE + terminal) [![Build Status](https://travis-ci.org/sue445/gaerminal.png)](https://travis-ci.org/sue445/gaerminal)
## Overview
run groovy script on your [Google App Engine](https://developers.google.com/appengine/) app

## Install
### 1. add jar in your classpath
```sh
cp /path/to/app
cp gaerminal.x.x.x.jar ./war/WEB-INF/lib
cp gaerminal.x.x.x.jar ./war/WEB-INF/lib
```

## Commands
### Setup
```sh
cp gradle.properties.sample gradle.properties
vi gradle.properties
gradle idea
```

### Run stand-alone
```sh
gradle gaeRun
open http://localhost:8888/gaerminal/
```
