**省市区县联动插件使用指南：**
1、引入必要js文件，注意数据文件districtdata.js必须先于jquery.district-selector.js被引入，当然实际应用中建议使用min文件：
`<script type="text/javascript" src="../jquery.js"></script>
 <script type="text/javascript" src="../jquery.district-selector/districtdata.js"></script>
 <script type="text/javascript" src="../jquery.district-selector/jquery.district-selector.js"></script>`

2、写好省市区县select代码：
`<label>本地数据省市区联动：</label>
<select id="localProvince" title="本地数据省份"></select>

<select id="localCity" title="本地数据地市"></select>

<select id="localArea" title="本地数据区县"></select>`

3、默认使用districtdata.js的数据初始化控件：
`<script type="text/javascript">

    $(function () {
        $.initDistrictSelector({
            provinceId: 'localProvince',
            cityId: 'localCity',
            areaId: 'localArea',
            provinceCode: "110000",
            cityCode: "110100",
            onLoadSuccess: function ($district) {
                if (window.console) {
                    window.console.log("当前加载数据的对象：", $district);
                }
            }
        });
</script>`

4、本插件还提供了json方式的远程获取数据方式：
`$(function () {
        $.initDistrictSelector({
            provinceId: 'remoteProvince',
            cityId: 'remoteCity',
            areaId: 'remoteArea',
            provinceCode: "110000",
            cityCode: "110100",
            ajaxConfig: {
                url: "http://localhost:8080/km-ws/administrativeDivisionService/list",
                responseDataTemplate: {
                    districtCode: "administrativeDivisionId",
                    districtName: "name"
                }
            },
            onLoadSuccess: function ($district) {
                if (window.console) {
                    window.console.log("当前加载数据的对象：", $district);
                }
            }
        });
    })`

ps远程参数说明，如果是获取省份列表发给服务器的数据是空，如果是获取地市或区县列表会把对应父节点的json数据作为参数发送服务器：
`ajaxConfig: {
                // 使用ajax远程数据时配置
                url: null, // 远程数据地址
                responseDataTemplate: {
                    // 插件默认使用的服务端返回数据格式是：{districtCode:'地区编码',districtName:'地区名称'}，如果不是此格式可通过此配置定制
                    // e.g：如果我使用的是regionCode和regionName可以使用如下代码转换districtCode: "regionCode",districtName: "regionName"
                    districtCode: "districtCode",
                    districtName: "districtName"
                }
            }`