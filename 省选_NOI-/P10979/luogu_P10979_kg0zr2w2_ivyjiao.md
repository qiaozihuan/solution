前置知识：

- 弱化版：[P2365 任务安排](https://www.luogu.com.cn/problem/P2365)。

- 单调队列优化 DP，模板：[P1714 切蛋糕](https://www.luogu.com.cn/problem/P1714)。

- 一次函数的相关知识。

- 凸包的相关知识。

- 斜率优化 DP 是什么？为什么要用它？

我们知道，单调队列优化 DP 的一般形式如下：

$$dp_i=\min_{j=1}^{j<i}\{dp_j+a_i\}$$

优化这个东西的原理也很简单，我们显然可以把关于 $i$ 的所有元素全部摘到 $\min$ 外：

$$dp_i=\min_{j=1}^{j<i}\{dp_j\}+a_i$$

然后构造一个从队头到队尾越来越大的单调队列，，把之前的每个 $dp_i$ 塞进去，每次取队头的元素进行赋值，从 $O(n^2)$ 优化到 $O(n)$。

但是单调队列优化 DP 面对这种式子就无能为力了：

$$dp_i=\min_{j=1}^{j<i}\{dp_j+a_i\times a_j\}$$

我们发现，我们不可以把关于 $i$ 的所有元素全部摘到 $\min$ 外，普通的单调队列优化 DP 失效了，这时候就需要用到斜率优化 DP。

所谓斜率优化 DP，就是把原式化成：

$$y=kx+b$$

的形式，其中 $k,b$ 只有与 $j$ 无关的东西，$x,y$ 只有与 $j$ 有关的东西。然后单调队列优化 DP 维护斜率的信息（每个 $(x,y)$），根据题目需要选择维护上凸包（$\max$）或下凸包（$\min$）。

懒得画图了，下面的口述一下吧。

接下来借助本题来理解一下这个算法。

由弱化版 P2365 可得：

$$dp_i=\min_{j=1}^{j<i}\{dp_j+s_i\times (w_i-w_j)+s\times (w_n-w_j)\}$$

其中 $s_i=\sum_{j=1}^{j<i} t_i,w_i=\sum_{j=1}^{j<i} c_i$。

很明显本题有 $\min$，要维护下凸包。

接下来我们通过分析样例讲解维护下凸包的过程。

首先化简式子。

我们把式子中的 $\min$ 去掉：

$$dp_i=dp_j+s_i\times (w_i-w_j)+s\times (w_n-w_j)$$

拆括号：

$$dp_i=dp_j+s_i\times w_i-s_i\times w_j+s\times w_n-s\times w_j$$

移项：

$$dp_j = s_i\times w_j+s\times w_j+dp_i-s_i\times w_i-s\times w_n$$

$$dp_j~~~~=~~~~(s_i+s)~~~~\times~~~~ w_j~~~~+~~~~dp_i-s_i\times w_i-s\times w_n$$

得到 $y=kx+b$ 的形式。

然后我们把每个 $(x,y)$ 求出，用它们求出斜率 $k$，然后用现在的 $k$ 和这个 $k$ 依次比较，由于本题 $k$ 单调，所以不优就踢掉（$k$ 不单调时不行），队尾加入的时候也是不优就踢掉，最后维护出单调队列。

注意：

1. 单调队列中应有至少有两个点再求斜率，建议使用手写队列，判断条件应为 $head<tail$ 而非 $head\leq tail$。

2. 维护上或下凸包比较斜率 $k$ 时不要直接除，容易被卡，建议用 double。

代码：

```cpp
//s[i]=Σt[i], w[i]=Σc[i], dp[i] = min(dp[j]+s[i]*(w[i]-w[j])+s*(w[n]-w[j]))
//dp[i] = dp[j]+s[i]*(w[i]-w[j])+s*(w[n]-w[j])
//dp[i] = dp[j]+s[i]*w[i]-s[i]*w[j]+s*w[n]-s*w[j]
//dp[i] = dp[j]+s[i]*w[i]-s[i]*w[j]+s*w[n]-s*w[j]
//dp[j] = s[i]*w[j]+s*w[j] + dp[i]-s[i]*w[i]-s*w[n]
//dp[j] = (s[i]+s) *w[j] + dp[i]-s[i]*w[i]-s*w[n]
//   y  =    k     *  x  +          b
//启动！
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,s,t[200001],c[200001],sum[200001],w[200001],dp[200001],q[200001];
int X(int j){
	return w[j];
}
int Y(int j){
	return dp[j];
}
double query(int i,int j){
	return 1.0*(Y(j)-Y(i))/(X(j)-X(i));
}
signed main(){
	cin>>n>>s;
	for(int i=1;i<=n;i++){
        cin>>t[i]>>c[i];
        sum[i]=sum[i-1]+t[i];
        w[i]=w[i-1]+c[i];
    }
    int h=0,t=0;
	for(int i=1;i<=n;i++){
		while(h<t&&query(q[h],q[h+1])<=sum[i]+s) h++;
		dp[i]=dp[q[h]]+sum[i]*(w[i]-w[q[h]])+s*(w[n]-w[q[h]]);
		while(h<t&&query(q[t-1],i)<=query(q[t-1],q[t])) t--;
		q[++t]=i;
	}
	cout<<dp[n];
}
```
