首先我们知道这道题是图论。~~不会有人看不出来吧~~

我们将炸弹能够影响的范围转换为边，若炸弹 $i$ 能够引爆炸弹 $j$，就有单向边 $(i,j)$。

然后就是常见套路：Tarjan 缩点完跑拓扑排序（建反图）。

要注意，在拓扑排序中不能直接加上一个点的贡献，因为可能两个点同时被一个点指向也同时指向一个点。

这时候我们可以得到一个结论：一个炸弹引爆后所影响的炸弹一定是连续的。

简单思考一下：一个炸弹 $i$ 会炸到坐标在 $x_i-r_i\sim x_i+r_i$ 之间的炸弹，而后续再次的爆炸只会使区间更大，区间中间并不会出现空隙。

所以拓扑里面就可以改成用一个点所影响区间的左端点和右端点更新另一个点的左端点和右端点。

还有个问题，如果我们按照上面的方式建边，条数就会达到 $n^2$，时间和空间都撑不下这么多。

现在只有两条路可走：一条优化算法，一条优化建图。

明显，Tarjan 和拓扑排序足够优秀，优化空间非常小，所以只能优化建图。

可以很容易看出，一个点会对于一个区间的点进行连边操作，而对于区间，我们有一个专门维护它的数据结构：线段树。

在这道题中，一个点向一个区间的点连边，就可以看成在线段树上一个点向覆盖范围为原区间的几个点连边。

而一个区间最多用 $\log n$ 个线段树上的点进行表示，于是我们只用建 $n\log n$ 条边就能完全表示原先的边集了（所付出的代价只是多用了 $n$ 个点）。

所以总的时间复杂度就为 $\mathcal O(n\log n)$。

$Code$：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,id1,id2,dfn[2000005],lmn[2000005],rmx[2000005],ll[2000005],rr[2000005],low[2000005],belong[2000005],cnt,bh[500005],rd[2000005],head[2000005],nxt[20000005],to[20000005],head1[2000005],nxt1[20000005],to1[20000005],sz[2000005];
long long x[500005],r[500005];
constexpr const long long mod=1e9+7;
long long ans;
void add(int u,int v){
	nxt[++cnt]=head[u];
	head[u]=cnt;
	to[cnt]=v;
}void add1(int u,int v){
	nxt1[++cnt]=head1[u];
	head1[u]=cnt;
	to1[cnt]=v;
}void build(int p,int l,int r){
	ll[p]=l,rr[p]=r;
	if(l==r)return bh[l]=p,k=max(k,p),void();
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	add(p,p<<1);
	add(p,p<<1|1);
}void add(int p,int l,int r,int tl,int tr,int id){
	if(tl<=l&&r<=tr)return id!=p?add(id,p):void();
	int mid=l+r>>1;
	if(mid>=tl)add(p<<1,l,mid,tl,tr,id);
	if(mid<tr)add(p<<1|1,mid+1,r,tl,tr,id);
}stack<int>s;
void tarjan(int u){
	dfn[u]=low[u]=++id1;
	s.push(u);
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}else if(!belong[v])low[u]=min(low[u],low[v]);
	}if(dfn[u]==low[u]){
		id2++;
		while(1){
			int v=s.top();
			s.pop();
			belong[v]=id2;
			lmn[id2]=min(lmn[id2],ll[v]);
			rmx[id2]=max(rmx[id2],rr[v]);
			if(u==v)break;
		}
	}
}queue<int>q;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>x[i]>>r[i];
	memset(lmn,0x3f,sizeof lmn);
	build(1,1,n);
	for(int i=1;i<=n;i++){
		int ll=lower_bound(x+1,x+1+n,x[i]-r[i])-x,rr=upper_bound(x+1,x+1+n,x[i]+r[i])-x-1;
		add(1,1,n,ll,rr,bh[i]);
	}tarjan(1);
	cnt=0;
	for(int i=1;i<=k;i++)for(int j=head[i];j;j=nxt[j])if(belong[i]!=belong[to[j]])rd[belong[i]]++,add1(belong[to[j]],belong[i]);
	for(int i=1;i<=id2;i++)if(!rd[i])q.push(i);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head1[u];i;i=nxt1[i]){
			int v=to1[i];
			lmn[v]=min(lmn[u],lmn[v]);
			rmx[v]=max(rmx[u],rmx[v]);
			rd[v]--;
			if(!rd[v])q.push(v);
		}
	}for(long long i=1;i<=n;i++)ans=(ans+i*(rmx[belong[bh[i]]]-lmn[belong[bh[i]]]+1))%mod;
	cout<<ans;
	return 0;
}
```

（码风奇异，请见谅）
