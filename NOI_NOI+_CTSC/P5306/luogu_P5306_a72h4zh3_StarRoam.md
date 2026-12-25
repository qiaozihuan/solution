**[P5306 [COCI 2018/2019 #5] Transport](https://www.luogu.com.cn/problem/P5306)**

模拟赛的一道点分治好题。

考虑当前计算从 $i$ 到 $j$ 的路径是否合法，所经过的根节点为 $k$。

令 $val_u$ 表示：从 $k$ 到 $u$ 能加的油的总数。

令 $dis_u$ 表示：从 $k$ 到 $u$ 的总距离。

要使此路径合法，从 $i$ 到 $k$ 的部分需要满足：

 $$\forall u ,  val_i - val_u \ge dis_i-dis_u $$

 即

$$val_i-dis_i \ge val_u-dis_u$$

而 $val_i-dis_i$ 为定值，所以此定值要大于此路径上最大的 $val_u-dis_u$。

记 $x$：$val_i-dis_i$，即走完从 $i$ 到 $k$ 的油的剩余量。

则是路径合法，从 $k$ 到 $j$ 需要满足：

$$\forall u ,  x+(val_{fa_u}-a_k) \ge dis_u。 $$

即 

$$x+(val_{fa_u}-a_k-dis_u) \ge 0$$

我们可以考虑用点分治求出所有合法的 $x$ 以及所有 $(val_{fa_u}-a_k-dis_u)$，然后用尺取法求答案。

**注意**加上从 $i$ 到 $k$ 与从 $k$ 到 $j$ 的合法路径。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+5;
int n,a[N];
struct EDGE{int to,w;};
vector<EDGE> e[N];
bool vis[N];
int ntot,rt,mxp[N],sz[N];
void get_root(int pos,int fa)
{
	sz[pos]=1,mxp[pos]=0;
	for(auto now:e[pos])
	{
		int v=now.to;
		if(v==fa||vis[v]) continue;
		get_root(v,pos);
		sz[pos]+=sz[v];
		mxp[pos]=max(mxp[pos],sz[v]);
	}
	mxp[pos]=max(mxp[pos],ntot-sz[pos]);
	if(mxp[pos]<mxp[rt]) rt=pos;
}
int ct1,ct2,ct3,ct4;
ll q1[N],q2[N],q3[N],q4[N],d[N],val[N];
ll ans;
void dfs(int pos,int fa,ll mx,ll mn)
{
	if(val[pos]-d[pos]>=mx) q1[++ct1]=val[pos]-d[pos];
	q2[++ct2]=mn;
	sz[pos]=1;
	for(auto now:e[pos])
	{
		int v=now.to,w=now.w;
		if(vis[v]||v==fa) continue;
		val[v]=val[pos]+a[v];
		d[v]=d[pos]+w;
		dfs(v,pos,max(mx,val[pos]-d[pos]),min(mn,val[pos]-d[v]));
		sz[pos]+=sz[v];
	}
}
void calc(int pos)
{
	val[pos]=a[pos];
	ct3=ct4=d[pos]=0;
	for(auto now:e[pos])
	{
		int v=now.to,w=now.w;
		if(vis[v]) continue;
		ct1=ct2=0;
		val[v]=val[pos]+a[v],d[v]=d[pos]+w;
		dfs(v,pos,val[pos]-d[pos],val[pos]-d[v]);
		sort(q1+1,q1+ct1+1);
		sort(q2+1,q2+ct2+1);
		int p=1;
		for(int i=ct1;i>=1;i--)
		{
			while(q1[i]+q2[p]-a[pos]<0&&p<=ct2) p++;
			ans-=(ct2-p+1);
		}
		for(int i=1;i<=ct1;i++) q3[++ct3]=q1[i];
		for(int i=1;i<=ct2;i++) q4[++ct4]=q2[i];
	}
	sort(q3+1,q3+ct3+1);
	sort(q4+1,q4+ct4+1);
	int now=1;
	ans+=ct3;
	for(int i=ct3;i>=1;i--)
	{
		while(q3[i]+q4[now]-a[pos]<0&&now<=ct4) now++;
		ans+=(ct4-now+1);
	}
	for(int i=1;i<=ct4;i++)
	{
		if(q4[i]>=0)
		{
			ans+=ct4-i+1;
			break;
		}
	}
}
void solve(int pos)
{
	vis[pos]=true;
	calc(pos); 
	for(auto now:e[pos])
	{
		int v=now.to,w=now.w;
		if(vis[v]) continue;
		ntot=sz[v],rt=0;
		get_root(v,pos);
		solve(rt);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<n;i++)
	{
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back(EDGE{v,w});
		e[v].push_back(EDGE{u,w});
	}
	ntot=n,mxp[0]=N;
	get_root(1,0);
	solve(rt);
	cout<<ans;
	return 0;
}
```
