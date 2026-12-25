> 选自 数据结构做题记录 **LIX**。


第二个操作可以看成是区间加与区间 chmax 的复合。于是只需要维护区间覆盖、区间加、区间 chmax 这三个操作就好了。

对于区间 chmax，我们用 segbeats 的套路，具体地说：

维护区间次小值 $\mathrm{sec}$ 和区间最小值 $\mathrm{mn}$，设 chmax 的值是 $v$。当当前区间完全包含询问区间时：
- $v\le \mathrm{mn}$：无事可做，直接返回；
- $\mathrm{mn}\lt v\lt \mathrm{sec}$：直接修改 $\mathrm{mn}$ 即可；
- $\mathrm{sec} \le v$：递归处理。

吉如一老师证明了这么做的时间复杂度是 $\Theta(m\log^2 n)$ 的。

区间加和区间 chmax 是平凡的。只需要再维护一个区间最小值的数量 $\mathrm{cnt}$，查询的时候就是查询 $\sum \mathrm{cnt}\cdot [\mathrm{mn}=0]$。

需要注意 tag 下传的顺序：先下传区间覆盖，再下传区间加，最后区间 chmax。区间覆盖之后要把区间加的 tag 清除掉。

似乎还有一种做法就是设 tag $(a,b)$ 为 $x\gets \max(x+a,b)$，然后注意到这个东西是满足结合律的。

[代码](https://www.luogu.com.cn/paste/65vpxyhs)。
