# 本教程禁止用于违法用途！！！违者与我无关

## 感谢部分

感谢油管的`InfiCheesy`大佬视频教学，感兴趣的可以点击点击链接观看https://www.youtube.com/watch?v=NnyG3DyZbN8&t=13s

## 编写目的

仅为了日后备忘所撰写，若能帮助需要的人，那更好

---

# 开始教学

**本教学只使用成功率最高的、节点最稳定的教学方案，其它方案不赘述**

## 一、获取自己的域名

在任意网站获取自己的域名，随便一个，我推荐.xyz后缀因为它最便宜，我是在阿里云获取的，这里以阿里云为例

进入网站https://wanwang.aliyun.com/

<img width="1524" height="292" alt="image" src="https://github.com/user-attachments/assets/121d84a9-0e97-4ecc-9462-6adf40ea1f89" />

输入6位数字，选择.xyz后缀，点击查询

<img width="1376" height="419" alt="image" src="https://github.com/user-attachments/assets/e4223bec-4671-48eb-bb87-fc15444d7e28" />

点击注册

<img width="1325" height="396" alt="image" src="https://github.com/user-attachments/assets/cb33ea26-fdf2-4474-a82b-d8bad44fd351" />

可以看到，无论是首年还是续费，费用都是7元，非常的划算。
点击立即购买后等待审核即可。

<img width="494" height="123" alt="image" src="https://github.com/user-attachments/assets/d7723db0-d13f-4b60-9deb-5e640c19fe87" />


## 二、cloudflare托管域名

进入官网https://dash.cloudflare.com/

<img width="843" height="1026" alt="image" src="https://github.com/user-attachments/assets/0baaf488-0f40-4a6a-ab62-0717642792f8" />

在账户主页输入更改申请的域名
点击继续

<img width="1494" height="766" alt="image" src="https://github.com/user-attachments/assets/b00d6bda-16fa-4c1a-b666-26e0a8aa7448" />

选择免费计划

<img width="918" height="1026" alt="image" src="https://github.com/user-attachments/assets/54855a79-d1b9-45d1-a069-41e50b094376" />

选择继续前往激活

<img width="798" height="239" alt="image" src="https://github.com/user-attachments/assets/7de656d6-f6dd-41b1-bdc7-2267d8954106" />

点击确认

<img width="942" height="825" alt="image" src="https://github.com/user-attachments/assets/587fb4a7-e8da-4e29-b04a-2fcd88005159" />

在此页面中复制DNS服务器名称，然后在阿里云的DNS设置中修为cloudflare的DNS服务器

进入阿里云控制台(https://dc.console.aliyun.com/)后选择更改购买的域名，点击`管理`按钮

<img width="1823" height="576" alt="image" src="https://github.com/user-attachments/assets/2b8164f2-9214-46ff-861c-53129e0b080b" />

修改DNS服务器

<img width="819" height="512" alt="image" src="https://github.com/user-attachments/assets/fc7cedaa-773c-40b9-ba36-b53e37b12c11" />

输入更改在clouflare复制的两个DNS服务器

<img width="675" height="332" alt="image" src="https://github.com/user-attachments/assets/98da916f-0abd-4716-93eb-cf0c05718b4e" />

点击确定，可能会收取手机验证码验证，验证完后即可成功修改
保险起见点击同步（虽然我也不知道这是什么）

<img width="461" height="415" alt="image" src="https://github.com/user-attachments/assets/6b3891cb-5334-47a3-a7d6-ac64e85de73a" />

接下来回到cloudflare，点击`我已更新域名`

<img width="1083" height="741" alt="image" src="https://github.com/user-attachments/assets/a63c8758-9182-487e-b8ba-359c7d029f57" />

点击`立即检查服务器`

<img width="923" height="739" alt="image" src="https://github.com/user-attachments/assets/0ef47e96-496a-4be2-8eea-c92abc5e8b9a" />

可能需要1-2个小时或者一天，却决于域名提供商，阿里云还是挺快的

出现这个则证明cloudflare成功托管，以后就在cloudflare进行设定即可

<img width="924" height="608" alt="image" src="https://github.com/user-attachments/assets/e2ece89e-21c5-4b49-9c5e-79e7deb722a1" />

