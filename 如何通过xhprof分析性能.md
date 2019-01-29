* 使用方法
  ```
  xhprof_enable();
  /**
  ...
  要检查的php代码
  ...
  **/
  $xhprof_data = xhprof_disable();

  // 引入xhprof_lib
  include_once "/usr/local/php/lib/php/xhprof_lib/utils/xhprof_lib.php";
  include_once "/usr/local/php/lib/php/xhprof_lib/utils/xhprof_runs.php";

  $instance = new XHProfRuns_Default();
  $run_id = $instance->save_run($xhprof_data, "xhprof");
  //此处ip地址及端口根据自身进行更改
  echo 'http://192.168.31.135:8080/xhprof_html/index.php?run=' . $runId . '&source=xhprof';
  ```

  为了不用每次都要手动加入以上代码

* 更优雅的方式如下

  在/usr/local/php/lib/php/xhprof_lib目录下，新建一个`xhprof.inc.php`文件，写入以下

  ```
  xhprof_enable(XHPROF_FLAGS_MEMORY | XHPROF_FLAGS_CPU);
  register_shutdown_function(function() {
    $xhprof_data = xhprof_disable();
    if (function_exists('fastcgi_finish_request')){
        fastcgi_finish_request();
    }
    include_once "/var/www/xhprof/xhprof_lib/utils/xhprof_lib.php";
    include_once "/var/www/xhprof/xhprof_lib/utils/xhprof_runs.php";
    $xhprof_runs = new XHProfRuns_Default();
    $run_id = $xhprof_runs->save_run($xhprof_data, 'xhprof');
    echo 'save xhprof data';
  });
  ```
* 利用PHP的自动加载功能,在执行代码前注入此文件,编辑`php.ini`
  ```
  auto_prepend_file = /usr/local/php/lib/php/xhprof_lib/xhprof.inc.php
  ```
* 重启php

* 分析结果目录

  > /tmp/xhprof