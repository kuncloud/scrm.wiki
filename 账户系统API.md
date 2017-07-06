#账户系统API
```js
所有接口都会返回 err_code和err_msg字段，当err_code!=0表示请求异常，输出err_msg信息
```

##积分商城
baseurl = http://account.api.kuncloud.cn/index.php/Api/


特别注意：  
会员信息的生日字段britheday：查询返回的是unix时间戳（秒），修改需要传‘2009-1-1’的格式字符串

###登录
```js
request('Member/login', {user, psw}){
	return { 
        id: int,       		//用户唯一id
        openid: string, 	//wechat openid 
        phone: string,  	//手机号码
        nickname: string,	//微信昵称
        username: string,	//姓名
        avatar: string, 	//头像
        pid: int,  			//店员id  
        mobile: string,		//手机型号  编码来自屏险  
        gender: int, 		//性别 0 男 1 女  
        birthday: string,	//出生日期 时间戳       
        province: string,	//省
        city: string,		//市
        district: string,	//区
        address: string,	//详细地址
        tagids: [],      	//标签  
        remark: string,   	//备注  
        jf: int,				//积分
    }
}
```
###注册
```js
request('Member/reg', 
	{
		nickname,
		username(必须),
		openid(必须且唯一),
		pid(必须),
		phone(必须且唯一),
		cid(必须),
		sid(必须)
	}){
	return {
		err_code,
		err_msg
	}
}
```
###新扫码注册
```js
request('Member/regist', 
	{
		nickname,
		username(必须),
		openid(必须且唯一),
		pid(必须),
		phone(必须且唯一),
		cid(必须),
		sid(必须)
	}){
	return {
		err_code(0-正常， 1已注册用户),
info(用户信息),
		err_msg
	}
}
```

###用户信息
```js
request('Member/info', {id, openid, cid}){
	return {
		err_code,
		err_msg,
		info
	}
}
```
###更新
```js
request('Member/update', {要修改的字段}){
	return {
		err_code,
		err_msg
	}
}
```

###获取会员
```js
request('Member/lists', {pid(店员id), page(页码，默认1，每页10条数据)}){
	return {
		lists: []
	}
}
```

###通讯录查询
```js
request('Member/search', 
	{
		cid(公司id，必须),
		sid(门店id),
		pid(店员id),
		uid(用户id),
		tag(标签id),
                from(起始时间),
                to(结束时间),
                rt(1 表示返回个数，默认0表示返回列表)
		key(关键字搜索：微信号，姓名，手机号),
		page(页码，默认1，每页10条数据)
	}){
	return {
		lists: []
	}
}
```

###转消费
```js
request('Member/cons', 
	{
		cid(公司id，必须),
		sid(门店id，必须),
		pid(店员id，必须),
		phone(手机号，必须),
		cons(消费额，必须)
	})
}
```

###查积分
```js
request('Member/jf', 
	{
		openid
	})
}
```

###转移会员
```js
request('Member/trans', 
	{
		from(转移前的pid，必须),
		to(转移后的pid，必须),
		tagid(要转移的tagid，可选),
		id(会员id，可选)
	})
}
```

###积分变更,店员给会员增加积分
```js
测试 var url = 'https://portshock.cn/jfsc/index.php/Api/Jf/gain'
正式 var url = 'http://vip.kuncloud.cn/index.php/Api//Jf/gain'
request(url, {title(增加说明), jf(积分), pid(店员id), uid(会员id)}){
	return {
		err_code,
		err_msg
	}
}
```
