树上路径考虑点分治。

答案是合法括号序列的最大前缀和。
类似于[这题](https://www.luogu.com.cn/problem/P5306)的思路，将 `(` 视作 $1$、`)` 视作 $-1$。

记 $w(i)$ 为 $i$ 到 $rt$ 的点权之和，$j$ 为该点到 $rt$ 的点。

对于当前重心 $rt$。

$A$：考虑刻画任意到 $rt$ 的合法的 $u$。

则需要满足任意前缀点权和都不小于 $0$，即 $w(u) - w(j) \ge 0$ 且 $w(u) \ge 0$，有 $w(u) \ge \max \{ \max w(j), 0 \}$。

$B$：任意从 $rt$ 到 $v$。

也需要满足任意前缀点权和都不小于 $0$，即 $-w(v) + w(j) \ge 0$，且 $w(v) \le 0$（因为会匹配成合法序列，所以可以知道和这条路径匹配的 $u$ 一定有 $-w(v)$ 个 `(` 没有匹配。），有 $-w(v) + \min \{ \min w(j), 0 \} \ge 0$。

对于这种类似 $x$ 与唯一的 $y$ 匹配的问题，考虑用桶 $judge$ 存储 $A$ 的贡献。

考虑存 $A$（反过来同理），对于每个合法的 $v$，贡献是 $\max \{ judge(-w(v)), -w(v) + \max w_j\}$。

细节

1. 根节点要划给 $A, B$ 其一，避免重复。
2. 对于左边的贡献是前缀最大值，转化为总的减去后缀最小值。
3. 只存 $A$，用 $B$ 来统计贡献，可以发现有些情况我们是统计不到的。为简化过程，我们可以正、倒序遍历儿子来更新答案。
4. 对于一条一端为 $rt$ 的链的贡献，我们要单独处理。
5. $rt$ 如果有贡献要存桶里。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=40005;
struct Edge{ int to,nxt; }e[N<<1];
int head[N],len;
void Insert(const int &u,const int &v){
	e[++len]={v,head[u]};
	head[u]=len;
}
int n,a[N],ans;
int rt,sum,maxp[N],siz[N];
bool vis[N];
void Getrt(int u,int prt){
	siz[u]=1,maxp[u]=0;
	for(int i=head[u],v;i;i=e[i].nxt){
		v=e[i].to;
		if(vis[v]||v==prt)continue;
		Getrt(v,u);
		siz[u]+=siz[v];
		maxp[u]=max(maxp[u],siz[v]);
	}
	maxp[u]=max(maxp[u],sum-siz[u]);
	if(maxp[rt]>maxp[u])rt=u;
}
int tA,tB;
int w[N],w2[N],judge[N],tmp[N];
pair<int,int> A[N],B[N];
void Getdis(int u,int prt,int Max,int Min,int _Max,int _Min){
	if(w[u]>=Max)
		A[++tA]=make_pair(w[u],Min);
	// printf("%d %d %d\n",u,w2[u],_Min);
	if(w2[u]<=0&&-w2[u]+_Min>=0)
		B[++tB]=make_pair(w2[u],_Max);
	for(int i=head[u],v;i;i=e[i].nxt){
		v=e[i].to;
		if(vis[v]||v==prt)continue;
		w[v]=w[u]+a[v];
		w2[v]=w2[u]+a[v];
		Getdis(v,u,max(Max,w[v]),min(Min,w[v]),max(_Max,w2[v]),min(_Min,w2[v]));
	}
}
int st[N],top;
void Calc(int u){
	int cnt=0;top=0;
	if(a[u]==1)
		judge[1]=1;
	w[u]=a[u];
	w2[u]=0;
	for(int i=head[u],v;i;i=e[i].nxt){
		v=e[i].to;
		if(vis[v])continue;
		st[++top]=v;
		tA=tB=0;
		w[v]=w[u]+a[v];
		w2[v]=a[v];
		Getdis(v,u,max({w[u],w[v],0}),min({w[u],w[v],0}),max(w2[v],0),min(w2[v],0));
		for(int j=1;j<=tB;++j)
			if(judge[-B[j].first]!=-1e9)
				ans=max(ans,max(judge[-B[j].first],-B[j].first+B[j].second));
		for(int j=1;j<=tA;++j)
			judge[A[j].first]=max(judge[A[j].first],A[j].first-A[j].second),tmp[++cnt]=A[j].first;
	}
	ans=max(ans,judge[0]);
	for(int i=1;i<=cnt;++i)
		judge[tmp[i]]=-1e9;
	if(a[u]==1)
		judge[1]=1;
	cnt=0;
	while(top){
		int v=st[top--];
		tA=tB=0;
		// w[v]=w[u]+a[v];
		// w2[v]=a[v];
		Getdis(v,u,max({w[u],w[v],0}),min({w[u],w[v],0}),max(w2[v],0),min(w2[v],0));
		for(int j=1;j<=tB;++j)
			if(judge[-B[j].first]!=-1e9)
				ans=max(ans,max(judge[-B[j].first],-B[j].first+B[j].second));
		for(int j=1;j<=tA;++j){
			judge[A[j].first]=max(judge[A[j].first],A[j].first-A[j].second),tmp[++cnt]=A[j].first;
		}
	}
	for(int i=1;i<=cnt;++i)
		judge[tmp[i]]=-1e9;
	if(a[u]==1)
		judge[1]=-1e9;
}
void Divide(int u){
	vis[u]=1;
	Calc(u);
	for(int i=head[u],v;i;i=e[i].nxt){
		v=e[i].to;
		if(vis[v])continue;
		rt=0;
		maxp[0]=sum=siz[v];
		Getrt(v,u);
		Divide(rt);
	}
}
int main(){
	scanf("%d",&n);
	for(int i=2;i<=n;++i){
		int fa;
		scanf("%d",&fa);
		Insert(fa,i);
		Insert(i,fa);
	}
	for(int i=1;i<=n;++i){
		char x;
		scanf(" %c",&x);
		if(x=='(')a[i]=1;
		else a[i]=-1;
	}
	rt=0;
	maxp[rt]=sum=n;
	for(int i=0;i<=n;++i)
		judge[i]=-1e9;
	Getrt(1,0);
	// printf("rt = %d\n",rt);
	Divide(rt);
	printf("%lld\n",ans);
	return 0;
}
```
