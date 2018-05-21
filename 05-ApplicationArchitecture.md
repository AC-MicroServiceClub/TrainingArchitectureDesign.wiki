应用架构
# 上下文


# 业务流程图 --- 画出整体的业务流程

**老师** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E8%80%81%E5%B8%88business%20Flow.JPG)

**学生** 
> **报名** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E6%8A%A5%E5%90%8D.png)

> **课前准备** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E8%AF%BE%E5%89%8D%E5%87%86%E5%A4%87.png)

> **签到** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E7%AD%BE%E5%88%B0.png)

> **上课** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E4%B8%8A%E8%AF%BE.jpg)

> **反馈** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E5%8F%8D%E9%A6%88.jpg)

> **看回放** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E5%91%98%E5%9B%9E%E6%94%BE.jpg)

 **管理员** 
> **发布培训计划 ** (notes：1.导入失败需要给管理员提醒 2.同步导入还是异步导入待讨论)
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%8F%91%E5%B8%83%E5%9F%B9%E8%AE%AD%E8%AE%A1%E5%88%92.png)

> **课程信息管理，报名管理，课程反馈管理，考勤管理** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%AE%A1%E7%90%86%E5%91%98%E6%B5%81%E7%A8%8B%E5%9B%BE.png)

> **发布邀请** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%8F%91%E5%B8%83%E9%82%80%E8%AF%B7.png)

> **课前准备** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E8%AF%BE%E5%89%8D%E5%87%86%E5%A4%87.png)

# 业务用例图 根据业务流程分解业务用例 --省略这步， 讨论得出
# 系统流程图 根据每个业务用例画出系统流程 - 省略这步， 讨论得出
# 系统用例图-  根据系统流程分解出系统用例
> **学生** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E5%AD%A6%E7%94%9F%E7%94%A8%E4%BE%8B.png)

> **管理员**（注：报名成功的学员确认并发送calendar邮件，报名未成功的发送邮件提醒）
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%AE%A1%E7%90%86%E5%91%98%E7%94%A8%E4%BE%8B.png)

> **教师** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E6%95%99%E5%B8%88UC.png)

> **系统** 
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/system%E7%94%A8%E4%BE%8B.JPG)


# 组件序列图 - 根据系统用例引入经验的组件， 画出该用例的系统序列图
> **上课时序图** 
![上课时序图](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E4%B8%8A%E8%AF%BE%E6%97%B6%E5%BA%8F%E5%9B%BE.jpg)

> **上传课程资料** 
![上传课程资料](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E4%B8%8A%E4%BC%A0%E8%AF%BE%E7%A8%8B%E8%B5%84%E6%96%99.png)

> **网页签到** 
![网页签到](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/Check-In%20Web.jpg)

> **教室签到** 
![教室签到](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/Check-In%20Classroom.jpg)

> **管理员建年度计划** 
![管理员建年度计划](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/admin-create-plan.jpg)

> **管理员发给老师邀请** 
![管理员发给老师邀请](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/admin-send-invitation-to-teacher.jpg)

> **学生报名**
![学生报名](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/student-bao-ming.jpg)


# 组件架构图
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/Component%20Arch.png)

# 服务架构图

# 系统状态图
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%8A%B6%E6%80%81%E5%9B%BE1.PNG)
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%8A%B6%E6%80%81%E5%9B%BE2.PNG)
![](https://github.com/AC-MicroServiceClub/TrainingArchitectureDesign/blob/master/%E7%8A%B6%E6%80%81%E5%9B%BE3.PNG)
# 架构整体设计
