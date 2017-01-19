Welcome to the wxCharts wiki!

### 说明：

* 每个行情图都是由上下两部分组成，所以在模板 wxml 文件里对应有两个 canvas，每个 canvas 对应一个配置。
* 由于使用者不同，真实数据接口格式可能会有所不同，故 metadata1()和metadata2()需要使用者根据自己的情况将数据源数据转化成绘图数据格式。

### 基本调用方法：

    var ts = require('../../utils/wxChart/time-sharing'); //wxChart
    var storage = require('../../utils/storage');  //data set
    var data = storage.getTsData();
    var getOptionTimeSharing1 = function(){
        return {...} //配置
    }
    var canvasID = 'xxx';  //wxml中canvas的id
    var ts1 = ts(canvasID).init(getOptionTimeSharing1());
    ts1.metaData1(data, getOptionTimeSharing1()); //数据转化
    ts1.draw();