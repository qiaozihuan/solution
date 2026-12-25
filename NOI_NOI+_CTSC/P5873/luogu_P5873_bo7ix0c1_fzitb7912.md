## 分析

考虑每次加点或者矩形产生的新贡献。

对于矩形，贡献就是在操作时刻不超过当前时刻的点中，满足：$x1 \le x_i \le x2\land y1 \le y_i \le y2$ 的数量。记每个点或者矩形的操作时刻为 $t_i$，那么有：$t_i \le t \land x1 \le x_i \le x2\land y1 \le y_i \le y2$。后面两个差分一下可以得到形如：$a_i \le a\land b_i\le b\land c_i \le c$ 的条件。

对于点，转化后后两个条件变成了：$b_i \ge b\land c_i \ge c$。

那么就是一个三维偏序问题了。维护出每个操作时刻的新增贡献，然后前缀和即可。时间复杂度 $O(n\log^2 n)$。
