本文章遵守知识共享协议 CC-BY-NC-SA，同步发表于洛谷题解区，转载时须在文章的任一位置附上原文链接和作者署名（rickyxrc）。推荐在[我的个人博客](https://blog.rickyxrc.cc)阅读。

## 题面大意

有 $n$ 个点，每个点有一定量（$p_i$）的物资，现在要选择一些点，将所有物资通过**向右移动**的方式汇集到这些点中，选择点和向右移动单位物资均有代价，求最小代价。

## 解题思路

我们首先想一个 $O(n^2)$ 的 dp 式子。

注意到如下基本事实：若一个点建立了仓库，则前面的没有运输进仓库的点都会运输到这里，所以每个仓库的覆盖范围是一定的。

我们定义 $f_i$ 为前 $i$ 个地点的物品都能被安置，且 $i$ 号点是最后一个仓库时的最小花费。

则我们可以得到（下文中的 $d$ 指的是题目中的 $x$，即距离）：

$$\begin{aligned}f_i &= \min_{j\in[0,i)}\{f_j+c_i+\sum_{k\in[j+1,i)}p_k(d_i-d_k)\} \\ &= \min_{j\in[0,i)}\{f_j+c_i+d_i\sum_{k\in[j+1,i)}p_k-\sum_{k\in[j+1,i)}p_k\cdot d_k\}\end{aligned}$$
我们定义 $q_i = \sum_{j \in [1,i]}p_j,r_i = \sum_{j \in [1,i]}d_j\cdot p_j$，则上面的式子就变成了这样：

$$\begin{aligned}f_i &= \min_{j\in[0,i)}\{f_j+c_i+d_i(q_i-q_j)-r_i+r_j\}\end{aligned}$$
这个基本就是斜率优化的板子了，我们假定存在 $u,v\in [0,i)$ 且 $u<v$，同时 $v$ 优于 $u$（即选 $v$ 转移 $f$ 比选 $u$ 更大），那么我们就能列出不等式：

$$\begin{aligned}f_u+c_i+d_i(q_i-q_u)-r_i+r_u &\le f_v+c_i+d_i(q_i-q_v)-r_i+r_v \\ f_u+c_i+d_iq_i-d_iq_u-r_i+r_u &\le f_v+c_i+d_iq_i-d_iq_v-r_i+r_v \\ f_u+d_iq_i-d_iq_u+r_u &\le f_v+d_iq_i-d_iq_v+r_v \\ (f_u-r_u) - (f_v-r_v) &\le (q_u-q_v)d_i \\ \dfrac{(f_u-r_u) - (f_v-r_v)}{q_u-q_v} &\le d_i \\ \dfrac{(f_v-r_v) - (f_u-r_u)}{q_v-q_u} &\le d_i\end{aligned}$$
于是我们将问题抽象如下：平面上有 $n$ 个点，坐标为 $(q_i,f_i+r_i)$，若对于 $u<v$ 的两点，满足两点的斜率小于 $d_i$，则选择右侧的点是更优的。

这里可以用凸壳维护，因为不在凸壳上的点一定劣于凸壳上的点，下面是具体原因：

我们假设有 $u,v,w$ 三点，满足 $u < v < w$，且 $u,w$ 在凸壳上，$v$ 在凸壳以内。

假如此时 $u$ 优于 $w$，则有 $k_{uw} < k_{u,v},k_{uw} \le di$，结合几何相关知识得 $k_{vw} \le k_{uv}$ 此时 $w$ 优于 $v$，所以 $v$ 对答案没有贡献。

配上一张很丑的图示：

![](https://cdn.luogu.com.cn/upload/image_hosting/exhik42m.png)

假如此时 $u$ 劣于 $w$，则同样有 $k_{uw} < k_{u,v},k_{uw} \le di,k_{uv} \ge k_{uw}$ 此时 $w$ 劣于 $u$，同时 $v$ 劣于 $u$，$v$ 对答案同样没有贡献。

![](https://cdn.luogu.com.cn/upload/image_hosting/7l937y42.png)

综上，$v$ 对答案是没有贡献的，所以我们可以维护一个下凸壳，因为凸壳上的斜率单调递增，所以可以在上面二分最优决策点。

但这题有更好的性质：$d_i$ 单调递增，所以我们可以直接维护一个单调队列代表凸壳上边的斜率，在查找时直接弹出队尾斜率不合法的点即可，因为队尾若不合法，接下来也不可能合法。

还有一个要注意的点（hack 数据），就是 $p_i$ 等于 $0$ 的情况，若末尾有连续的 $p_i=0$，取其 $f$ 值的最小值即可。

代码不长，重在理解。

```cpp nums
#include<stdio.h>

typedef long long i64;
const int maxn = 1.2e6;

int n;

i64 d[maxn],p[maxn],c[maxn],f[maxn],q[maxn],r[maxn];

i64 min(i64 a,i64 b){ return a<b?a:b;}

i64 decx (int index)   { return q[index];}
i64 decy (int index)   { return f[index]+r[index];}
i64 maked(int i,int u) { return f[u] + d[i] * (q[i] - q[u]) - r[i] + r[u] + c[i];}

// back -> . . . . . . . . . <- front 
int que[maxn],vfront,vback;
int  size     ()      { return vfront-vback;}
int  front    ()      { return que[vfront-1];}
int  front2   ()      { return que[vfront-2];}
int  back     ()      { return que[vback];}
int  back2    ()      { return que[vback+1];}
void push     (int v) { que[vfront++]=v;}
void pop_front()      { vfront--;}
void pop_back ()      { vback++;}

int main(){
	scanf("%d",&n);

	for(int i=1;i<=n;i++)
		scanf("%lld%lld%lld",d+i,p+i,c+i);

	for(int i=1;i<=n;i++) q[i] = p[i] + q[i-1];
	for(int i=1;i<=n;i++) r[i] = d[i] * p[i] + r[i-1];

	push(0);

	for(int i=1;i<=n;i++){
		while(
			size()>=2 and
			(decy(back2())-decy(back()))
				<= d[i] * (decx(back2())-decx(back()))
		)
			pop_back();
		f[i] = maked(i,back());
		while(
			size()>=2 and
			(decy(front())-decy(front2())) * (decx(i)-decx(front()))
				>= (decy(i)-decy(front())) * (decx(front()) - decx(front2()))
		)
			pop_front();
		push(i);
	}
	
	i64 ans = f[n];

	int x=n;
	while(p[x]==0)
		x--,ans=min(ans,f[x]);

	printf("%lld",ans);

	return 0;
}
```
