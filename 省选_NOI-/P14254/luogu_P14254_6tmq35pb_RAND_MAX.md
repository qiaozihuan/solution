首先给出一个性质：$d_{b_1}=d_{b_2}=...=d_{b_k}$。证明如下：考虑反证法，我们设 $mx_i$ 表示以 $i$ 为根子树中最大深度。假设存在 $d_{b_x}\neq d_{b_1}(x>1)$，那么一定有 $d_{b_x}>d_{b_1}$。故而 $d_{b_1}\notin S_x$ 而 $d_{b_1}\in S_1$，与要求矛盾。

这启发我们对深度相同的点放一起考虑。我们考虑钦定 $b_1$，那么有 $mx_{b_k}\ge mx_{b_1}$。注意到 $S_i=[d_{b_i},mx_{b_i}]$，那么就转换为选 $k-1$ 个点满足 $\min\limits_{i=2}^k mx_{b_i}=mx_{b_1}$ 或者选完之后剩下的点中最大深度为 $mx_{b_1}$。最后一种情况当且仅当仅有 $k-1$ 个最大深度大于 $mx_{b_1}$ 且存在至少一个最大深度等于 $mx_{b_1}$ 时合法。

我们设 $x,y,z$ 分别表示与 $b_1$ 深度相同的点（不包含 $b_1$）中，有多少个点的 $mx_i$ 大于、等于、小于 $mx_{b_1}$。

首先若 $x+y<k$ 时显然无解。因为割出来的 $k+1$ 个连通块每个至少有一个点最大深度大于 $mx_{b_1}$。

接下来考虑容斥，对于该 $b_1$ 的方案数即为 $\dbinom{x+y}{k-1}-\dbinom{x}{k-1}+[x=n-1\wedge y>0]$。前两项保证选的 $k-1$ 个点至少有一个点 $i$ 满足 $mx_i=mx_{b_1}$，最后一项考虑了上述最后一种情况。注意剩下的 $b$ 和顺序并无关联，故还需乘上 $(k-1)!$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=gc();
	while(c>'9'||c<'0'){if(c=='-') f=-1;c=gc();}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
	return x*f;
}
void write(int x,char xx)
{
	static int st[35],top=0;
	if(x<0){x=-x;putchar('-');}
	do
	{
		st[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 1000010
#define mod 998244353
int n,k,fa[N],mx[N],dep[N],jc[N],inv[N];
int qpow(int x,int y=mod-2)
{
	int num=1;
	while(y)
	{
		if(y&1) num=num*x%mod;
		y>>=1,x=x*x%mod;
	}
	return num;
}
void init(int n)
{
	jc[0]=1;
	for(int i=1;i<=n;i++) jc[i]=jc[i-1]*i%mod;
	inv[n]=qpow(jc[n]);
	for(int i=n-1;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int A(int n,int m){return jc[n]*inv[n-m]%mod%mod;}
vector<int>v[N];
int cnt[N],ans;
signed main()
{
	n=R,k=R,dep[1]=mx[1]=1,init(n);
	for(int i=2;i<=n;i++) fa[i]=R,dep[i]=mx[i]=dep[fa[i]]+1;
	for(int i=n;i>=2;i--) mx[fa[i]]=max(mx[fa[i]],mx[i]);
	for(int i=2;i<=n;i++) v[dep[i]].push_back(mx[i]);
	for(int i=2,m,x,y,z,lst;i<=n;i++)
	{
		m=v[i].size(),x=m-1,y=z=lst=0;
		if(!m) break;
		sort(v[i].begin(),v[i].end());
		for(int j:v[i]) cnt[j]++;
		x-=cnt[v[i][0]]-1,y=cnt[v[i][0]]-1,lst=v[i][0];
		for(int j:v[i])
		{
			if(j!=lst&&j!=v[i][0]) x-=cnt[j],y=cnt[j]-1,z+=cnt[lst],assert(x+y+z==m-1),lst=j;
			if(x+y<k) continue;
			(ans+=A(x+y,k-1)+mod-A(x,k-1)+(x==k-1&&y)*jc[k-1]%mod)%=mod;
		}
		for(int j:v[i]) cnt[j]--;
	}
	write(ans,'\n');
	return 0;
}
```
