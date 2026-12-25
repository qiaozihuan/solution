## 题意简述
已知 $a,b$，求出一个单调递增的数列 $x_1,x_2,\dots,x_n$，使得 $\displaystyle \sum_{i=1}^{n}\frac{1}{x_i}=\frac{a}{b}$，且需要保证在 $n$ 最小的前提下 $x_n$ 最小。
## 算法分析
首先考虑进行 DFS 或 BFS。若 DFS，搜索树的深度难以估计，可能在错误的路径上一直走到 TLE；若 BFS，搜索树的宽度太大，状态难以储存，直接 MLE。

考虑 [IDS（迭代加深搜索）](https://oi-wiki.org/search/iterative/)，从小到大枚举树的深度，且每层的分母严格递增。

接下来进行剪枝，设当前限制树的深度为 $lim$，进行到 $dep$ 层时剩余分数之和为 $\displaystyle\frac{a}{b}$，当前枚举的分母为 $i$。考虑 $i$ 的下界，显然 $\displaystyle\frac{a}{b}\ge\frac{1}{i}$，即 $\displaystyle i\ge\frac{b}{a}$；考虑 $i$ 的上界，因为后面选的分数一定小于当前选的，所以必须满足 $\displaystyle(lim-dep+1)\cdot\frac{1}{i}>\frac{a}{b}$，即 $\displaystyle i<\frac{b\cdot(lim-dep+1)}{a}$。

综上，$i\in\left[\displaystyle\frac{a}{b},\lfloor\frac{b\cdot(lim-dep+1)}{a}\rfloor\right]$。

然而仅仅如此后面的测试点会 TLE。考虑到最后两层状态很多，要进行单独枚举。设选的最小的两个分数从大到小分别为 $\displaystyle\frac{1}{x},\frac{1}{y}$，且 $\displaystyle\frac{1}{x}+\frac{1}{y}=\frac{a}{b}$，通分得 $\displaystyle\frac{x+y}{xy}=\frac{a}{b}$。可以设 $\begin{cases}x+y=ka\\xy=kb\end{cases}$，分别消去 $y,x$ 得 $\begin{cases}x^2-akx+bk=0\\y^2-aky+by=0\end{cases}$，即 $x,y$ 是关于 $t$ 的方程 $t^2-akt+bk=0$ 的 $2$ 个不等正整数根，则判别式 $\Delta=a^2k^2-4bk>0$，且两根为 $\begin{cases}\displaystyle x=\frac{ak-\sqrt{\Delta}}{2}\\\displaystyle y=\frac{ak+\sqrt{\Delta}}{2}\end{cases}$。可以看出由于 $x,y,a,b$ 均为整数，所以 $k$ 也一定是整数，考虑枚举 $k$。

由 $a^2k^2-4bk>0$ 得，$k$ 的下界为 $\displaystyle k\ge\lfloor\frac{4b}{a^2}\rfloor+1$。考虑 $k$ 的上界，设 $maxn=1\times10^7（题面约束的最大分母）$，则 
$$
\displaystyle\begin{cases}x<y<maxn\\x,y\in \mathbb Z\end{cases}\\\Rightarrow \begin{cases}ka=x+y<2y<2maxn\\kb=xy<maxn(maxn-1)\end{cases}\\\Rightarrow \begin{cases}
k<\displaystyle\frac{2maxn}{a}\\\displaystyle k<\frac{maxn(maxn-1)}{b}\end{cases}\\\Rightarrow 
k<\displaystyle \min(\frac{2maxn}{a},\frac{maxn(maxn-1)}{b})
$$

综上，$k\in\left[\displaystyle \lfloor\frac{4b}{a^2}\rfloor+1,\lfloor\min(\frac{2maxn}{a},\frac{maxn(maxn-1)}{b}\rfloor\right]$

要保证 $x,y$ 是整数，需验证 $\Delta$ 是完全平方数，在此情况下，还需 $2|ak+\sqrt{\Delta}$，由于 $\sqrt{\Delta}$ 与 $\Delta$ 同奇偶，则需 $ak$ 与 $a^2k^2-4bk$ 同奇偶，显然成立，故无需另外判断奇偶性。

记 $\displaystyle y=f(k)=\frac{ak+\sqrt{k(a^2k-4b)}}{2}$，显然 $f(k)$ 单调递增。故当 $y>maxn$，$y$ 不小于已有最优答案中的最大分母，或在此层循环中已经找到答案时，都可直接 `break`。

实现上，依次枚举整数 $k$ 计算 $x,y$ 是否符合条件即可。

另外，进行分数减法的过程中分母可能较大，需要开 `long long`。
## Code
```cpp
#include<bits/stdc++.h>
#define ll long long
const int N=11;
const ll maxn=1e7;//题面约束的最大分母
ll a,b,st[N],ans[N],lim;//st[]：DFS过程中存放路径的栈；ans[]：存放最优路径；lim：枚举的最大深度
bool fl;//fl：判断是否已有可行答案
using namespace std;
ll gcd(ll a,ll b)//求最大公约数
{
	return b==0?a:gcd(b,a%b);
}
void dfs(ll a,ll b,ll dep)//a,b：当前剩余分数之和的分子和分母；dep：当前到达树的深度
{
	if(dep>lim)//若超出最大深度则退出
		return;
	if(dep==lim-1)//若仅剩2个最小分数
	{
		ll uplim=min(2*maxn/a,maxn*(maxn-1)/b);//k的上界
		for(ll k=4*b/a/a+1;k<=uplim;++k)
		{
			ll d=a*a*k*k-4*b*k,s=sqrt(d),x=(a*k-s)/2,y=(a*k+s)/2;
			if(y>maxn||(fl&&y>=ans[lim]))//不可行或不优直接退出
				break;
			if(s*s!=d||x<=st[dep-1])//d不是完全平方数或x不比上层分母大跳过此轮循环
				continue;
			st[dep]=x;st[lim]=y;
			for(ll i=1;i<=lim;++i)//记录答案
				ans[i]=st[i];
			fl=1;
			break;
		}
		return;
	}
	if(a==1&&b>st[dep-1])//刚好剩下1/b且b比上层的分母大
	{
		st[dep]=b;
		if(!fl||b<ans[lim])//若第一次找到答案或比先前答案更优则记录
			for(int i=1;i<=dep;++i)
				ans[i]=st[i];
		fl=1;
		return;
	}
	ll l=max(b/a,st[dep-1]+1);
	ll r=min(maxn,b/a*(lim-dep+1));
	if(fl&&ans[lim]<=r)//若上界不比先前最优答案的最大分母小则紧缩上界
		r=ans[lim]-1;
	if(fl&&ans[lim]<=l)//若下界不比先前最优答案的最大分母小则退出
		return;
	for(ll i=l;i<=r;++i)//枚举此层分母并对剩余分数之和进行减法运算
	{
		st[dep]=i;
		ll aa=a*i-b,bb=b*i;//a/b-1/i通分后的分子和分母
		ll c=gcd(aa,bb);
		dfs(aa/c,bb/c,dep+1);
	}
	return;
}
int main()
{
	scanf("%lld%lld",&a,&b);
	ll c=gcd(a,b);
	a/=c;b/=c;
	st[0]=1;//初始化st[0]以防与st[1]比较时出现问题
	for(lim=1;;++lim)
	{
		dfs(a,b,1);
		if(fl)//若已找到答案则输出并结束程序
		{
			for(int i=1;i<=lim;++i)
				printf("%lld ",ans[i]);
			exit(0);	
		}
	}
	return 0;
}
```
