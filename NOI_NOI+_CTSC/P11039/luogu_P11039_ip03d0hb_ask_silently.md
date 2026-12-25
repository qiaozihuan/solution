从 prufer 序列来的。

## 思路

发现只需要若干个关键点的 LCA 相同，也就是这些关键点形成的虚树相同。先假设最后形成的树根为当前虚树根。设虚树点数为 $m$。

剩下的 $n-m$ 个点要么在虚树边上，要么连在虚树外面。枚举多少个点在虚树边上，设点数为 $i$。则现在共有 $n-(m+i)+1$ 个连通块，由 prufer 序列知，添加 $n-(m+i)$ 条边使其联通的方案数为：$n^{n-(m+i)-1} \times (m+i)$。现在只需要考虑选择的 $i$ 个点形成的方案数，相当于在 $n-m$ 个点选择 $i$ 个点，随机排列，然后分成 $m-1$ 份，允许为空。使用插板法可知方案数为：$A_{n-m}^i \times \binom{i+m-2}{m-2}$。

当 $i+m=n$ 时，即连通块个数为 $1$，此时没有 prufer 序列，所以需要特判。只需要计算选择 $i$ 个点的方案数即可，不需要计算让连通块联通的方案数。

现在需要考虑根不同的情况（此时需要满足 $n \ne m$）。有一种很巧妙的构造就是将最后形成的树根在开始就加入虚树中，将其做法原虚树根的父亲。一共能钦定 $n-m$ 个点作为新虚树根，加入后虚树大小加一，将上述计算中的 $m$ 改为 $m+1$ 即是钦定一个新根的方案数。将其与虚树根不变的方案数相加即是答案。

注意这题似乎卡常，用正常倍增求 LCA 似乎会 T，所以建议使用 st 表求 LCA。也有可能只是我自己常数太大了:(

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define INT_MAX (int)(1e18)

const int mod=998244353;

int n,m;

inline int read(){
	int t=0,f=1;
	register char c=getchar();
	while(c<'0'||c>'9') f=(c=='-')?(-1):(f),c=getchar();
	while(c>='0'&&c<='9') t=(t<<3)+(t<<1)+(c^48),c=getchar();
	return t*f;
}

const int N=1e6+10;

int idx,dn;
int dep[N],dfn[N],fa[N];
int head[N],nxt[N],ver[N];
int st[20][N],lg[N];

void add(int u,int v){
	nxt[++idx]=head[u];
	head[u]=idx;
	ver[idx]=v;
}

void dfs(int u,int v){
dep[u]=dep[v]+1,dfn[u]=++dn,st[0][dn]=v;
	for(int i=head[u];i;i=nxt[i]){
		int dao=ver[i];
		dfs(dao,u);
	}
}

int get(int x,int y){return dfn[x]<dfn[y]?x:y;}

int Lca(int l,int r){
	if(l==r) return l;
	if(dfn[l]>dfn[r]) swap(l,r);
	int x=lg[dfn[r]-dfn[l]];
	return get(st[x][dfn[l]+1],st[x][dfn[r]-(1<<x)+1]);
}

int a[N<<1];

void build(){
	sort(a+1,a+1+m,[&](int x,int y){return dfn[x]<dfn[y];});
	int len=m;
	for(int i=1;i<len;i++) a[++m]=Lca(a[i],a[i+1]);
	sort(a+1,a+1+m,[&](int x,int y){return dfn[x]<dfn[y];});
	m=unique(a+1,a+1+m)-(a+1);
}

int ksm(int x,int y){
	int sum=1;
	while(y){
		if(y&1) sum=sum*x%mod;
		x=x*x%mod,y>>=1;
	}
	return sum;
}

int fact[N],inv[N],fang[N];

void init(){
	fact[0]=1;
	for(int i=1;i<=n+1;i++) fact[i]=fact[i-1]*i%mod;
	inv[n+1]=ksm(fact[n+1],mod-2);
	for(int i=n;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
	fang[0]=1;
	for(int i=1;i<=n;i++) fang[i]=fang[i-1]*n%mod;
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=19;i++)
		for(int j=1;j+(1<<i)-1<=n;j++)
			st[i][j]=get(st[i-1][j],st[i-1][j+(1<<i-1)]);
}

int C(int x,int y){
	return fact[x]*inv[y]%mod*inv[x-y]%mod; 
}

int A(int x,int y){
	return fact[x]*inv[x-y]%mod;
}

int calc(int n1,int m1){
	int ans=A(n1-m1,n1-m1)*C(n1-2,m1-2)%mod;
	for(int i=0;i+m1<n1;i++){
		int k=n1-i-m1+1;
		ans=(ans+fang[k-2]*(i+m1)%mod*A(n1-m1,i)%mod*C(i+m1-2,m1-2)%mod)%mod;
	}
	return ans;
} 

signed main(){
	n=read(),m=read();
	for(int i=2;i<=n;i++) fa[i]=read(),add(fa[i],i);
	for(int i=1;i<=m;i++) a[i]=read();
	dfs(1,0);init();build();
	if(n==m) cout<<calc(n,m)<<"\n";
	else cout<<(calc(n,m)+calc(n,m+1)*(n-m)%mod)%mod<<"\n";
	return 0;
}

```
