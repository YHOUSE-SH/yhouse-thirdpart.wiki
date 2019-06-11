1. 接口说明:
   *  使用场景:  合作商户平台登录YHOUSE平台
   *  授权说明:  获取Token接口提供的token
   *  接口请求方式:  POST
   *  数据格式:  JSON
   *  访问限制: <br/>
         * token (YHOUSE getToken接口提供)
2. 接口地址
   * 测试地址:https://api-test.yhouse.com/m/external/redirectLogin
   * 生产环境:https://api.yhouse.com/m/external/redirectLogin
3. 请求头信息:
   * Accept:application/json;charset=UTF-8
   * Content-Type:application/json 
4. 请求参数信息: <br/>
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
           <td>token</td>
           <td>String</td>
           <td>Y</td>
           <td>获取的token</td>
           <td>A631CD5C85A6D7920F1A085BB13B70CD</td>
        </tr>
        <tr>
           <td>redirectUrl</td>
           <td>String</td>
           <td>N</td>
           <td>重定向地址</td>
           <td>https%3a%2f%2fwww.yhouse.com</td>
        </tr>
       </tbody>
     </table>
<BR/>
5. 请求返回
<br/ >
 正常返回示例:
<pre>
    {
	"code": 0,
	"message": "success",
	"detail": "",
	"data": {
		xxxxx //返回YHOUSE平台登录信息,无需理会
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