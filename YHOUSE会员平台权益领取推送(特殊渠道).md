1. 接口说明:
   *  使用场景:  合作商户平台用户（YHOUSE会员）购买YHOUSE权益核销推送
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
   * Content-Type:application/x-www-form-urlencoded; charset=utf-8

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
           <td>uid</td>
           <td>String</td>
           <td>Y</td>
           <td>商户平台用户ID</td>
           <td>3213452</td>
        </tr>
        <tr>
           <td>skuId</td>
           <td>String</td>
           <td>Y</td>
           <td>开通会员档位使用skuId</td>
           <td>L7305</td>
        </tr>
        <tr>
           <td>orderNumber</td>
           <td>String</td>
           <td>Y</td>
           <td>订单号</td>
           <td>7880355938260418560</td>
        </tr>
        <tr>
           <td>payTime</td>
           <td>Date</td>
           <td>Y</td>
           <td>支付时间</td>
           <td>2019-11-06 17:44:59</td>
        </tr>
        <tr>
           <td>quantity</td>
           <td>Integer</td>
           <td>Y</td>
           <td>数量</td>
           <td>2019-11-06 17:44:59</td>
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
示例:
<pre>
 {
 	"orderNumber": "7880355938260418560",
 	"quantity": "1",
 	"payTime": "2019-11-06 17:44:59",
 	"uid": "3213452",
 	"skuId": "W802",
        "sign":"EXOUDYATSYD0AUYSAUSATSTGSTA9"
 }
</pre>
6. 请求返回
<br/ >
 正常返回示例:
<pre>
    {
	"code": 0,
	"message": "success",
	"detail": "",
	"data": {
	    "msgId":"2134284474747"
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