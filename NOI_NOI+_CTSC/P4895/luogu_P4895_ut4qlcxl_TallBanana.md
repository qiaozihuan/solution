**考虑弱化版本 I**：给定一棵**有**根树，求其中**不同**的独立集的个数。
* 那么这个非常好做呀，直接最朴素的独立集 dp，设 $f_{u,0/1}$ 表示考虑了 $u$ 子树内，$u$ 选了还是没选。转移不再赘述。

**考虑弱化版本 II**：给定一棵**有**根树，求其中**本质不同**的独立集的个数。
* 那么我们发现对于 $u$ 和他的儿子 $v$，如果有哪些子树是同构的，我们就不能直接乘上方案数。
* 考虑把同构的子树在一起处理。那么我们发现方案数是不同的盒子，而儿子是相同的小球。插板法计算方案数，乘到 dp 数组里面。

**考虑原问题**：

对于**无根树**，我们一般的方法是找到其重心，以重心为根。
* 对于只有**一个**重心的情况，就是**弱化版本 II**。
* 对于**两个**重心的情况，不妨设重心是 $u,v$，那么我们先断开 $(u,v)$ 的边，然后对于 $u,v$ 分别作为根跑**弱化版本 II**。考虑合并的问题。设 $F_0=f_{u,0},F_1=f_{u,1},G_0=f_{v,0},G_1=f_{v,1}$。
  * 对于 $u,v$ 两棵树**不同构**的情况，答案是 $F_0\times G_1+F_0\times G_0+F_1\times G_0$。
  * 对于 $u,v$ 两棵树**同构**的情况，那么答案是 $F_0\times F_1+C_{F_0+1}^2$。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef unsigned long long ULL;
const LL N=5e5+10,P=1e9+7;
LL n,siz[N],o[N],f[N][2],inv[N],rt1,rt2,ans;
ULL H[N];
vector<LL> e[N];
LL ksm(LL a,LL b) { LL res=1; for(;b;b>>=1,a=a*a%P) if(b&1) res=res*a%P; return res; }
void GG(LL u,LL fa=0)
{
	siz[u]=1;
	for(auto v:e[u])
	{
		if(v==fa) continue;
		GG(v,u); siz[u]+=siz[v];
		o[u]=max(o[u],siz[v]);
	}
	o[u]=max(o[u],n-siz[u]);
	if(o[u]<o[rt1]) rt1=u,rt2=0;
	else if(o[u]==o[rt1]) rt2=u;
}
void Bond(LL u,LL v)
{
	for(int i=0;i<e[u].size();i++)
		if(e[u][i]==v)
			return e[u].erase(e[u].begin()+i),void();
}
ULL F(ULL x)
{
	x^=87427417919791;
	x^=(x<<5); x^=(x>>7); x^=(x<<3);
	return x^87427417919791;
}
LL C(LL n,LL m)
{
	LL res=1;
	for(LL i=n-m+1;i<=n;i++) res=res*i%P;
	for(LL i=1;i<=m;i++) res=res*inv[i]%P;
	return res;
}
bool cmp(LL a,LL b) { return H[a]<H[b]; }
void dfs(LL u,LL fa=0)
{
	f[u][0]=f[u][1]=1;
	for(auto v:e[u])
	{
		if(v==fa) continue;
		dfs(v,u); H[u]+=F(H[v]);
	}
	sort(e[u].begin(),e[u].end(),cmp);
	LL cnt=0;
	for(int i=0;i<e[u].size();i++)
	{
		LL v=e[u][i];
		if(v==fa) continue;
		cnt++;
		if(i==e[u].size()-1||H[v]!=H[e[u][i+1]])
		{
			f[u][0]=f[u][0]*C(f[v][0]+f[v][1]+cnt-1,cnt)%P;
			f[u][1]=f[u][1]*C(f[v][0]+cnt-1,cnt)%P;
			cnt=0;
		}
	}
	H[u]++;
}
int main()
{
	o[0]=100000000;
	scanf("%lld",&n);
	for(int i=1;i<=n;i++) inv[i]=ksm(i,P-2);
	for(int i=1,u,v;i<n;i++)
	{
		scanf("%d%d",&u,&v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	GG(1); Bond(rt1,rt2); Bond(rt2,rt1);
	if(!rt2) dfs(rt1),ans=(f[rt1][0]+f[rt1][1])%P;
	else
	{
		dfs(rt1); dfs(rt2);
		LL f0=f[rt1][0],f1=f[rt1][1];
		LL g0=f[rt2][0],g1=f[rt2][1];
		if(H[rt1]==H[rt2]) ans=(f0*f1%P+C(f0+1,2)%P)%P;
		else ans=(f0*g0%P+f1*g0%P+f0*g1%P)%P;
	}
	printf("%lld",ans);
	return 0;
}
```
