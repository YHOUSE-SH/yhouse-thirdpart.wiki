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
           <td>mobile</td>
           <td>Long</td>
           <td>Y</td>
           <td>YHOUSE平台用户手机号(需加入混淆值 mobile+12345678912)</td>
           <td>30697602894</td>
        </tr>
        <tr>
           <td>cardPackageId</td>
           <td>String</td>
           <td>Y</td>
           <td>使用会员档位卡包ID</td>
           <td>43907355</td>
        </tr>
        <tr>
           <td>cardPackageId</td>
           <td>String</td>
           <td>Y</td>
           <td>卡包ID</td>
           <td>43907355</td>
        </tr>
        <tr>
           <td>cardName</td>
           <td>String</td>
           <td>Y</td>
           <td>卡包名</td>
           <td>W802</td>
        </tr>
        <tr>
           <td>city</td>
           <td>Double</td>
           <td>Y</td>
           <td>核销城市名</td>
           <td>南京</td>
        </tr>
        <tr>
           <td>orderNumber</td>
           <td>String</td>
           <td>Y</td>
           <td>订单号</td>
           <td>7880355938260418560</td>
        </tr>
        <tr>
           <td>goodsName</td>
           <td>String</td>
           <td>Y</td>
           <td>YHOUSE权益名称</td>
           <td>嘉定喜来登酒店</td>
        </tr>
        <tr>
           <td>classifyName</td>
           <td>String</td>
           <td>Y</td>
           <td>YHOUSE权益类别名</td>
           <td>星级酒店</td>
        </tr>
        <tr>
           <td>ecId</td>
           <td>String</td>
           <td>Y</td>
           <td>对应权益ID</td>
           <td>A25145450-E25345447</td>
        </tr>
        <tr>
           <td>price</td>
           <td>Double</td>
           <td>Y</td>
           <td>原价</td>
           <td>398.00</td>
        </tr>
        <tr>
           <td>vipPrice</td>
           <td>Double</td>
           <td>Y</td>
           <td>会员价</td>
           <td>298.00</td>
        </tr>
        <tr>
           <td>payAmount</td>
           <td>Double</td>
           <td>Y</td>
           <td>支付价格</td>
           <td>298.00</td>
        </tr>
        <tr>
           <td>payTime</td>
           <td>Double</td>
           <td>Y</td>
           <td>支付时间</td>
           <td>2019-11-06 17:44:59</td>
        </tr>
        <tr>
           <td>quantity</td>
           <td>Double</td>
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
``` java> > 
> {
> 	"orderNumber": "7880355938260418560",
> 	"quantity": "1",
> 	"cardName": "酒店次卡（1次）",
> 	"city": "南京",
> 	"payTime": "2019-11-06 17:44:59",
> 	"mobile": "30697602894",
> 	"cardPackageId": "43907355",
> 	"uid": "3213452",
> 	"payAmount": "298.00",
> 	"ecId": "A25145450-E25345447",
> 	"price": "398.00",
> 	"vipPrice": "298.00",
> 	"goodsName": "嘉定喜来登酒店",
> 	"classifyName": "星级酒店",
> 	"skuId": "W802"
> }
```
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