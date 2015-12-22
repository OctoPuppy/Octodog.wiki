# Rank Methodology

*本页主要解释有关3D Ranking Scatter plot中的三项指标是如何计算的*

* `commits`
    * 暂名 `勤奋指数`
    * commits 为各项目仓库中master分支中总共commits_num
        * 此数目包括merge
* `attention`
    * 暂名 `能技发挥指数`
    * 计算公式
    * `attention = watch + star + fork`
* `uneven`
    * 暂名 `贡献不均匀指数`
    * 获取仓库中每位contributor的commits_num作为一个cm_list
    * `uneven = (max(cm_list) - min(cm_list))/average(cm_list)`


### Measurement   
    + 勤奋指数: 数值越高即越勤奋  一般来说也是进度越快
    + 能技发挥指数: 数值越高表示受越多人关注 能技发挥得越好
    + 贡献不均匀指数: 数值越低表示团队成员之间贡献更均匀
        + 但若uneven = 0 一般表示仅有一人是contributor


**欢迎提出更好建议**