首先将 $a_{i}$ 变为离开 Lower Bytown 的时间。

考虑到操作序列一定是：

- 让一些火车到 Upper Bytown，然后再回到 Lower Bytown，即按时间排序后将火车分为若干段。

启示我们 $dp$，不妨记 $f_{i}$ 为第 $i$ 辆列车是当前这一段的结尾，枚举上一段的结尾 $j$，转移有：
$$
f_{i}=\min\limits_{j=0}^{i-1} \max(a_i,f_{j}+i-j-1) +2\times s+i-j-1
$$
$\max$ 的部分不好确定，不妨让每一部分只含有与本身相关的变量，因此转移时可转化为：
$$
f_{i}=\min\limits_{j=0}^{i-1} \max(a_i-i+1,f_j-j)+2\times s+2\times i-j-2
$$
$f_{j}-j$ 是单调递增的的，即 $f_{j+1}-(j+1) \ge f_{j}-j \Leftrightarrow f_{j+1}\ge f_{j}+1$，这里有 $f_{j+1}\ge f_{j}+2$，因为每个列车发车时间至少间隔 $2$，显然满足条件。

所以考虑二分出决策点 $k$ 满足 $f_{k}-k \le a_{i}-i+1$，转移变成：
$$
f_{i}=\min(\min\limits_{j=0}^{k} a_i+i-1+2\times s-j,\min\limits_{j=k+1}^{i-1} f_{j}-2\times j +2\times s+2\times i+2)
$$
前者显然直接取 $j=k$，后者由于 $f_{j}-2\times j$ 是单调不降的，即 $f_{j+1}-2\times (j+1) \ge f_{j}-2\times j \Leftrightarrow f_{j+1}\ge f_{j}+2$，满足条件，所以直接取 $j=k+1$ 即可。

总复杂度是 $O(n\log n)$。
