似乎里面所有的 thick 都可以在[这里](https://www.luogu.com.cn/article/cqhi72t6)找到。

设数组 $q_i=a_{i-1} \oplus a_i$。对于一个翻转区间 $[l,r]$，若 $i<l$ 或 $i>r+1$，$q_i$ 由于没有进行操作所以不变；若 $l<i \le r$，由于 $a_{i-1}$ 和 $a_i$ 都进行操作所以不变，因此区间 $[l,r]$ 转化为 $q_l \oplus 1$ 和 $q_{r+1} \oplus 1$。

我们考虑对于区间 $[l,r]$ 连一条连接 $l$ 和 $r+1$ 的边，则可以转化为边两端点取反。由于两端点取反不影响联通块中所有点的异或和，因此我们要求联通块中所有点的异或和为 $0$，且若连通块内所有点的异或和为 $0$ 时可以通过把 $1$ 移动到相邻的端点取反从而使所有点为 $0$。

注意到题目恰好要求去掉一条边，所以考虑缺一分治。我们用可撤销并查集维护连通性和是否有连通块的块内所有点异或和为 $1$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5;
struct st
{
	int x,siz,cnt;
}s[N+5];
int n,m,a[N+5],c[N+5],cnt[N+5],siz[N+5],fa[N+5],top,sum,ans[N+5],u[N+5],v[N+5];
char ch;
int find(int x)
{
	while(x!=fa[x]) x=fa[x];
	return x;
}
void merge(int u,int v)
{
	u=find(u),v=find(v);
	if(u==v) return;
	if(siz[v]>siz[u]) swap(u,v);
	s[++top]={v,siz[v],cnt[v]};
	sum-=cnt[u]+cnt[v],cnt[u]^=cnt[v],sum+=cnt[u];
	siz[u]+=siz[v];fa[v]=u;
}
void undo()
{
	int u=find(s[top].x),v=s[top].x,cntv=s[top].cnt,sizv=s[top].siz;
	sum-=cnt[u];cnt[u]^=cnt[v];sum+=cnt[u]+cntv;
	siz[u]-=sizv;fa[v]=v;
	top--;
}
void solve1(int l,int r)
{
	if(l==r)
	{
		ans[l]=(!sum?1:0);return;
	}
	int latop=top,lasum=sum,mid=(l+r)>>1;
	for(int i=l;i<=mid;i++) merge(u[i],v[i]);
	solve1(mid+1,r);
	while(top>latop) undo();
	for(int i=mid+1;i<=r;i++) merge(u[i],v[i]);
	solve1(l,mid);
	while(top>latop) undo();
}
void solve()
{
	cin>>n>>m;sum=0;
	for(int i=0;i<=n;i++) fa[i]=i,siz[i]=1;
	for(int i=1;i<=n;i++) cin>>ch,a[i]=ch-'0';
	for(int i=1;i<=n;i++) cin>>ch,c[i]=a[i]^(ch-'0');
	cnt[0]=c[1];
	for(int i=1;i<n;i++) cnt[i]=c[i]^c[i+1];
	cnt[n]=c[n];
	for(int i=0;i<=n;i++) sum+=(cnt[i]?1:0);
	for(int i=1;i<=m;i++) cin>>u[i]>>v[i],u[i]--;
	solve1(1,m);
	for(int i=1;i<=m;i++) cout<<ans[i];
	cout<<'\n';
}
int main()
{
	//freopen("shelter.in","r",stdin);
	//freopen("shelter.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
    int _=1;cin>>_;
    while(_--) solve();
	return 0;
}
```
