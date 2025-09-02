## 问题类型

<img width="790" height="494" alt="image" src="https://github.com/user-attachments/assets/659ea1ba-9628-4d17-b2de-a85862f82878" />

引导配置数据文件不包含有效的操作系统信息。

是​​引导配置数据（BCD）损坏或丢失​​导致的。

# 开始解决问题(手动重建BCD文件)

## 方法一、使用Windows启动U盘恢复

关机->插入Windows启动U盘->开机->进入BIOS界面->选择U盘启动

<img width="783" height="520" alt="image" src="https://github.com/user-attachments/assets/09b740e8-190c-4c45-955a-a6090c360ff4" />

点击 下一页 ->在左下角选择 修复现有计算机

<img width="488" height="356" alt="image" src="https://github.com/user-attachments/assets/9144fa84-c302-43b4-bd58-47bca5468333" />

进入修复界面后选择“疑难解答”

<img width="356" height="335" alt="image" src="https://github.com/user-attachments/assets/0cf425f6-8070-413b-9daa-844d4f963db3" />

选择“高级选项”->选择“命令提示符”/“启动修复”

选择启动修复就等他修复完重启就行

## 方法二、进入命令界面修复

输入diskpart进入磁盘命令行

```
X：\Source>diskpart
```

输入`list volume`输出所有分区

```
X：\Source>list volume
```

<img width="622" height="323" alt="image" src="https://github.com/user-attachments/assets/05c2df52-fa8d-4a66-8a93-09f74b445a91" />

选择卷

```
select volume 1
```

分配盘符

```
assign letter=S:
```

退出

```
exit
```

重建BCD引导文件

```
bcdboot C:\Windows /s S: /f UEFI
```

移除临时盘符

```
diskpart
select volume 1
remove letter=S:
exit
```

退出`exit`， 然后重启电脑

---

### 可能出现的问题

<img width="1035" height="130" alt="image" src="https://github.com/user-attachments/assets/995c7ecb-ab69-45ac-b186-fcddddc31f8d" />

或

<img width="1030" height="118" alt="image" src="https://github.com/user-attachments/assets/3c77419f-a467-46b1-8bbf-9471d7807acd" />

先​​删除旧的EFI引导文件夹清理引导区再执行重建命令

```
rd /s /q S:\EFI  #删除操作
bcdboot C:\Windows /s S: /f UEFI  #重建操作
```

#### 若出现以下问题则需先格式化该卷

<img width="818" height="91" alt="image" src="https://github.com/user-attachments/assets/d8b9f646-fe60-495d-8965-6629a75d9874" />

1. 重新分配盘符

```
diskpart
select volume 1       (选择你的EFI分区，通常是101MB的那个)
remove letter=S:      (如果之前分配过S:，先移除)
assign letter=S:      (重新分配盘符为S:)
exit
```

2. 格式化分区

```
format S: /FS:FAT32
```

一律选是，格式化[Y]->卸载[Y]

3. 执行重建命令

```
bcdboot C:\Windows /s S: /f UEFI
```

4. 移除临时盘符->重启电脑

```
diskpart
select volume 1
remove letter=S:
exit
exit
```
# 结束