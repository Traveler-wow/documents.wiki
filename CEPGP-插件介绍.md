CEPGP是一个团队分配方式EPGP的辅助插件。可以在Twitch下载。
项目在：https://github.com/Alumian/CEPGP-Retail

### 功能
1. 把 EPGP 分数写入“官员备注”中。
2. 有浏览 “官员备注” 权限的成员，可以在 “官员备注” 中查看自己的 EP GP 分数。
3. 有修改 “官员备注” 权限的成员，可以调整他人的 EP GP 分数。
4. 如果你是 master looter，插件会提醒你是否要在本次 raid 中使用此插件来分配装备。

/cepgp view 打开插件页面

/w 角色名 !info - 向该角色发送自己当前的 EP GP 分数

/w 角色名 !infoguild - 向该角色发送自己当前的 EP GP 分数，和在公会内的优先级排名（该功能有bug，已向原作者提交）

/w 角色名 !inforaid - 向该角色发送自己当前的 EP GP 分数，和在团队内的优先级排名

/w 角色名 !infoclass - 向该角色发送自己当前的 EP GP 分数，和在团队内同职业中的优先级排名


### 成员分数列表
/cepgp view 打开插件页面后，点击左上角 Guide 进入。
1. 点击每位成员，可以加 EP GP 分数。
2. 左上角 Save Standings，保存当前所有人的分数，并命名这个配置。
3. 左上角 Restore Standings， 把分数列表恢复成之前保存的某个配置。
4. 左上角 View EPGP Traffic，转到 [成员 EPGP 变化历史] 页面。
5. 左下角 Add Guide GP，给公会所有人加 GP 分数。
6. 左下角 Decay Guide EPGP，给公会所有人的 EPGP 进行衰减，可设置百分比。
7. 右下角 Reset All EPGP Settings，删除所有 EPGP 设置。（没事请不要点它）

![成员分数列表](https://i.imgur.com/yU1qezA.jpg)

### 自定义GP装备价值权重
点击右上角 Options 进入。
1. 左上角 Import Settings，将 GP 设置为公会或团队中某个人的现有 GP 设置。
2. 左上角 Override Settings，理论上是给某个物品设置 GP，替换掉计算公式所给出的值。还没有测试具体的使用方法。
3. 右上角 Raid Attendee，查看公会成员往期的出勤情况。（截图较老没有这个功能，但实际插件有）
4. 中间部分有装备 GP 的计算公式，设定初始 GP 值。
5. Slot Weights 栏位的权重。
6. Allow Forced Synchronization from Rank：勾选后，你的配置会被更新为某个会阶的配置，比如随时和团长的配置保持一致。（截图较老没有这个功能，但实际插件有）
7. Standby EP 替补的 EP。可以选择比例，按会阶发放还是按成员发放。

![自定义GP装备价值权重](https://i.imgur.com/Ca6ErH7.jpg)

### 过boss自动奖励EP贡献值
未经试验。

![过boss自动奖励EP贡献值](https://i.imgur.com/Fi7cjtA.jpg)

### 成员 EPGP 变化历史

![成员EP GP变化历史](https://i.imgur.com/B2Pw2Kw.jpg)