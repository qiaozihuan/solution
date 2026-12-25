# Pro
寻找一个数列 $x_1,x_2,\cdots,x_n$，单调递增，使得

$$\sum_{i=1}^n\dfrac{1}{x_i}=\dfrac{a}{b}$$。

你需要保证 $n$ 最小的情况下，$x_n$ 最小。
# Sol
## Subtask #0
如果只需要练习 IDDFS，拿完 Subtask #0 的分即可。

---
我们会发现，本题如果直接搜索，会导致深度和宽度同时无法搜索，因为一个是无限大，一个高达 $10^7$。

对于深度无法搜索，考虑迭代加深。

对于宽度无法搜索，考虑推式子：
- 对于 $i$ 这个位置，取得最小值应该是 $x_{i-1}+1$，这样才能保证单调递增。
- 对于 $i$ 这个位置，取得最大值时，要保证有解，需要保证 $\sum_{j=i}^n\dfrac{1}{x_j}\le\dfrac{a'}{b'}$，可以假设后面所有的数都是 $x$，那么 $\dfrac{n-i+1}{x}\le\frac{a'}{b'}$，即 $b'(n-i+1)\le a'x$。

那么现在获得 100 分 TLE 不有手就行？

```cpp
int nw[114514],ans[114514],cnt,cans=10000000,hasans;
// 当前答案的xi,最优的xi,多少层,最优答案最大xi,是否存在答案
int gcd(int a,int b){return (b==0?a:gcd(b,a%b));} // 求gcd(a,b)
int cmp(int a,int b,int c,int d){return a*d<b*c;} // 如果a/b<c/d返回1
void dfs(int a,int b,int dep,int begin)
{
    if(dep>cnt) return;
	if(a<0||b<0) return;
	if(dep==cnt) // 写法有些抽象,dep从0开始
		if(a==1&&b>=begin&&b<=inf) // 最后一个不需要枚举,见 subtask #1 优化
		{
			if(b<cans) // 更新答案
			{
				cans=b;
				for(int i=1;i<=cnt;i++) ans[i]=nw[i];
				ans[cnt+1]=b;
				hasans=1;
			}
		}
		else return;
	for(int i=begin;i<=inf;i++)
	{
		if(b*(cnt-dep+1)<=a*i) break; // 限制宽度max
        if(cmp(a,b,1,i)) continue;
        int fm=b*i,fz=a*i-b;
        int d=gcd(fm,fz);
        fm/=d,fz/=d; // 约分
		nw[dep+1]=i;
		dfs(fz,fm,dep+1,i+1); // i+1为宽度min
	}
}
```
如果你 90pts 但找不出错误，那我问你，你开 long long 了吗？
## Subtask #1
考虑剪枝。

首先考虑减哪里。

显然，最后两层不但好算，而且时间消耗大（每次会回溯几次）

考虑对后两层优化：

1. $dep=cnt$，此时只需要判断 $\frac{a}{b}$ 是否合法（即 $a=1$ 且 $b$ 在上面代码中的 $\text{[begin,inf]}$ 中）即可。
2. $dep=cnt-1$，则 $\dfrac{1}{x_{n-1}}+\dfrac{1}{x_n}=\dfrac{a'}{b'}(x_{n-1}<x_n)$。  
   那么 $\dfrac{x_{n-1}+x_n}{x_{n-1}x_n}=\dfrac{a'}{b'}$，因为 $a',b'$ 互质，所以 $\begin{cases}x_{n-1}+x_n=ka'\\x_{n-1}x_n=kb'\end{cases}$  
   解一下：$\begin{cases}x_{n-1}=\dfrac{ka'-\sqrt{(ka')^2-4kb'}}{2}\\x_n=\dfrac{ka'+\sqrt{(ka')^2-4kb'}}{2}\end{cases}$  
   判断 $k$ 何时成立：
   - 首先，$\Delta=(ka')^2-4kb'$，因为必然有解，所以 $\Delta\ge0$，即 $(ka')^2\ge 4kb'$；
   - 舍掉 $\Delta=0$ 的情况，不然 $x_{n-1}=x_n$。
   - 那么 $k> \dfrac{4b'}{a'^2}$；
   - 因为 $ka'=x_{n-1}+x_n\le 2x_n\le 2\text{inf}$，$kb'=x_{n-1}x_n\le x_n^2\le \text{inf}^2$；
   - 所以 $k\le \dfrac{2\text{inf}}{a'}$ 且 $k\le\dfrac{\text{inf}^2}{b'}$；
   - 结论：
     $$\dfrac{4b'}{a'^2}<k\le \min\left\{\dfrac{2\text{inf}}{a'},\dfrac{\text{inf}^2}{b'}\right\}$$
   - 最后再说一下，$\begin{cases}x_{n-1}=\dfrac{ka'-\sqrt\Delta}{2}\\x_n=\dfrac{ka'+\sqrt\Delta}{2}\end{cases}$，其中 $\Delta=(ka')^2-4kb'$。
3. 其实，$\text{inf}$ 每次可以设为当前答案的 $x_n$，因为想要当前答案更优，当前的数无论如何也要小于 $x_n$。

加上了这些优化，我们就可以 AC 了。

时间复杂度 $O(\text{玄学})$。
# Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int inf=10000000;
int nw[114514],ans[114514],cnt,cans=inf,hasans,last;
int gcd(int a,int b){return (b==0?a:gcd(b,a%b));}
int cmp(int a,int b,int c,int d){return a*d<b*c;}
void dfs(int a,int b,int dep,int begin)
{
    if(dep>cnt) return;
	if(a<=0||b<=0) return;
	if(dep==cnt)
	{
		if(a==1&&b>=begin&&b<=inf)
		{
			if(b<cans||ans[1]==0)
			{
				cans=b;
				inf=b; // 优化 3
				for(int i=1;i<=cnt;i++) ans[i]=nw[i];
				ans[cnt+1]=b;
				hasans=1;
			}
			return ;
		}
		else return;
	}
	if(dep==cnt-1) // 第二个优化
	{
		for(int k=(int)ceil(4.0*b/a/a);k<=min(2*inf/a,inf*inf/b);k++)
        // 枚举 k,k∈(4b/a^2,min(2inf/a,inf^2/b)]
		{
			int delta=k*k*a*a-4*k*b;
			int selta=sqrt(delta); // selta^2=delta
			if(delta==selta*selta&&delta!=0&&!((k*a-selta)&1))
			{
				nw[dep+1]=(k*a-selta)/2;
				dfs(1,(k*a+selta)/2,dep+1,0); // 这里偷了个懒
				return;
			}
		}
		return ;
	}
	for(int i=begin;i<=inf;i++)
	{
		if(b*(cnt-dep+1)<=a*i) break;
        if(cmp(a,b,1,i)) continue;
        int fm=b*i,fz=a*i-b;
        int d=gcd(fm,fz);
        fm/=d,fz/=d;
		nw[dep+1]=i;
		dfs(fz,fm,dep+1,i+1);
	}
}
signed main()
{
	int a,b;
	cin>>a>>b;
	while(1)
	{
        dfs(a,b,0,1);
        if(hasans)
        {
            sort(ans+1,ans+cnt+2);
            for(int i=1;i<=cnt+1;i++) cout<<ans[i]<<' ';
            exit(0);
        }
		cnt++;
	}
	return 0;
}
```
# Update
2025/6/1：发现挂了一个小错误，过不了 `2 3`，立刻修改，谢罪。
