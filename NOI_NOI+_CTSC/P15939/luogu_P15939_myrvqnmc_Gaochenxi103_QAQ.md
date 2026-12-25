## 做法
首先认为 $O(nq)$ 的做法是好写的。

```cpp
int x=0,res=0;
for(int i=l;i<=r;i++)
{
    if(i%2==0)x=max(x-a[i],0LL);
    else
    {
        res+=(x+a[i])/k;
        x=(x+a[i])%k;
    }
}
```

令 $f_i$ 表示从 $i$ 开始。第一次触发 $x-a_i\le 0$，导致 $x\gets 0$ 的辣团子位置。特别的，如果 $i$ 是辣团子，$f_i=i+1$。

对于 $f_i$，相当于将 $[l,r]$ 划分成了很多个段。每个段 $[f_{x-1}+1,f_x]$ 的贡献就是 $\lfloor\frac{\sum_{i\in[f_{x-1}+1,f_x]}a_i\times(-1)^{i-1}}{k} \rfloor$，记为 $g_{f_{x-1}+1}$。特别的 $f_{x-1}+1$ 是辣团子的话，$g_{f_{x-1}+1}=0$。

处理 $[l,r]$ 的时候，每次找到 $f_i$。如果 $r\ge f_i$，$ans\gets g_i,l\gets f_i+1$，否则 $ans\gets \lfloor\frac{\sum_{j\in[i,r]}a_j\times(-1)^{j-1}}{k} \rfloor$，然后结束计算。

然后发现直接跑单次可以被卡到 $O(n)$。于是用倍增的处理，$f_{i,k}$，从 $i$ 开始向后 $2^k$ 个区间。处理出 $f_{i,k},g_{i,k}$ 就可以做到 $\log n$ 询问了。

::::info[使用 $f_{i,k}$ 和 $g_{j,k}$ 处理询问]
```cpp
while(T--)
{
    int l,r;cin>>l>>r;
    int ans=0;
    for(int j=19;j>=0;j--)
    {
        if(f[l][j]<=r)
        {
            ans+=g[l][j];
            l=f[l][j];
        }
    }
    if(l<=r) ans+=max(0LL,(p[r]-p[l-1])/k);
    cout<<ans<<"\n";
}
```
::::

那怎么计算 $f_{i,0},g_{i,0}$。后文的 $f_i,g_i$ 默认都是 $f_{i,0},g_{i,0}$。且辣团子的 $f_i,g_i$ 都是默认的，所以下述只讨论甜团子的计算方法。

首先处理出 $p_i$ 表示 $i$ 的前缀和。$\sum_{j\le i}a_j\times(-1)^{j-1}$。

对于甜团子 $i$ 找到第一个辣团子 $j$ 满足。

$$(p_{j-1}-p_{i-1})\bmod k\le a_j$$

将其写成等价形式。

$$(p_{j-1}\bmod k-p_{i-1}\bmod k+k)\bmod k\le a_j$$

然后讨论 $p_{j-1}\bmod k$ 和 $p_{i-1}\bmod k$ 的大小关系。

---


若 $p_{j-1}\bmod k\ge p_{i-1}\bmod k$。原不等式就等于。

$$p_{j-1}\bmod k-p_{i-1}\bmod k\le a_j$$

整理得 $p_{j-1}\bmod k-a_j\le p_{i-1}\bmod k$。

所以此时满足上述不等关系的 $i$，满足。

$$p_{j-1}\bmod k-a_j\le p_{i-1}\bmod k\le p_{j-1}\bmod k$$

---



若 $p_{j-1}\bmod k< p_{i-1}\bmod k$。原不等式就等于。

$$p_{j-1}\bmod k-p_{i-1}\bmod k+k\le a_j$$

整理得到。

$$p_{j-1}\bmod k-a_j+k\le p_{i-1}\bmod k$$

然后要同时满足 $p_{j-1}\bmod k< p_{i-1}\bmod k$。

于是。

$$\max(p_{j-1}\bmod k+1,p_{j-1}\bmod k-a_j+k)\le p_{i-1}\bmod k$$

---

相当于对于一个辣团子 $j$，找到 $i<j$ 且 $f_i$ 还没有计算出来的甜团子 $i$。将满足 $ p_{i-1}\bmod k\in[p_{j-1}\bmod k-a_j,p_{j-1}\bmod k]\cup[\max(p_{j-1}\bmod k+1,p_{j-1}\bmod k-a_j+k),+\infty)$ 的 $i$ 的 $f_i\gets j$。

用一个```set<pair<int,int>>s```维护前面还没有处理出 $f_i$ 的 $i$ 即可。

如果最后处理完所有的辣团子后还有```set```剩余的。$f_i=n+1$，特别的 $f_{n+1}=n+1$。

实现即可。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=1000000000000000000;
const int N=5e5+10;
int n,T,k,a[N],p[N],f[N][25],g[N][25];
set<pair<int,int> >s;
void stok(int l,int r,int fa)//将s中值域在[l,r]内的所有代表i的f[i]=fa 
{
	auto t=s.lower_bound({l,0});
	vector<pair<int,int> >G; 
	while(t!=s.end()&&(*t).first<=r)
	{
		f[(*t).second][0]=fa;
		g[(*t).second][0]=(p[fa-1]-p[(*t).second-1])/k;
		G.push_back(*t);
		t++;
	}
	for(auto v:G)s.erase(s.find(v));
	return ;
}
void init()
{
	for(int i=1;i<=n;i++)
	{
		p[i]=p[i-1];
		if(i%2)p[i]+=a[i];
		else p[i]-=a[i];
	}
	for(int i=1;i<=n;i++)
	{
		if(i%2)
		{
			s.insert({(p[i-1]%k+k)%k,i});
		}
		else
		{
			int T=(p[i-1]%k+k)%k;
			stok(T-a[i],T,i);
			stok(max(T+1,T+k-a[i]),inf,i);
			f[i][0]=i+1;
		}
	}
	while(s.size())
	{
		f[(*s.begin()).second][0]=n+1;
		g[(*s.begin()).second][0]=(p[n]-p[(*s.begin()).second-1])/k;
		s.erase(s.begin());
	}
	f[n+1][0]=n+1;
	for(int j=1;j<=19;j++)
	{
		for(int i=1;i<=n+1;i++)
		{
			f[i][j]=f[f[i][j-1]][j-1];
			g[i][j]=g[i][j-1]+g[f[i][j-1]][j-1];
		}
	}
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>T>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	init();
	while(T--)
	{
		int l,r;cin>>l>>r;
		int ans=0;
		for(int j=19;j>=0;j--)
		{
			if(f[l][j]<=r)
			{
				ans+=g[l][j];
				l=f[l][j];
			}
		}
		if(l<=r) ans+=max(0LL,(p[r]-p[l-1])/k);
		cout<<ans<<"\n";
	}
    return 0;
}
```
::::
