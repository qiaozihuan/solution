首先 $\text{dij}$，建出最短路图，数组为 `d`，边 $(u,v,w)$ 在最短路图上当且仅当 $d_u+w=d_v$。

考虑重构，一条铁路在最短路图上的「段」一定是能形成若干连续段，考虑把这些连续段重新构成若干条新的铁路，忽略原来完整的铁路。下面铁路指的是新铁路。

考虑 $\texttt{dp}$，令 $f_i$ 表示到 $i$ 点的平方和 $\max$，则若 $i,j$ 在同一条铁路上，则 $f_i\gets f_j+(d_j-d_i)^2$，平方考虑斜率优化。

若 $A$ 处转移优于 $B$，$f_A+d_A^2+d_i^2-2d_Ad_i-f_B-d_B^2-d_i^2+2d_Bd_i\ge 0$。

于是 $\dfrac{(f_A+d_A^2)-(f_B+d_B^2)}{d_A-d_B}\ge 2d_i$。朴素斜率优化，对每条铁路开单调栈，决策时二分即可。由于这样要求 $d_i$ 单调递增，于是我们可以把点按 $d$ 排序，枚举时按排序后的顺序枚举即可。对每条铁路开单调栈即可。单调栈用 $\texttt{vector}$ 实现即可。

大概是

```cpp
inline bool cmp(int x,int y){return d[x]<d[y];}
for(int i=1;i<=n;i++) p[i]=i;sort(p+1,p+1+n,cmp);
for(int i=1,t;i<=n;i++) if(d[t=p[i]]^d[N-1])
{
	...
}
```

复杂度 $O(n\log n)$。

**注意**：一定要先把某个 $f_x$ 转移完之后在单调栈里 $\texttt{popback}$，**不能转移某条铁路的时候顺便修改这条铁路的单调栈**，这样时不满足条件的。

---
下面说下 $O(n)$ 做法，就是尝试优化掉二分的 $\log$，考虑四边形不等式/决策单调性相关。

$w(i,j)=(d_i-d_j)^2$，$w(i,j)+w(i+1,j+1)-w(i+1,j)-w(i,j+1)=-2(d_id_j+d_{i+1}d_{j+1}-d_id_{j+1}-d_{i+1}d_j)=-2(d_{i+1}-d_i)(d_{j+1}-d_j)\le 0$，这是由于按枚举顺序 $d$ 单调不减。

考虑 $\min\to \max$，四边形不等式又成立，于是决策单调性应该反过来，即决策点应该单调递减，对于每个单调栈决策时从尾部删点即可。


$\texttt{code}$：
  
```cpp
#include<bits/stdc++.h>
#define LL long long
#define LD long double
#define int LL
#define P pair<int,int>
#define fi first
#define se second
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=1e6+5;
int n,m,d[N],p[N],f[N],cnt;bool v[N];
struct node{int u,v,w;};
vector<P>g[N];
vector<int>bl[N],Q[N];
vector<node>tr[N],TR[N];
struct Node{int x,dis;inline bool operator<(const Node&X)const{return dis>X.dis;};};
priority_queue<Node>q;
inline void dij(int s)
{
	memset(d,0x3f,sizeof(d));d[s]=0;q.push({s,0});
	while(!q.empty())
	{
		Node t=q.top();q.pop();
		if(v[t.x]) continue;v[t.x]=1;
		for(P i:g[t.x]) if(d[i.fi]>t.dis+i.se)
			d[i.fi]=t.dis+i.se,(!v[i.fi])&&(q.push({i.fi,d[i.fi]}),1);
	}
}
inline bool cmp(int x,int y){return d[x]<d[y];}
#define p2(x) ((x)*(x))
#define Y(i) (f[i]+p2(d[i]))
#define X(i) (d[i])
inline LD sp(int x,int y){return (LD)(Y(x)-Y(y))/(X(x)-X(y));}
#define sz Q[w].size()
inline int que(int w,int x)
{
	if(sz==1) return 0;
	for(int i=0;i<sz-1;i++) if(sp(Q[w][i],Q[w][i+1])<x) return i;return sz-1;
	int l=2,r=sz,mid,ans=1;
	while(l<=r) mid=(l+r)>>1,(sp(Q[w][mid-2],Q[w][mid-1])>=x)?ans=mid,l=mid+1:r=mid-1;return ans-1;
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int x,L,w,y;cin>>x>>L;
		for(int j=1;j<=x;j++) cin>>w>>y,tr[i].push_back({L,y,w}),g[L].push_back({y,w}),L=y;
	}dij(1);cout<<d[n]<<" ";
	for(int i=1;i<=m;i++){for(node j:tr[i]) if(d[j.u]+j.w==d[j.v]) TR[i].push_back(j);tr[i].clear();}
	for(int i=1,las=0;i<=m;i++,las=0)
	{
		for(int j=1;j<TR[i].size();j++) if(TR[i][j].u^TR[i][j-1].v)
		{
			cnt++;for(int k=las;k<j;k++) tr[cnt].push_back(TR[i][k]);
			las=j;
		}
		cnt++;for(int j=las;j<TR[i].size();j++) tr[cnt].push_back(TR[i][j]);
	}
	for(int i=1;i<=cnt;i++) if(tr[i].size())
	{
		bl[tr[i][0].u].push_back(i);bl[tr[i][0].v].push_back(i);
		for(int j=1;j<tr[i].size();j++) bl[tr[i][j].v].push_back(i);
	}
	for(int i=1;i<=n;i++) p[i]=i;sort(p+1,p+1+n,cmp);
	for(int i=1,t;i<=n;i++) if(d[t=p[i]]^d[N-1])
	{
		for(int w:bl[t])
		{
			while(sz>1&&sp(Q[w][sz-2],Q[w].back())<2*d[t]) Q[w].pop_back();
			if(sz){int W=Q[w].back();f[t]=max(f[t],f[W]+p2(d[t]-d[W]));}
		}
		for(int w:bl[t])
		{
			while(sz>1&&sp(Q[w][sz-2],Q[w].back())<sp(Q[w].back(),t)) Q[w].pop_back();
			Q[w].push_back(t);
		}
	}cout<<f[n];
	return 0;
}
```
