# 1 定义用户需求
手机端，网页端在线培训平台。
主要实现如下功能-
* 人员管理
* 课程管理(课程的设置、查找、记录， 培训信息的email, 报名的自动收集、审批、提醒，培训需求收集)
* 签到管理（头像识别签到选做）
* 在线会议-8人以下，8人以上（反馈、投票、打赏）
* 在线广播
* 录像, 课程回放，资料下载等
* 多终端展示， PC, 手机，展示屏, pad, 电视, 微信

# 2 user story
### Story 1-管理员课程计划发布
1. 管理人员批量上传年度培训计划，包括培训的季度、月份、IG、城市、提交人、培训类型、培训名称、目标学员、老师信息、培训费用等。(选择性显示指定的课程信息)
2. 管理人员实时更新课程计划的具体信息。
3. 管理人员不定期下载培训数据（开展课程数量、时长、费用花费、参与人数、老师评分等）

### Story 2-管理员上课过程-预先有课程相关介绍，学员列表
1. 管理人员发布一个课程， 设置好课程名称， 时间， 地点, 报名和取消截至日期， 老师信息， 学员列表，然后点击发送
2. 系统自动给相关人发送meeting邀请
3. 管理员收到确认列表和未确认列表， 如果用户最后不确认，自动从列表中删除。（理由充分的时候）
4. 系统自动发送给管理员最终学员信息。
5. 上课前，可以打印课程二维码让学员签到。
6. 上课前，提前设置投票的内容（选做，个别课程需要）
7. 上课前一天，系统自动发邮件提醒报名成果的学员，课程的名称、时间、地点、注意事项、课程资料链接等。
8. 课程结束后，系统提醒上课签到的学员提交课程反馈。
9. 课程结束后，管理员会受到签到列表、反馈结果和统计信息等。
10. 如果课程报名未满指定的数量， 在截至日前几天发给管理员, 由管理员决定继续或者改期或者取消课程。如果改期或取消， 发送给所有报名人员和未报名学员，取消meeting的信。如果改期，再临行发放邀请信。如果按照时间继续， 不需要任何操作。

### Story 3-老师上课过程
1. 老师可以查看到预定的授课信息、已经结束的课程信息。
2. 上课之前一周， 3天， 1天发送提示信息。
2. 上课的时候提醒学员签到或者学员在线观看的话自动签到
3. 老师在授课过程，在线展示ppt，在线录像
4. 跟学员互动聊天
5. 上完课以后，录像自动保存到课程信息中， 并展示在回放列表

### Story 4-老师上课前过程-无课程资料，需要老师提供
1. 课程管理人员发布一个课程， 设置好课程名称， 时间， 地点, 报名和取消截至日期， 老师信息，学员列表，然后点击发送
2. 如果课程资料留白， 会发提醒和相关链接给老师， 由老师追加课程资料
3. 提前几天提醒如果仍然没有资料， 直到老师上传了资料

### Story 5-学员上课过程
1. 收到培训邀请以后， 点击接受邀请
2. 过段时间接收到了会议的确认信
3. 之后收到了会议的meeting invitation
4. 上课前几天收到提醒信
5. 上课的时候通过APP或者网站签到，或者2微码签到
6. 上课跟老师互动
7. 下课后收到评价的信，然后点击进去写评论和反馈


# 3 根据需求，抽象概念， 设定系统范围
* 管理员： 发布培训计划,  管理课程信息（历史老师）, 发布邀请， 报名管理, 课前准备(确认课件准备好), 收集课后反馈， 考察出勤拿出勤表
* 老师：查看我的任务, 备课，个人资料上传， 课程资料设置， 讲课， 录像, 看课程反馈
* 学生:  我的课程， 自主选课， 报名， 课前准备， 签到， 上课， 反馈， 看回放


# 4 画出整体的业务流程
**老师** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E8%80%81%E5%B8%88business%20Flow.JPG)
**学生** 
* 报名 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E6%8A%A5%E5%90%8D.png)
* 课前准备 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E8%AF%BE%E5%89%8D%E5%87%86%E5%A4%87.png)
* 签到 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E7%AD%BE%E5%88%B0.png)
* 上课 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E4%B8%8A%E8%AF%BE.jpg)
* 反馈 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E5%8F%8D%E9%A6%88.jpg)
* 看回放 --------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E5%9B%9E%E6%94%BE.jpg)

> **管理员** 
* 发布培训计划 -------(notes：1.导入失败需要给管理员提醒 2.同步导入还是异步导入待讨论)
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%8F%91%E5%B8%83%E5%9F%B9%E8%AE%AD%E8%AE%A1%E5%88%92.png)

* 课程信息管理，报名管理，课程反馈管理，考勤管理
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%AE%A1%E7%90%86%E5%91%98%E6%B5%81%E7%A8%8B%E5%9B%BE.png)
* 发布邀请 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%8F%91%E5%B8%83%E9%82%80%E8%AF%B7.png)
* 课前准备 ---------------
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E8%AF%BE%E5%89%8D%E5%87%86%E5%A4%87.png)

# 5 根据业务流程分解业务用例 --省略这步， 讨论得出
# 6 根据每个业务用例画出系统流程 - 省略这步， 讨论得出
# 7 根据系统流程分解出系统用例
> **学生**
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E7%94%9F%E7%94%A8%E4%BE%8B.png)
> **管理员**（注：报名成功的学员确认并发送calendar邮件，报名未成功的发送邮件提醒）
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%AE%A1%E7%90%86%E5%91%98%E7%94%A8%E4%BE%8B.png)
> **教师**
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E6%95%99%E5%B8%88UC.png)
> **系统**
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/system%E7%94%A8%E4%BE%8B.JPG)
> **状态图**

# 8 根据系统用例引入经验的组件， 画出该用例的系统序列图
> **上课时序图**
![上课时序图](https://github.com/AC-
MicroServiceClub/TrainingArchitectureDesign/blob/master/%E4%B8%8A%E8%AF%BE%E6%97%B6%E5%BA%8F%E5%9B%BE.jpg)
> **上传课程资料**
![上传课程资料](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E4%B8%8A%E4%BC%A0%E8%AF%BE%E7%A8%8B%E8%B5%84%E6%96%99.png）