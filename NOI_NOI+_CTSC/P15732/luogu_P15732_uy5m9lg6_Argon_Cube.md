直接设 $f_{u}(x)$ 表示只考虑 $u$ 的子树，把 $A_u$ 改成 $x$ 的最小花费。显然有转移

$$f_u(x)=\min_{i+j=x}\{f_{2u}(i)+f_{2u+1}(j)\}+|a_i-x|$$

接下来的做法是显然的，容易发现并归纳证明 $f_u(x)$ 一定是凸的，于是 $\min_{i+j=x}\{f_{2u}(i)+f_{2u+1}(j)\}$ 这个 $(\min,+)$ 卷积可以直接闵可夫斯基和，加上 $|a_i-x|$ 可以直接 Slope Trick。

闵可夫斯基和 和 Slope Trick 看起来并不兼容，也许会让复杂度退化？容易发现，若 $u$ 的子树高度为 $h$，则 $f_u(x)$ 至多有 $2h$ 种斜率。所以直接记录每种斜率的长度，此时闵可夫斯基和就是对应位置上的数相加，Slope trick 就是把一个数分裂。直接暴力做就是 $\Omicron(N)$ 的。

于是我们发现，每次修改直接把 $u$ 到 $1$ 上的点全暴力改一遍就是 $\Omicron(N2^N+N^2Q)$ 的，做完了。

实现起来有一些细节。首先是一些边界情况，其次虽然 $f_u(x)$ 向两端无限延伸，但是两端长度无限的两段一定是没用的。所以直接以第一个拐点作为凸壳的起点即可。

----

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <array>

#define rgall(arr)		  	(arr).begin(),(arr).end()
#define rgo1(arr,cnt)	   	(arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)	  	(arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)		 	for(int i=(a);i<=(b);i++)
#define ford(i,a,b)		 	for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)		for(int i=(a);i<(b);i++)
#define ford0(i,a,b)		for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

array<vector<long long>,1<<18> dp;
array<long long,1<<18> A,x,y;

void update(int u,int n)
{
	auto& f=dp[u];
	auto ins=[&f](int i,long long a){f.insert(f.begin()+i,a);};
	if(u>=1<<n-1)
		return x[u]=A[u],f={0},(void)0;
	int d=dp[u<<1].size()+1>>1;
	f.resize(d*2-1);
	fori0(i,0,d*2-1)
		f[i]=dp[u<<1][i]+dp[u<<1|1][i];
	x[u]=x[u<<1]+x[u<<1|1],y[u]=y[u<<1]+y[u<<1|1];
	if(A[u]<=x[u])
		return y[u]+=d*(x[u]-A[u]),ins(0,x[u]-A[u]),ins(0,0),x[u]=A[u],(void)0;
	int i=0;
	long long a=A[u]-x[u];
	y[u]+=a;
	while(f[i]<a&&i<f.size())
		a-=f[i++];
	if(i==f.size())
		ins(i,a),ins(i+1,0);
	else
		ins(i+1,f[i]-a),ins(i+1,0),f[i]=a;
}

int main(int argc,char* argv[],char* envp[])
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int n,q;
	cin>>n;
	fori0(i,1,1<<n)
		cin>>A[i];
	ford(i,(1<<n)-1,1)
		update(i,n);
	cin>>q;
	while(q--)
	{
		int u,a;
		cin>>u>>a;
		A[u]=a;
		while(u)
			update(u,n),u>>=1;
		long long ans=y[1];
		fori0(i,0,n)
			ans-=(n-1-i)*dp[1][i];
		cout<<ans<<'\n';
	}
	return 0;
}
```
