深刻啊。

首先分连通块做，不同连通块是独立的，下文只考虑单个连通块的情况。

首先考虑如果是树怎么做，此时两点异或距离是固定的，怎么走都不会变，因为你一来一回相当于没走。

至于图，不妨建一棵生成树，这样会有若干条非树边与树边组成若干个环。你发现两点间异或距离此时不固定，因为除了树边你还能选任意个环走。具体地，你可以先走到环上某点，绕一圈之后再走回来，那么距离就异或上了环上边的异或和。

我们钦定树根并处理 $s_i$ 为从树根走树边到 $i$ 的异或和，那么 $i$ 到 $j$ 走树边的距离即为 $s_i \operatorname{xor} s_j$。令环上边的异或和分别为 $a_1,a_2,...,a_k$，那么 $i$ 到 $j$ 的异或最短路长度即为任选若干个 $a$ 与 $s_i\operatorname{xor} s_j$ 异或的最小值。

套路地，我们对 $a_i$ 构建线性基，记 $F(x)$ 为任选若干个 $a$ 与 $x$ 异或最小值，我们有 $F(s_i\operatorname{xor} s_j)=F(s_i)\operatorname{xor} F(s_j)$。于是答案即为 $\sum\limits_{i=1}^n\sum\limits_{j=1}^nF(s_i)\operatorname{xor}F(s_j)$。$F(s_i)$ 可以直接在线性基上贪心取到，于是你拆位考虑，记录每位 0 与 1 的个数，那么该位贡献即为个数相乘再乘二。乘二是因为考虑顺序。

时间复杂度 $O(n\log V)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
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
#define N 200010
#define mod 998244353
int n,m,vis[N],s[N],p[N],S,ans;
vector<int>v,op;
vector<pii>g[N];
void init(){for(int i=0;i<32;i++) p[i]=0;}
void ins(int x)
{
    for(int i=30;i>=0;i--) if(x>>i&1)
    {
        if(!p[i]) return p[i]=x,void(0);
        x^=p[i];
    }
}
int que(int x)
{
    for(int i=30;i>=0;i--) if(x>>i&1) x^=p[i];
    return x;
}
int lp(int x,int y){return x+y>=mod?x+y-mod:x+y;}
void pl(int &x,int y){x=lp(x,y);}
void calc()
{
    v.clear();
    for(int i:op) v.pb(que(s[i]));
    for(int i=0;i<=30;i++)
    {
        int cnt[2]={0,0};
        for(int j:v) cnt[j>>i&1]++;
        pl(ans,2*(1<<i)%mod*cnt[0]%mod*cnt[1]%mod);
    }
}
void dfs(int x)
{
    op.pb(x),vis[x]=1;
    for(auto[u,v]:g[x]) 
    {
        if(!vis[u]) s[u]=s[x]^v,dfs(u);
        else ins(s[u]^s[x]^v);
    }
}
void solve()
{
    n=R,m=R;
    for(int i=1,u,v,w;i<=m;i++) u=R,v=R,w=R,g[u].pb({v,w}),g[v].pb({u,w});
    for(int i=1;i<=n;i++) if(!vis[i]) op.clear(),init(),dfs(i),calc();
    write(ans,'\n');
}
int T=1;
signed main()
{
	// freopen(".in","r",stdin);
	// freopen(".out","w",stdout);
	// T=R;
	while(T--) solve();
	return 0;
}
```
