**分析**

Ynoi 2024 第一道切掉的题，祭。

看到数据 $10^6$，时间 $12$ 秒，~~再结合 Ynoi 平时的风格~~，考虑带根号的算法。注意到本题 $x$ 相同的点与 $y$ 相同的点中两者必有一者不会太大，于是想到根号分治。如果 $x$ 相同的点数小于等于阈值 $B$，直接在输入的时候处理出权值和 $sum$，修改的时候暴力扫过去，查询时直接输出 $sum$；如果点数大于 $B$，开 $tag_x$ 表示横坐标为 $x$ 的点权值被改过 $tag_x$ 次，根据费马小定理，$tag_x$ 要对 $10^9+6$ 取模，再把这些点弄到另一个 vector 里面，查询时暴力对 vector 里的 $v_i^{tag_{x_i}}$ 求和即可。最后就是要让 $tag$ 数组初值设为 $1$，这样点数小于等于 $B$ 的 $y$ 查询时才不会影响 $sum$。阈值 $B$ 取 $3000$ 可过。

**AC Code**
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int B=3000;
const int N=1e6+10;
const int mod=1e9+7;
vector<pair<int,int>> v1[N];
vector<pair<int,int>> v2[N];
int x[N],y[N],v[N],tag[N],sum[N];
int qpow(int b,int p)
{
	int ret=1;
	while(p)
	{
		if(p&1) ret=ret*b%mod;
		b=b*b%mod;
		p>>=1;
	}
	return ret;
}
signed main()
{
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++) tag[i]=1;
	for(int i=1;i<=n;i++)
	{
		cin>>x[i]>>y[i]>>v[i];
		v1[x[i]].push_back({y[i],v[i]});
	}
	for(int i=1;i<=n;i++)
	{
		if(v1[x[i]].size()<=B) sum[y[i]]+=v[i],sum[y[i]]%=mod;
		else v2[y[i]].push_back({x[i],v[i]});
	}
	while(m--)
	{
		int opt,a;
		cin>>opt>>a;
		if(opt==1)
		{
			if(v1[a].size()<=B)
			{
				for(auto& [y,v]:v1[a])
				{
					sum[y]=(sum[y]-v+mod)%mod;
					v*=v;
					v%=mod;
					sum[y]=(sum[y]+v)%mod;
				}
			}
			else tag[a]*=2,tag[a]%=mod-1;
		}
		else
		{
			int ans=sum[a];
			for(auto& [x,v]:v2[a])
			{
				ans+=qpow(v,tag[x]);
				ans%=mod;
			}
			cout<<ans<<endl;
		}
	}
	return 0;
}
