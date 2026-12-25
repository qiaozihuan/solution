感觉其他题解都有点复杂了，给一个直接无脑优化 dp 的做法。

我们把 $i\to a_i$ 建图，那么每一个点的出边点的权值都要比它小，这必然形成了一颗内向基环树。

首先肯定先考虑树咋做。

不难想到设 $f_{i,j}$ 表示节点 $i$ 的权值为 $j$ 时的答案。

那么转移就是 $f_{x,i}=[h_x\not=i]c_x+\sum\limits_{u} \min\limits_{j\ge i} f_{u,j}$。这看起来就很想用线段树做。

我们把转移看成两步，每一步单独处理。

首先 $f_{x,i}=\sum\limits_{u} \min\limits_{j\ge i} f_{u,j}$，如果得到了 $g_{u}$ 为 $f_u$ 的后缀最小值数组，那么直接线段树合并就好了，而且在这样操作后，$f_x$ 本身就是它的后缀最小值数组，所以你会发现，转移完的 $f_u$ 只差一点就和 $g_u$ 一样了，差的地方在于 $f_{u,h_u}$ 比其它地方少加上了一个 $c_u$，而前面和后面都是单调的，于是我们可以把前面这一段全部与 $f_{u,h_u}$ 取最小值，这样就可以使得 $f_u$ 变成 $g_u$，注意到我们对线段树的操作只是想求出全局最小值，所以这个修改是可以通过打标记和下传实现的，或者，你也可以线段树上二分，把不合法的那一段区间覆盖成 $f_{u,h_u}$，但是取最小值标记好写一些所以我实现了第一种做法。

看看第二步，$f_{x,i}=f_{x,i}^\prime+[i\not=h_x]c_x$，直接分段再区间加就好了，这是很简单的。

所以你只用实现一个区间加，区间取最小值，维护区间最小值，线段树合并的线段树就完成了树的部分。

考虑一个基环树的情况。

发现基环树上的点权全部相同，设环上点集为 $S$，把环上的边断开，然后跑树形 dp 后，发现如果换上点权为 $x$ 时，答案就是 $\sum\limits_{u\in S}f_{u,x}$。发现这又是一个线段树合并的形式，那就把环上的这些线段树也合并一下就好了，最后的答案就是合并完的线段树中的全局最小值。

注意这是基环森林。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int tree[200005*60],tag[200005*60],minn[200005*60];
signed ls[200005*60],rs[200005*60],cnt;
int build(int now){
	now=++cnt;
	tree[now]=ls[now]=rs[now]=0;
	tag[now]=0;
	minn[now]=1e18;
	return now;
}
void pushminn(int now,int k){
	tree[now]=min(tree[now],k);
	minn[now]=min(minn[now],k);
}
void pushadd(int now,int k){
	tree[now]+=k;
	tag[now]+=k;
	minn[now]+=k;
}
void pushdown(int now){
	if(!ls[now]){
		ls[now]=build(ls[now]);
	}
	if(!rs[now]){
		rs[now]=build(rs[now]);
	}
	if(tag[now]){
		pushadd(ls[now],tag[now]);
		pushadd(rs[now],tag[now]);
		tag[now]=0;
	}
	pushminn(ls[now],minn[now]);
	pushminn(rs[now],minn[now]);
	minn[now]=1e18;
}
void pushup(int now){
	tree[now]=min(tree[ls[now]],tree[rs[now]]);
}
#define mid ((l+r)>>1)
int addmin(int now,int l,int r,int x,int y,int k){
	if(!now){
		now=build(now);
	}
	if(l>=x&&r<=y){
		pushminn(now,k);
		return now;
	}
	pushdown(now);
	if(mid>=x) ls[now]=addmin(ls[now],l,mid,x,y,k);
	if(mid<y) rs[now]=addmin(rs[now],mid+1,r,x,y,k);
	pushup(now);
	return now;
}
int add(int now,int l,int r,int x,int y,int k){
	if(!now){
		now=build(now);
	}
	if(x>y) return now;
	if(l>=x&&r<=y){
		pushadd(now,k);
		return now;
	}
	pushdown(now);
	if(mid>=x) ls[now]=add(ls[now],l,mid,x,y,k);
	if(mid<y) rs[now]=add(rs[now],mid+1,r,x,y,k);
	pushup(now);
	return now;
}
int merge(int a,int b,int l,int r){
	if(!a||!b) return a^b;
	if(!ls[a]&&!rs[a]){
		pushadd(b,tree[a]);
		return b;
	}
	else if(!ls[b]&&!rs[b]){
		pushadd(a,tree[b]);
		return a;
	}
	pushdown(a),pushdown(b);
	ls[a]=merge(ls[a],ls[b],l,mid);
	rs[a]=merge(rs[a],rs[b],mid+1,r);
	pushup(a);
	return a;
}
int ask(int now,int l,int r,int x){
	if(l==r){
		return tree[now];
	}
	pushdown(now);
	if(mid>=x) return ask(ls[now],l,mid,x);
	return ask(rs[now],mid+1,r,x);
}
#undef mid
int a[200005],h[200005],c[200005],b[200005],tot;
int n;
struct edge{
	int from,to;
}e[200005<<1];int head[200005],siz;
void addedge(int x,int y){
	e[++siz].to=y;
	e[siz].from=head[x],head[x]=siz;
}
int root[200005];
int du[200005],ci[200005],vis[200005];
vector<int> vec;
void get(int now){
	vis[now]=1;
	vec.push_back(now);
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(vis[u]) continue;
		get(u);
	}
}
void dfs(int now,int fa){
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa) continue;
		if(ci[u]) continue;
		dfs(u,now);
		int val=ask(root[u],1,tot,h[u]);
		root[u]=addmin(root[u],1,tot,1,h[u],val);
		root[now]=merge(root[now],root[u],1,tot);
	} 
	root[now]=add(root[now],1,tot,1,h[now]-1,c[now]);
	root[now]=add(root[now],1,tot,h[now]+1,tot,c[now]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>h[i]>>c[i];
		addedge(a[i],i);
		addedge(i,a[i]);
		b[i]=h[i];
		du[a[i]]++;
		du[i]++;ci[i]=1;
	}
	sort(b+1,b+1+n);
	tot=unique(b+1,b+1+n)-b-1;
	for(int i=1;i<=n;i++){
		h[i]=lower_bound(b+1,b+1+tot,h[i])-b;
	}
	queue<int> q;
	for(int i=1;i<=n;i++){
		if(du[i]==1){
			q.push(i);
			ci[i]=0;
		}
	}
	while(!q.empty()){
		int now=q.front();q.pop();
		for(int i=head[now];i;i=e[i].from){
			int u=e[i].to;
			du[u]--;
			if(du[u]==1){
				q.push(u);
				ci[u]=0;
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		vec.clear();
		get(i);
		vector<int> V;
		for(int u:vec){
			if(!ci[u]) continue;
			dfs(u,u);
			V.push_back(u);
		}
		for(int j=1;j<(int)V.size();j++){
			root[V[0]]=merge(root[V[0]],root[V[j]],1,tot);
		}
		ans+=tree[root[V[0]]];
	}
	cout<<ans;
}
/*
3
1 2 13
1 1 6
1 1 6
*/
```
