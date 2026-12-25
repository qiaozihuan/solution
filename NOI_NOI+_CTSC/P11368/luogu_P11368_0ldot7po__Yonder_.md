简单题。

令 $a_{t,i}$ 表示第 $t$ 个时刻位置 $i$ 上的值，$s_{t,i}=\max\limits_{k=1}^ia_{t,k}$。

那么答案为 $\sum\limits_{t'=1}^{t}\sum\limits^x_{i=1}s_{t',i}$。

对 $i$ 扫描线维护每个 $t$ 的 $s_{t,i}$，用吉司机线段树维护区间历史和即可。

关于区间历史和的维护：

设位置 $i$ 的历史和为 $h_i$，当前操作需要该位置加 $d$。

定义 $c_i=h_i-t\times a_i$。

则 $c_i=h_i+a_i+d-(t+1)(a_i+d)=h_i-t\times a_i-t\times d=c_i'-t\times d$。

$a_i,c_i$ 分开维护即可，时间复杂度 $O(n\log n)$。
