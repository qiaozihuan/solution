- 话说俺最近的题解咋都没有审核啊。
- 算了这只是个人笔记，提交题解只是进一步检验而已。

#### 题意

- [题目链接](https://www.luogu.com.cn/problem/P7603)。
- 从前有一群鬼，他们喜欢数论，因此是**魔鬼**。
- 鬼屋编号为 $1$ 到 $n$。
- 有 $m$ 个操作：
- $0\ x\ y$，以 $x$ 为质因数的房子都加上 $y$ 次闹鬼。
- $1\ x\ y$，一个监控器被安装，当以 $x$ 为质因数的房子的（在安装后）闹鬼次数总和达到或超过 $y$，这个监控器会立刻报警。
- 对于每个 $0$ 操作输出操作触发的警报器。
- 可恶的**数论魔鬼**不允许我们离线进行操作，因此这题强制在线。
- $1<x\le n,m\le 10^5$，$0\le y<2^{32}$。

#### 分析

- 有句话说得好：要用 **魔鬼** 来打败 **魔鬼**，这提示我们使用 **数论魔鬼** 的方式来思考。
- 作者可能会提到一些有趣的结论并且没有加上它的证明，因为作者要用 **魔鬼** 打败 **魔鬼**，如果感兴趣也可以对作者的文章进行评论~~或者不让题解过审~~。
- 首先观察到这一点：质因子很少啊！我们知道平均每个数的不同质因子 $\omega(n)$ 是 $O(\ln\ln n)$ 级别的，最特别的不超过 $O(\ln n/\ln\ln n)$ 级别（更具体化地，在 $10^5$ 内这个数字不会超过 $6$ 因为 $2\times 3\times 5 \times 7\times 11\times 13\times 17=510510$），埃拉托斯特尼筛法 $O(n\ln\ln n)$ 筛出每个数的质因子之后（这题空间大可以直接存），插入操作是平凡的。
- 但问题是查询操作怎么办？
- 这是一个有趣的地方，鸽巢原理：如果 $\sum_{i=1}^nx_i\ge y$，那么一定有 $\max_{i=1}^nx_i\ge \lceil y/n\rceil$（这里增强了原定理来适应变量取整数的情况）。
- 那特别地，我们对于每个警报器阈值 $y$，对于它的因子个数 $\omega(x)$，对于它的每个质因子 $p$ 都设下阈值 $\lceil y/\omega(x)\rceil$，它的复杂度会如何呢？
- 不难发现触发有可能是真的，有可能并没有效果，但是容易发现对所有没有效果的情况，警报器阈值都会减小 $1/\omega(x)$，所以假警报的次数不会太多，可以从容更新。
- 因为我们还要使用数据结构维护警报（多一个 $\log$），最坏的时间复杂度不会超过：

$$O(n\ln\ln n+m\omega(x)\log_{\omega(x)/(\omega(x)-1
)}y\log n)$$

- 将 $\omega(x)=O(\ln n/\ln\ln n)$ 带入可得。

$$O(n\ln\ln n+m\frac{\ln y\cdot \ln n\cdot \log n}{(\ln\ln n)^2-\ln\ln n\cdot \ln(\ln n-\ln\ln n)})$$

- 值得一提的是，通过一些有趣的手段可以得到一个清晰一点的界（不完全是上式转移得到）：

$$O(n\ln\ln n+m\frac{\ln y\cdot \ln^3 n}{(\ln\ln n)^2})$$

- 本人也不对此复杂度做出分析，反正在测试数据中肯定会给你卡到这个复杂度的，方法是给 $99884$ 个 $1\ 30030\ 2^{32}-1$，再在后面的 $116$ 个数中（可以证明，存在一种安排使得前 $115$ 个闹鬼事件都是假激发，复杂度 $6\times 116\times \log (99984)\times 99984=1.15\times 10^9$），所以可以做好卡常的准备了。
- 空间复杂度 $O(n\ln\ln n+m\omega(x))=O(n\ln\ln n+m\ln n/\ln\ln n)$ 是显然的。

#### 后记

我都退役这么久了现在一个[帖子](https://www.luogu.com.cn/discuss/779602)就把我干碎，没有自主创新必然被后人干碎，本人的几篇高赞题解（其实也不过四五个赞）就是被这样干碎的。

其实就是重复的触发警报可能把完全相同的预警器插入优先队列里面，出队列的时候把重复的元素删除即可，下面给出我的代码。

```cpp
//2021/12/27 18:57
#include<bits/stdc++.h>
using u32=unsigned;
using u64=u32 long long;
const u32 N=11e4;
using namespace std;
using noip=pair<u64,u32>;
u32 n,m,k=0,to[N],id[N],la=0;//上一个监控 
u64 num[N],val[N];
vector<u32>p[N],noi;//质因子 
vector<u64>bef[N];//询问（上一次更新）时质因子数目 
priority_queue<noip,vector<noip>,greater<noip> >q[N];//阈值， 来源 
priority_queue<u32,vector<u32>,greater<u32> >ccf;//更新的监控 
void watch(u32 x)
{
	u32 sz=p[id[x]].size();
	u64 dt=(val[x]+sz-1)/sz;
	for(u32 i=0;i<sz;++i)
	{
		u32 v=p[id[x]][i];
		bef[x][i]=num[v];
		q[v].push(make_pair(bef[x][i]+dt,x));
	}
}
void select(u32 x)
{
	u32 sz=p[id[x]].size();
	u64 sum=0;
	for(u32 i=0;i<sz;++i)
	{
		u32 v=p[id[x]][i];
		sum+=num[v]-bef[x][i];
	}
	if(sum>=val[x])
	{
		val[x]=0;
		if(noi.empty()||noi.back()!=x)
			noi.push_back(x);
		return;
	}
	val[x]-=sum;
	watch(x);
}
void check(u32 x)//x must be prime
{
	while(!q[x].empty())
	{
		auto it=q[x].top();
		if(it.first>num[x])break;
		if(val[it.second])ccf.push(it.second);
		while(!q[x].empty()&&q[x].top()==it)q[x].pop();//后 pop 
	}
}
int main()
{
	scanf("%u%u",&n,&m);
	for(u32 i=2;i<=n;++i)
		if(p[i].empty())
			for(u32 j=i;j<=n;j+=i)
				p[j].push_back(i);
	for(u32 i=0;i<m;++i)
	{
		u32 op,x,y;
		scanf("%u%u%u",&op,&x,&y);
		y^=k;
		if(!op)
		{
			u32 sz=p[x].size();
			for(u32 i=0;i<sz;++i)
			{
				u32 v=p[x][i];
				num[v]+=y;
				check(v);
			}
			while(!ccf.empty())
			{
				select(ccf.top());
				ccf.pop();
			}
			k=noi.size();
			printf("%u",k);
			for(u32 i=0;i<k;++i)
				printf(" %u",noi[i]);
			noi.clear();
			puts("");
		}
		else
		{
			++la;
			id[la]=x,val[la]=y;
			if(!y)ccf.push(la);
			bef[la].reserve(p[x].size());
			for(u32 i=0;i<p[x].size();++i)
				bef[la].push_back(0);
			watch(la);  
		}
	}
	return 0;
} 
//2021/12/28 16:07
```


#### 真·后记

- 顺带一提若这题允许离线就简单了，修改操作太少了，先把所有操作可持久化下去，然后对于每次查询二分查找首次冲突的警报即可。
- 时间复杂度 $O(n\ln\ln n+m\omega(x)\log m)$，空间复杂度同在线做法。

#### 真·真·后记

猜猜我是如何推导出这个时间复杂度的？

首先是两个可以搜索到的事实：

在 $1$ 到 $n$ 中，$\omega(n)$ 平均是 $\ln\ln n+O(1)$ 量级，最大是 $O(\frac{\ln n}{\ln\ln n})$ 量级。

$\ln(1+x)$ 的泰勒展开，$x-\frac12x^2+\frac13x^3-\frac14x^4+o(x^4)$。

所以 $\ln(\omega(x))-\ln(\omega(x)-1)=-\ln(1-\frac{1}{\omega(x)})=\frac1{\omega(x)}+\frac1{2\omega^2(x)}+\frac{1}{3\omega^3(x)}+o(\frac1{\omega^3(x)})$

原本的式子是：

$$n\ln\ln n+m\omega(x)\log_{\omega(x)/(\omega(x)-1
)}y\log n\sim n\ln\ln n+m\omega(x)\ln n\frac{\ln y}{\ln(\omega(x))-\ln(\omega(x)-1)}\sim n\ln\ln n+m\omega^2(x)\ln y$$

最终得到：

$$O(n\ln\ln n+m\frac{\ln^3n\ln y}{(\ln\ln n)^2})$$

这个复杂度。
