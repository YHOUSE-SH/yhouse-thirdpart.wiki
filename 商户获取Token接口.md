1. 接口说明:
   *  使用场景:  合作商户平台登录YHOUSE平台
   *  授权说明:  悦会提供授权商户号和密钥
   *  接口请求方式:  POST
   *  数据格式:  JSON
   *  访问限制: <br/>
       * YHOUSE授权商户
           * 授权商户号 (YHOUSE提供)
           * 授权商户密钥 (YHOUSE提供)
           * 接口返回Token有效期1小时，一次登录有效

2. 接口流程
![接口流程](https://github.com/YHOUSE-SH/yhouse-thirdpart/blob/master/doc/pics/login.png)

3. 接口地址
   * 测试地址:https://api-test.yhouse.com/m/external/getToken
   * 生产环境:https://api.yhouse.com/m/external/getToken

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
           <td>timestamp</td>
           <td>Long</td>
           <td>Y</td>
           <td>当前unix时间戳(包含毫秒)</td>
           <td>1560851373957</td>
        </tr>
        <tr>
           <td>partnerNo</td>
           <td>String</td>
           <td>Y</td>
           <td>悦会提供的商户号</td>
           <td>PN0001</td>
        </tr>
        <tr>
           <td>sign</td>
           <td>String</td>
           <td>Y</td>
           <td>参数签名</td>
           <td>B59C67BF196A4758191E42F76670CEBA</td>
        </tr>
        <tr>
           <td>uid</td>
           <td>String</td>
           <td>Y</td>
           <td>商户平台用户ID</td>
           <td>XS124243444</td>
        </tr>
        <tr>
           <td>mobile</td>
           <td>Long</td>
           <td>N</td>
           <td>商户平台用户手机号(需加入混淆值 mobile+12345678912)</td>
           <td>26197022481</td>
        </tr>
        <tr>
           <td>name</td>
           <td>String</td>
           <td>N</td>
           <td>商户平台用户昵称</td>
           <td>小易</td>
        </tr>
       </tbody>
     </table>
<br/>

6. 请求返回

 正常返回示例:
<pre>
    {
	"code": 0,
	"message": "success",
	"detail": "",
	"data": {
		"token": "A631CD5C85A6D7920F1A085BB13B70CD"
	}
    }
</pre>
  异常返回示例
<pre>
    {
	"code": "P10000",
	"message": "success",
	"detail": "参数uid为空",
	"data": null
    }
</pre>