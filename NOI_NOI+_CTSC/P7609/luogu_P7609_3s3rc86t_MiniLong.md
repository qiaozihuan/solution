### P7609

[题目链接](https://www.luogu.com.cn/problem/P7609)

输的充要条件是异或和为 $0$，就是每个位置有偶数个 $1$。总和为 $n$，且每个数有上界，考虑数位dp。设 $f_{i,st,j}$ 为从最高到 $i$ 这一位，一直顶着上界的还有 $st$ 这些数，且前面退位到有 $j$ 个 $2^i$。显然最后这个 $j$ 要为 $0$，但每次因为最多 $j \leftarrow 2j-m$，所以 $j$ 的上界是 $2m-1$。转移枚举 $st$ 的子集 $st'$，有 $f_{i,st,j} \binom{\sum\limits_{x\notin st}[a_{x,i} =1]}{t-\sum\limits_{x\in st'} [a_{x,i}=1]} [\forall x\in st ,x\notin st',a_{x,i}=1] \to f_{i-1,st',2j+[n_{i-1}=1]-t}$，最后用总方案数（容斥可得）减去就行。复杂度为 $\Theta(3^m m^2 \log n)$，但是显然跑不满。
