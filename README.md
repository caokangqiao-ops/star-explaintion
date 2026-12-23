# star-explaintion
explain how to use the collection of stars 

1.AG-UI
连接 AI 智能体与前端应用的交互协议，可以将智能体运行状态、工具调用及任务结果呈现在界面上。
应用： 制作你之前提到的 AI 智能上位机，实现实验状态显示、参数交互和任务进度可视化。

2.knolo
支持将知识打包成可移植、可验证的知识库，通过只读 MCP 服务进行查询，不需要部署向量数据库。
用途： 建立自己的硕士论文知识库，整理文献、实验参数、设备手册，让不同 AI 共享科研资料。

3.agentic awesome skill
选合适的 skill：不是一股脑全部装上，按任务挑；
适配 skill：把技能改成贴合你项目的路径、脚本、指标定义，而直接拿原版跑大概率不匹配你的 ROV 代码

4.anarlog
会议记录机器人，可以自己选择api或模型记录，可以选择上传到云或关闭

5.mattpockskills
全套开发流程：Ask Mate询问使用什么skill——grill拷打——to spec形成文档——to-tickets拆分任务——implement-spec处理并行任务的先后顺序

6.supervision
视觉的一个包，看看和yolo训练的时候是否能够调用
提示词： 使用context7 mcpserver（skill能够查询最新的文档）查询supervision的代码文档。然后使用supervison编写代码，对视频cattle.mp4(后面自己改)中的管道进学校管道追踪。编写完成代码后，创新conda虚拟环境，命名为supervisionText，安装依赖包，运行代码

7.mcap：存放带时间戳的数据的容器
实验流程
一.真机 / 仿真跑沿管检测，开启录制，保存 IMU、推进器命令、电流、视觉、EKF 残差；
二.拿到 mcap，用 Foxglove 快速看同步和异常时刻；
三. 回放 bag 给控制算法复现同一个故障；
四. 用 Python 批量提取时序数据，画残差曲线、统计检出率、做消融对比；
五. 清洗后作为数据集，给强化学习或诊断模型训练
