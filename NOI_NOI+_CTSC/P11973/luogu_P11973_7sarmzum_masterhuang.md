> 在一个环上有 $2n$ 个点，按照顺时针顺序编号为 $1,2,\cdots ,2n$。一共有 $n$ 个黑点和 $n$ 个白点。
>
> 我们画 $n$ 条线段连接环上的点，使其满足以下条件：
>
> - 每个点恰好是一条线段的端点。
> - 每条线段连接一个黑点和一个白点。
>
> 定义**相交数**为相交的线段对数。
>
> 给出每个点的颜色，计算 $n$ 条线段最大的相交数。
>
> $n\le 2\times 10^5$

一个匹配的两个端点会把整个圆周化为两个部分。

假设一个部分为 $w_1$ 个白点和 $b_1$ 个黑点，另一个部分是 $w_2$ 个白点和 $b_2$​ 个黑点。

![](https://dl2.img.timecdn.cn/2025/06/24/image.png)

则这条线最多和 $\min(w_1, b_2) + \min(w_2, b_1) = \min(w_1 + b_1, w_2 + b_2)=\text{dis}(x,y) - 1$ 条线相交。

其中 $w_1 + w_2 = b_1 + b_2 = n$，$\text{dis}$​​ 是环上两点的距离。

----

我们先做最大化 $\sum \text{dis}(b_i, w_i) - 1$​​，**下面会证这个上界能达到**。$\color{red}(*)$

考虑**把白点全部对称到环上对称的位置**，然后再计算距离 $\text{dis}(b_i,w_i')$。

则答案为 $\sum(n-1-\text{dis}(b_i,w_i'))$，于是要求 $\min \sum \text{dis}(b_i,w_i')$。

问题转化为：环上 $n$ 白点 $n$ 黑点，可能重合，两点匹配权值为环上最小距离，求最小权完美匹配。$\color{blue}(*)$

---

**为何要对称白点呢**？因为破环成链错误，方案权值更大，所以你要转成 $\min$​ 做。

具体的：

- 考虑首先一个方案一定能破环成链（答案被计算到）。

- 其次对于一个方案，如果你破环成链的时候破了不应该破的边，那么求的距离 $\text{dis}$ 一定更大，不影响答案。

---

于是你只需枚举破的位置，每次求链的答案即可。

然后转化为序列上的问题：$n$ 个白点，$n$ 个黑点在数轴上，求匹配距离最小值。

这东西经典结论：你按顺序排列 $a_1,\cdots,a_n;b_1,\cdots,b_n$，显然 $(a_1,b_1),\cdots,(a_n,b_n)$​ 匹配最小。

但是你要多次断边，就 ${\mathcal {O}}(n^2)$ 了。

这东西有个经典 **trick**：拆贡献到边。就是对每条边算对距离的贡献，而不是直接绝对值。

- 回到蓝色 $\color{blue}(*)$ 部分。

初始直接把黑白点从编号 $1$ 开始拍到序列上，黑点 $x$ 让 $c_x\gets c_x+1$，白点则 $c_x\gets c_x-1$​。

然后对 $c$ 前缀和，此时从 $1$ 开始的答案就是 $\sum\limits_{i=1}^{2n} \vert c_i\vert$。

- 循环左位移 $1$ 次，**前缀和数组**变成：$[c_2-c_1,\cdots,c_n-c_1,0]$。

- 循环左位移 $2$ 次，**前缀和数组**变成：$[c_3-c_2,\cdots,c_n-c_2,c_1-c_2,0]$​。
- 以此类推，循环位移 $k$ 次后，**答案**变成：$\sum\limits_{i=1}^{2n} \vert c_i-c_k\vert$。

这东西最小值是啥？显然取中位数，做完啦！

于是求解复杂度 ${\mathcal {O}}(n\log n)$，瓶颈在于排序。

---

考虑 $\color{red}(*)$ 部分为啥能取到呢？

考虑破环成链之后的匹配是长啥样的。如下图：

![](https://dl3.img.timecdn.cn/2025/06/24/image.png)

环上把白点，黑点依次拎出来，写成两个序列：$w_1,w_2,\cdots,w_n;b_1,b_2,\cdots,b_n$。

你每次匹配就初始匹配一组 $(w_x,w_y)$，然后 $(w_{x\bmod n+1},b_{y\bmod n+1}),\cdots,(w_{(x-1)\bmod n},w_{(y-1)\bmod n})$。

简单来说：把 $b$ 循环位移，然后和 $w$​ 依次匹配。

---

观察到这个证明就是简单的。

![](https://dl.img.timecdn.cn/2025/06/24/image.png)

考虑一组匹配（黑边），然后你从白点，黑点对循环位移过去，该跨过的相交的线段一定取到相交了（红色）。

特别的空的那些点本来就没有贡献，那么 $\min(w_1,b_2)+\min(b_1,w_2)$ 就显然能取到了。

虽然证明很冗长，但是代码其实很简单。

```cpp
//洛谷 P11973
//https://www.luogu.com.cn/problem/P11973
#include<bits/stdc++.h>
#define LL long long
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=4e5+5;
int n,m,a[N];LL s;string S;
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n>>S;
	S='@'+S;m=2*n;
	for(int i=1;i<=m;i++)
	{
		if(S[i]=='B') a[i]++;
		else a[(i+n-1)%m+1]--;
	}partial_sum(a+1,a+1+m,a+1);
	sort(a+1,a+1+m);s=(LL)n*(n-1);
	for(int i=1;i<=m;i++) s-=abs(a[i]-a[n]);
	return cout<<s/2,0;
}
```
