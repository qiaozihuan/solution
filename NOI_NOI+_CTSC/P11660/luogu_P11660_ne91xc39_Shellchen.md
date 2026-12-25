分块入门题。

注意到 $b\le 500$，而将 $a$ 对 $b$ 取模是没有影响的，因此考虑对于每块预处理对于任意 $a,b$ 的答案，散块暴力即可。

对于每块，枚举 $b$，对于块内的每个 $i$，考虑 $a$ 满足什么条件时，$B_i=B_{i-1}$。下面令 $x=\min(A_i,A_{i-1})$，$y=\max(A_i,A_{i-1})$，分类讨论：

- 若 $x=y$：显然 $a$ 为任何值均可。
- 若 $y-x \ge b$：显然不可能有任何贡献。
- 否则若 $\lfloor\frac xb\rfloor=\lfloor\frac yb\rfloor$：容易发现，令 $x_b=b-x\bmod b$，$y_b=b-x\bmod b$，则 $a\ge x_b$ 时 $\lfloor\frac xb\rfloor$ 会增加 $1$，$a\ge y_b$ 时 $\lfloor\frac yb\rfloor$ 会增加 $1$。因此 $a\in[0,y_b)\cup[x_b,b)$ 时会产生 $1$ 的贡献。
- 否则显然有 $\lfloor\frac xb\rfloor+1=\lfloor\frac yb\rfloor$。令 $x_b,y_b$ 与上面意义相同，则 $a\in[x_b,y_b)$ 时会产生 $1$ 的贡献。

注意到这相当于先进行若干次区间加 $1$，再进行若干次区间查询。因此使用差分预处理即可。

可能会略微卡常，并且注意预处理出来的东西要用 `short` 存。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
#define pb emplace_back
const int N=1e6+10,mod=998244353;
const int B=316;
int f[N];
short cc[410][510][510];
int d[510];
#define li(x) (((x)-1)*B+1)
#define ri(x) min((x)*B,n)
#define bid(x) ((x-1)/B+1)
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>f[i];
	int bs=bid(n);
	for(int i=1;i<=bs;i++)
	{
		int l=li(i),r=ri(i);
		for(int b=1;b<=500;b++) 
		{
			for(int j=l;j<=r;j++)
			{
				int x=f[j-1],y=f[j];
				if(x>y) swap(x,y);
				if(x==y)
				{
					d[0]++;
					continue;
				}
				if(y-x>=b) continue;
				if(x/b!=y/b)
				{
					int ll=b-x%b,rr=b-y%b;
					d[ll]++,d[rr]--;
					continue;
				}
				int ll=b-y%b,rr=b-x%b;
				d[0]++,d[ll]--,d[rr]++;
			}
			for(int a=1;a<b;a++) d[a]+=d[a-1];
			for(int a=0;a<b;a++) cc[i][b][a]=d[a],d[a]=0;
			d[b]=0;
		}
	}
	int la=0;
	while(m--)
	{
		int l,r,a,b;
		cin>>l>>r>>a>>b;
		l^=la,r^=la,a^=la,b^=la;
		a%=b;
		if(bid(l)==bid(r))
		{
			int s=0;
			for(int i=l+1;i<=r;i++) if((f[i-1]+a)/b==(f[i]+a)/b) s++;
			cout<<s<<'\n';
			la=s;
			continue;
		}
		int fl=ri(bid(l));
		int s=0;
		for(int i=l+1;i<=fl;i++) if((f[i-1]+a)/b==(f[i]+a)/b) s++;
		int fr=li(bid(r));
		for(int i=fr;i<=r;i++) if((f[i-1]+a)/b==(f[i]+a)/b) s++;
		for(int i=bid(l)+1;i<bid(r);i++) s+=cc[i][b][a];
		cout<<s<<'\n';
		la=s;
	}
	return 0;
}
```
:::
