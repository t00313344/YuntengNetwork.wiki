#### 目录

-------
-   [1 登录退出](#登录退出)
    -   [1.1 登录](#11-登录)
    -   [1.2 退出](#12-退出)
    -   [1.3 用户信息](#13-用户信息)
-   [2 组织管理](#组织管理)
    -   [2.1 获取组织类型及技术方向数据](#21-获取组织类型及技术方向数据)
    -   [2.2 获取组织信息](#22-获取组织信息)
    -   [2.3 创建组织，申请加入团队](#23-创建组织申请加入团队)
-   [3 认证管理](#认证管理)
    -   [3.1 获取证书接口](#31-获取证书接口)
    -   [3.2 新增证书接口](#32-新增证书接口)
    -   [3.3 证书对应的流程描述信息](#33-证书对应的流程描述信息)
    -   [3.4 修改各流程的描述信息](#34-修改各流程的描述信息)
    -   [3.5 上传认证材料](#35-上传认证材料)
    -   [3.6 下载认证材料](#36-下载认证材料)
    -   [3.7 提交认证信息](#37-提交认证信息)
    -   [3.8 获取当前步骤及证书信息](#38-获取当前步骤及证书信息)
-   [4 左侧菜单](#左侧菜单)
    -   [4.1 切换管理组织下拉框过滤数据](#41-切换管理组织下拉框过滤数据)
-   [5 右侧菜单](#右侧菜单)
    -   [5.1 人员列表](#51-人员列表)
    -   [5.2 组织列表](#52-组织列表)
    -   [5.3 功能区（更换leader，修改group名称，通用人员搜索）](#功能区（更换leader，修改group名称，通用人员搜索）)
        -   [5.3.1 更换leader](#531-更换leader)
        -   [5.3.2 修改group名称](#532-修改group名称)
        -   [5.3.3 通用人员搜索](#533-通用人员搜索)
-   [6 审批功能](#审批功能)
    -   [6.1 获取审批者消息记录](#61-获取审批者消息记录)
    -   [6.2 查询单条审批消息记录](#62-查询单条审批消息记录)
    -   [6.3 审批动作](#63-审批动作)
    -   [6.4 审批动作，修改状态](#64-审批动作修改状态)
-   [7 版本任务](#版本任务)
    -   [7.1 新建版本任务](#71-新建版本任务)
    -   [7.2 修改版本任务](#72-修改版本任务)
    -   [7.3 删除版本任务](#73-删除版本任务)

#### 1. 登录退出
##### 1.1 登录

```
url："/login"
method:"post",
params:{
      userName："",
	  password：""
},
response:{
      loginResult："success/failed"
}
```

##### 1.2 退出

```
url："/logout"
method:"get",
params:{
},
response:{
      logout："success/failed"
}
```

##### 1.3 用户信息

```
url："/user-info"
method:"get",
params:{
},
response:{
      userName："",
      userId："",
      access：["user","user-dev","team-leader"],
      avator："",
      certs：[
          {
               certIndex: "cert_xwx216290_develop_001",
               type: "develop/test/design",
               status: "doing/success"
          }
       ],
       years:[ "2017","2018","2019"]

}
```

#### 2. 组织管理
##### 2.1 获取组织类型及技术方向数据

```
url："/user-guide/organization-type"
method:"get",
params:{
},
response:{
      organizationType:[ "Super Group(PDU及以上)"," Group(LM)"," Team(PL)"], //组织类型
      skillType:[ "develop","test","design"] //技术方向
}
```

##### 2.2 获取组织信息

```
url："/user-guide/organization"
method:"get",
params:{
      organizationType: "super-group/group/team/user"
},
response:{
      subOrganization:[{organizeId: "",organizeName: ""},{}], //下级组织
      SuperOrganization:[{organizeId: "",organizeName: ""},{}], //上级组织
      name: "xxx",//组织名称
      memberType:[{isCanChoose:true,userType: "members"},{isCanChoose:false,userType: "wx_members"},{isCanChoose:false,userType: "co_members"}]
}
```

##### 2.3 创建组织申请加入团队

```
url："/user-guide/organization"
method:"post",
params:{
      type: "super-group/group/team/user",//组织类型
      skill:["develop/test/design"],//技术方向
      name: "xxx",//组织名称
      establishTime: "xxxx-xx-xx",//成立时间
      subOrganization:'["xxx1","xxx2","xxx3"]',//下级组织(xxx代表组织ID)
      SuperOrganization:["xxx"],//上级组织
      memberType: "members/wx_members/co_members"// 当前用户属于华为员工/合作方员工/联合开发人员
},
response:{
      status: true/false,//组织创建状态
      reason: "xxx"//创建失败原因
}
```

#### 3. 认证管理
##### 3.1 获取证书接口

```
url："/cert-system/certs"
method:"get",
params:{
      userId：""//如果为空，后端从session获取
},
response:{
      certType:[
             {label:"开发",value:"develop",disabled:false},
             {label:"测试",value:"test",disabled:false},
             {label:"设计",value:"design",disabled:false}
      ],
      certData:[ { certIndex:"cert_WX216290_develop_0", type:"develop", status:"doing"}]

}
```

##### 3.2 新增证书接口

```
url："/cert-system/addition-cert"
method:"post",
params:{
      certType: 'develop/test/design'
},
response:{
      result:true/false,
      reason: ""
}
```

##### 3.3 证书对应的流程描述信息

```
url："/cert-system/cert-process-content"
method:"get",
params:{
      certIndex：""
},
response:{
      currentStep:0,
      certField:["开发","测试","设计"],
      processContent:[
	    {score:0,lastCertDate:"",subjectIntroduct:"",certificationRequirements:"",filePath:"",stepNum:0,approverComment:"",myComment:"",status:""},
	    {score:0,lastCertDate:"",subjectIntroduct:"",certificationRequirements:"",filePath:"",stepNum:1,approverComment:"",myComment:"",status:""},
	    {score:0,lastCertDate:"",subjectIntroduct:"",certificationRequirements:"",filePath:"",stepNum:2,approverComment:"",myComment:"",status:""},
	    {score:0,lastCertDate:"",subjectIntroduct:"",certificationRequirements:"",filePath:"",stepNum:3,approverComment:"",myComment:"",status:""}
      ]
}
```

##### 3.4 修改各流程的描述信息

```
url："/cert-system/process-modification"
method:"post",
params:{
      stepNum:"1",
      subjectIntroduct: "xxx",
      certificationRequirements: "xxx",
      certField:[ "开发","测试","设计"]
},
response:{
      result:true/false,
      reason: ""
}
```

##### 3.5 上传认证材料

```
url："/cert-system/upload-cert-file"
method:"post",
params:{
},
response:{
     path:""//相对路径
}
```

##### 3.6 下载认证材料

```
url："/cert-system/download-cert-file"
method:"get",
params:{
      filePath: ""
},
response:{
}
```

##### 3.7 提交认证信息

```
url："/cert-system/cert-application"
method:"post",
params:{
      stepNum:'1',
      certIndex:'',
      filePath:"",
      fields: "",
      myComment: ""

},
response:{
      result:true/false,
      reason: ""
}
```

##### 3.8 获取当前步骤及证书信息

```
url："/cert-system/cert-currentstep-info"
method:"get",
params:{
      certIndex:"",
      stepNum："0"
},
response:{
      stepInfo: {
 	      score: 0, 
          lastCertDate: "2018-12-17 16:52:35", 
          filePath: "",
          approverComment: "",
          myComment: "", 
          status: "success", 
          certField: ""
      }
}
```

#### 4. 左侧菜单
##### 4.1 切换管理组织下拉框过滤数据

```
  /home
  /home/user_id
  /home/organize_id
```

#### 5. 右侧菜单
##### 5.1 人员列表

```
url："/profile/members"
method:"get",
params: {
},
response: {
    users:[	
	    [
		{
		  userId: "001",
		  userName: "张三",
		  score: 100
		}
        ],
        [
		{
                  userId: "001",
                  userName: "张三",
                  score: 100
		}
        ]
   ]
}
```

##### 5.2 组织列表

```
url："/profile/organization"
method:"get",
params:{},
response:{
	team:[
		{
			id:"123",
			name:"xxx",
			status:""
		}
	],
	group:[
		{
			id:"123",
			name:"xxx",
			status:""
		}
	],
	superGroup:[
		{
			id:"123",
			name:"xxx",
			status:""
		}
	]
}
-----------------------------------------------------------------------------------------------------------------------
status可能的取值:
user:
	team
		'':未加入
		'approving':已经申请，审批中,
	group
		'':正常显示,
	superGroup
		'':正常显示
user-*:
	team
		'joined':已经加入过
	group
		'':正常显示
	superGroup
		'':正常显示
team-leader:
	team:
		'joined':自己管理的team
		'':兄弟team
	group
		'managed':已挂载,
	superGroup
		'':正常显示
group-leader:
	team
		'managed':已挂载,
		'unmanaged':未挂载
	group
		'managed':自己管理的
		'unmanaged':兄弟group
	superGroup
		'':正常显示
super-group-leader:
	team
		'':super Group下的team
	group
		'managed':已挂载
		'unmanaged':未挂载
	superGroup
		'':正常显示
```

##### 5.3 功能区（更换leader，修改group名称，通用人员搜索）
###### 5.3.1  更换leader

```
url："/profile/organization-leader"
method:"put",
params:{
      organizeId:"",
      leader:""
},
response:{
      result:true/false,
      reason: ""
}
```

###### 5.3.2  修改group名称

```
url："/profile/organization-name"
method:"put",
params:{
      organizeId:"",
      groupName:""
},
response:{
      result:true/false,
      reason: ""
}
```

###### 5.3.3  通用人员搜索

```
url："/common/super-group-users"
method:"get",
params:{
},
response:{
      response:[{id:"", name:"", fullName:""},{}]
}
```

#### 6. 审批功能
##### 6.1 获取审批者消息记录

```
url："/profile/my-approving"
method:"get",
params:{
},
response:{
      unApproved:[{id: "",type: "",date: ""},{} ],
      approved: [{id: "",type: "",date: ""},{} ],
      deleted: [{id: "",type: "",date: ""},{} ]
}
```

##### 6.2 查询单条审批消息记录

```
url："/profile/my-approving-content"
method:"get",
params:{
    approve_id："",//审批记录表ID
},
response:{
    id："",
	userFullName："",
	applyDate："",
	type："",
	applyComment："",
	organizeId："",
	organizeName："",
	approverFullName："",
	approveComment："",
	result："",
	status："",
	custom：""
}
```

##### 6.3 审批动作

```
url："/profile/my-approving"
method:"post",
params:{
     id："",
	 agree：true/false,
	 approveComment: "",
	 score: ""
},
response:{
     result:true/false,
     reason: ""
}
```

##### 6.4 审批动作修改状态

```
url："/profile/my-approving"
method:"put",
params:{
    id："",
	operation:""
},
response:{
    result:true/false,
    reason: ""
}
```

#### 7. 版本任务
##### 7.1 新建版本任务

##### 7.2 修改版本任务

##### 7.3 删除版本任务