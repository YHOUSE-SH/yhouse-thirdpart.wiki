1. 接口说明:
   *  使用场景:  合作商户平台用户购买商户指定档位会员会员推送
   *  授权说明:  悦会提供授权商户号和密钥
   *  接口请求方式:  POST
   *  数据格式:  JSON
   *  访问限制: <br/>
       * YHOUSE授权商户
           * 授权商户号 (YHOUSE提供)
           * 授权商户密钥 (YHOUSE提供)
           * 售卖商品映射 (双方合作提供)
2. 接口流程
 ![接口流程](https://github.com/YHOUSE-SH/yhouse-thirdpart/blob/master/doc/pics/push.png)

3. 接口地址<br/>
    该地址由商户平台提供

4. 请求头信息:
   * Accept:application/json;charset=UTF-8
   * Content-Type:application/json 

5. 请求参数信息: <br/>
     <table>
      <thead>
        <tr>
           <th>参数名</th>
           <th>类型</th>
           <th>必填</th>
           <th>说明</th>
           <th>示例</th>
        </tr>
       </thead>
      <tbody>
        <tr>
           <td>yid</td>
           <td>String</td>
           <td>Y</td>
           <td>YHOUSE平台用户ID</td>
           <td>XS124243444</td>
        </tr>
        <tr>
           <td>uid</td>
           <td>String</td>
           <td>N</td>
           <td>商户平台用户ID</td>
           <td>XS124243444</td>
        </tr>
        <tr>
           <td>mobile</td>
           <td>Long</td>
           <td>N</td>
           <td>YHOUSE平台用户手机号(需加入混淆值 mobile+12345678912)</td>
           <td>26197022481</td>
        </tr>
        <tr>
           <td>pno</td>
           <td>String</td>
           <td>Y</td>
           <td>悦会提供的商户号</td>
           <td>PN0001</td>
        </tr>
        <tr>
           <td>skuId</td>
           <td>String</td>
           <td>N</td>
           <td>商户平台商品ID</td>
           <td>XS27022481</td>
        </tr>
        <tr>
           <td>orderNumber</td>
           <td>String</td>
           <td>Y</td>
           <td>YHOUSE平台订单流水号</td>
           <td>PSA323221947161533</td>
        </tr>
        <tr>
           <td>timestamp</td>
           <td>Long</td>
           <td>Y</td>
           <td>当前unix时间戳(不包含毫秒)</td>
           <td>1560247747</td>
        </tr>
        <tr>
           <td>sign</td>
           <td>String</td>
           <td>Y</td>
           <td>参数签名</td>
           <td>B59C67BF196A4758191E42F76670CEBA</td>
        </tr>
       </tbody>
     </table>
<BR/>
6. 请求返回
<br/ >
 正常返回示例:
<pre>
    {
	"code": 0,
	"message": "success",
	"detail": "",
	"data": {
		"serialNumber": "商户订单号"
	}
    }
</pre>
  异常返回示例
<pre>
    {
	"code": "xxx",//xxx为非0
	"message": "xxxx",//xxxx错误信息
	"detail": "xxxxx", //xxxxx错误信息详情
	"data": null
    }
</pre>