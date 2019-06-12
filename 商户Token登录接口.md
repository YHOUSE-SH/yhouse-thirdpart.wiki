1. 接口说明:
   *  使用场景:  合作商户平台登录YHOUSE平台
   *  授权说明:  获取Token接口提供的token
   *  接口请求方式:  GET
   *  数据格式:  text/html
   *  访问限制: <br/>
         * token (YHOUSE getToken接口提供)
2. 接口地址
   * 测试地址:https://http://m-test.yhouse.com/m/joint-login/
   * 生产环境:http://m.yhouse.com/m/joint-login/
3. 请求头信息:
    无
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
<br/>
###    登录成功，跳转指定页面