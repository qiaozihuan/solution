对于这种路径上最小值最大，一般考虑钦定最小边权后判连通性。

对于这题，考虑求出所有瓶颈路 $\ge d$ 的点构成的集合 $f_d$，那么最终答案为 $\sum\limits_{d=1}^{100} d \times (f_d-f_{d+1})=\sum\limits_{d=1}^{100} f_d$。但是对于修改操作，需要删边后加边，所以考虑离线下来，倒着操作，转成加边权。因为这样每次操作只需要加一条边，保留原本边权小的边不影响答案，不需要删边。

接下来我们枚举 $d$ 然后暴力操作，每次操作完后，判断是否能加边，若能加边，继续判断这条边起始点是否是 $1$ 可达的点，且终点不是 $1$ 可达的点，那么从终点暴力搜索，并把搜到的点加入集合，**同时如果一条边已经走过，那么就可以删掉了**，这样总共只会有 $O(m)$ 次的遍历，如果不删边复杂度就是假的，不过似乎数据没卡。

可以用队列实现删边。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 100005
#define maxm 200005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
const int mod=998244353;
int n,m,q;
ll qp[maxn],ans[maxm],nw;
queue<int>g[maxn];
bool is[maxn];
struct line{int u,v,w;}l[maxm],a[maxm];
struct ques{int x,y;}p[maxm];
void dfs(int u)
{
	is[u]=1,nw=(nw+qp[u])%mod;
	int v;
	while(g[u].size()){
		if(!is[v=g[u].front()])
			dfs(v);
		g[u].pop();
	}
}
int main()
{
	int i,d;
	n=read(),m=read(),q=read();
	qp[0]=1;
	for(i=1;i<=n;++i)qp[i]=qp[i-1]*2%mod;
	for(i=1;i<=m;++i)l[i].u=read(),l[i].v=read(),l[i].w=read();
	for(i=1;i<=q;++i)p[i].x=read(),p[i].y=read(),l[p[i].x].w-=p[i].y;
	for(i=1;i<=m;++i)a[i]=l[i];
	for(d=1;d<=100;++d)
	{
		for(i=1;i<=n;++i){
			is[i]=0;
			while(g[i].size())g[i].pop();
		}
		for(i=1;i<=m;++i){
			l[i]=a[i];
			if(l[i].w>=d)
				g[l[i].u].push(l[i].v);
		}
		nw=mod-2,dfs(1);
		for(i=q;i;--i){
			ans[i]=(ans[i]+nw)%mod;//bug("!",d,i,nw);
			if(l[p[i].x].w<d&&l[p[i].x].w+p[i].y>=d){
				int u=l[p[i].x].u,v=l[p[i].x].v;
				l[p[i].x].w+=p[i].y;
				g[u].push(v);
				if(is[u]&&is[v]==0)dfs(v);
			}
			else l[p[i].x].w+=p[i].y;
		}
	}
	for(i=1;i<=q;++i)printf("%lld\n",ans[i]);
	return 0;
}

```
