考虑 $q=1$。

显然全局的最小值无论怎么合并值都不变，而且最小值与其他点合并的成本非常大。所以我们希望与最小值合并的次数尽量少且与其合并的数尽量小。于是我们将最小值点删掉（多个时随便选一个），将剩下连通块变成子问题，最后每个连通块会变成其最小值，再和这个点合并。这样就是一次 $O(n^2)$ 的了。

如果我们让每个点向其分出去的连通块的最小值连有向边，那么这个将构成一个树，每个点的贡献为 $值 \times ([有父亲] - 儿子数量)$。

有父亲这一项是简单的，只要不是子树最小值都有父亲，只需线段树维护子树最小值。

儿子数量就是与当前点相邻的值大于等于他的数量。因为在当前点作为最小值时这条边一定没被断开，则一定会产生一个儿子。注意相邻两点值相等时只能算一次。这个暴力做就是 $O(n)$ 的了。

如果我们将每条边的贡献放到上面那个点上，则单点修改只会修改该点与其父亲的贡献。对父亲的直接算就完了。令修改的点为 $x$ ，修改成的值为 $y$。则对于自己的，只有值在 $[\min(a_x,y),\max(a_x,y)-1]$ 里的儿子才有贡献，这个可以用动态开点线段树维护。计算方式可以分讨 $a_x$ 与 $y$ 的大小关系，不难。

以上所有修改的贡献都可以使用树状数组维护。

两棵线段树有点屎：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,R=1e9;
int n,q,a[N],f[N],cnt[N],op[N],x[N],y[N],w[N];
int head[N],nxt[N],dfn[N],low[N],xl[N],idx;
void dfs(int p){
	xl[dfn[p]=++idx]=p;
	for(int v=head[p];v;v=nxt[v]) dfs(v);
	low[p]=idx;
}
#define ll long long
ll bt[N];
inline void add(int x,ll y){for(;x<=n;x+=x&-x) bt[x]+=y;}
inline ll query(int x,ll ans=0){
	for(;x;x-=x&-x) ans+=bt[x];
	return ans;
}
struct Tree{
	int ls,rs,cnt;ll sum;
	inline Tree operator+(Tree y)const{return (Tree){0,0,cnt+y.cnt,sum+y.sum};}
}t[N*60];
int root[N],tot;
#define mid ((l+r)>>1)
void change(int &p,int l,int r,int x,int y){
	if(!p) p=++tot;
	if(!(t[p].cnt+=y)) return p=0,void();
	t[p].sum+=x*y;
	if(l==r) return;
	if(x<=mid) change(t[p].ls,l,mid,x,y);
	else change(t[p].rs,mid+1,r,x,y);
}
const Tree zero={0,0,0,0};
Tree query(int p,int l,int r,int lt,int rt){
	if(!p) return zero;
	if(t[p].ls<0) return lt<=t[p].rs&&t[p].rs<=rt?t[p]:zero;
	if(lt<=l&&r<=rt) return t[p];
	return (lt<=mid?query(t[p].ls,l,mid,lt,rt):zero)+(mid<rt?query(t[p].rs,mid+1,r,lt,rt):zero);
}
int mi[1<<19];
void build(int p,int l,int r){
	if(l==r) return mi[p]=a[xl[l]],void();
	build(2*p,l,mid);
	build(2*p+1,mid+1,r);
	mi[p]=min(mi[2*p],mi[2*p+1]);
}
void update(int p,int l,int r,int x){
	if(l==r) return mi[p]=a[xl[l]],void();
	if(x<=mid) update(2*p,l,mid,x);
	else update(2*p+1,mid+1,r,x);
	mi[p]=min(mi[2*p],mi[2*p+1]);
}
int qmin(int p,int l,int r,int lt,int rt){
	if(lt<=l&&r<=rt) return mi[p];
	return min(lt<=mid?qmin(2*p,l,mid,lt,rt):R,mid<rt?qmin(2*p+1,mid+1,r,lt,rt):R);
}
inline ll Val(int x,int y){return (x>y?-y:0)+(x<=y?-x:0);}
int main(){
	read(n);
	for(int i=1;i<=n;++i) read(a[i]);
	for(int i=2;i<=n;++i) read(f[i]),nxt[i]=head[f[i]],head[f[i]]=i;
	dfs(1);
	for(int i=1;i<=n;++i){
		ll res=a[i];cnt[i]=1;
		for(int v=head[i];v;v=nxt[v]){
			change(root[i],1,R,a[v],1);
			res+=Val(a[i],a[v]);
			cnt[i]-=(a[v]>=a[i]);
		}
		add(dfn[i],res);
	}
	build(1,1,n);
	read(q);
	while(q--){
		int op,x,y;
		read(op),read(x);
		if(op==1){
			read(y);
			if(a[x]==y) continue;
			if(f[x]){
				cnt[f[x]]-=(y>=a[f[x]])-(a[x]>=a[f[x]]);
				add(dfn[f[x]],Val(a[f[x]],y)-Val(a[f[x]],a[x]));
				change(root[f[x]],1,R,a[x],-1);
				change(root[f[x]],1,R,y,1);
			}
			ll res=1ll*cnt[x]*(y-a[x]);
			Tree w=query(root[x],1,R,min(a[x],y),max(a[x],y)-1);
			res+=(w.sum-1ll*w.cnt*y)*(y<a[x]?1:-1);
			cnt[x]-=w.cnt*(y<a[x]?1:-1);
			add(dfn[x],res);
			a[x]=y;
			update(1,1,n,dfn[x]);
		}else print(query(low[x])-query(dfn[x]-1)-qmin(1,1,n,dfn[x],low[x])),pc('\n');
	}
	flush();
	return 0;
}
```
