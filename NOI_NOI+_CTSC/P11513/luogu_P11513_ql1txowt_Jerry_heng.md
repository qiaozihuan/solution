（一）

萌新刚学线段树。一道细节比较多的线段树优化 DP。

先把这个树按照深度从小到大，同层里从左到右，就是 BFS 序列出。设 $u$ 的 BFS 序为 $a_u$。

那么询问的下属就是一段区间，考虑怎么求区间左右端点。

树上跑 DFS，那么 $u$ 的子树就是 $dfn_u\sim dfn_u+siz_u-1$。$siz_u$ 为子树大小。

将深度为 $d$ 的点插入一个 set 里，在这个 set 里二分即可。

![logo](https://cdn.luogu.com.cn/upload/image_hosting/tsuvj25c.png)

比如同时求 $2$ 号节点的 $2$ 层下属和 $4$ 号节点的 $1$ 层下属，只用保留绿色圈即可。

开一个支持区间赋值，求区间和的线段树来判断要操作的区间是否包含已经操作过的区间，如果包含则不继续操作。

这里将条件按照员工 $u_j$ 的深度从大到小排序，以保证先操作小区间。

求出左右端点后，把里面所有的点放入一个新开的区间，点的总和不会超过 $n$。

（二）

那么问题就转化为了给你一些集合，要求每个集合拿出一个数，使最大值和最小值的差最小。

设 $dp_i$ 表示以 $i$ 为最小数时最大数最小为几。

设当前集合内元素为 $a_1,a_2,a_3,\dots$。

将以 $1\sim a_1$ 为下标的 $dp$ 数组对 $a_1$ 取 $\max$。


将以 $a_1+1\sim a_2$ 为下标的 $dp$ 数组对 $a_2$ 取 $\max$。

$\dots$。

最终答案就是最小的 $dp_i-i+1$。

（三）

AC 代码。

```cpp
//2025-01-08 08:49:43
#include<bits/stdc++.h>
#define db double
#define pb push_back
#define eb emplace_back
#define fi first
#define se second
#define mkp make_pair
#define pii pair<int,int>
using namespace std;
bool MBE;
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-f;c=getchar();}
    while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
    return x*f; 
}
const int mxn=2e5+10;
int cnt,tot,dep[mxn],id[mxn],siz[mxn],dfn[mxn],id2[mxn],m,n,a[mxn],tag[mxn<<2],b[mxn],tree1[mxn<<2];
queue<int>q;
vector<int>E[mxn];
set<int>st[mxn],s[mxn];
pii qu[mxn];
bool cmp(pii x,pii y){
	return dep[x.fi]>dep[y.fi]||dep[x.fi]==dep[y.fi]&&x.se>y.se;
}
void dfs(int u,int f){
	dep[u]=dep[f]+1;
	dfn[u]=++tot,id[tot]=u;
	siz[u]=1;
	for(int v:E[u]){
		dfs(v,u);
		siz[u]+=siz[v];
	}
}
void change(int o,int l,int r){
	tree1[o]=r-l+1;
	tag[o]=1;
}
void pushdown1(int o,int l,int r){
	if(!tag[o])return;
	tag[o]=0;
	int mid=(l+r)>>1;
	change(o*2,l,mid),change(o*2+1,mid+1,r);
}
int query1(int o,int l,int r,int L,int R){
	if(L<=l&&r<=R)return tree1[o];
	pushdown1(o,l,r);
	int mid=(l+r)>>1;bool res=0;
	if(L<=mid)res+=query1(o*2,l,mid,L,R);
	if(R>mid)res+=query1(o*2+1,mid+1,r,L,R);
	return res;
}
void update1(int o,int l,int r,int L,int R){
	if(L<=l&&r<=R){
		change(o,l,r);
		return;
	}
	pushdown1(o,l,r);
	int mid=(l+r)>>1;
	if(L<=mid)update1(o*2,l,mid,L,R);
	if(R>mid)update1(o*2+1,mid+1,r,L,R);
	tree1[o]=tree1[o*2]+tree1[o*2+1];
}
void change(int o,int x){
	tag[o]=max(tag[o],x);
}
int query2(int o,int l,int r,int pos){
	if(l==r)return tag[o];
	int mid=(l+r)>>1;
	if(pos<=mid)return max(tag[o],query2(o*2,l,mid,pos));
	else return max(tag[o],query2(o*2+1,mid+1,r,pos));
}
void update2(int o,int l,int r,int L,int R,int val){
	if(L<=l&&r<=R){
		tag[o]=max(tag[o],val);
		return;
	}
	int mid=(l+r)>>1;
	if(L<=mid)update2(o*2,l,mid,L,R,val);
	if(R>mid)update2(o*2+1,mid+1,r,L,R,val);
}
signed main(){
    #ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
    freopen("out.txt","w",stdout);
    #endif
    n=read();
    for(int i=2;i<=n;i++){
    	int x=read();
    	E[x].eb(i);
    }
    q.push(1);
    while(!q.empty()){
    	int u=q.front();q.pop();
    	a[u]=++tot;id2[tot]=u;
    	for(int v:E[u])
    		q.push(v);
    }
    tot=0;
    dfs(1,0);
    for(int i=1;i<=n;i++)
    	st[dep[i]].insert(dfn[i]);
    m=read();
    for(int i=1;i<=m;i++){
    	qu[i].fi=read(),qu[i].se=read();
    }
    sort(qu+1,qu+m+1,cmp);
    for(int i=1;i<=m;i++){
    	int u=qu[i].fi,k=qu[i].se;
    	int d=dep[u]+k;
    	auto it=st[d].upper_bound(dfn[u]);
    	int l=*it;
    	it=st[d].upper_bound(dfn[u]+siz[u]-1);
    	it--;
    	int r=*it;
    	l=a[id[l]],r=a[id[r]];
    	if(query1(1,1,n,l,r))continue;
    	update1(1,1,n,l,r);
    	cnt++;
    	for(int j=l;j<=r;j++)
    		s[cnt].insert(id2[j]);
    }
    memset(tag,0,sizeof tag);
    int mn=n;
    for(int i=1;i<=cnt;i++){
    	int las=1,mx=0;
    	for(int j:s[i]){
    		mx=max(mx,j);
    		update2(1,1,n,las,j,j);
       		las=j+1;
    	}
    	mn=min(mn,mx);
    }
    int res=n+1,resl=0;
    for(int i=1;i<=mn;i++){
    	int p=query2(1,1,n,i);
    	if(p-i+1<res)res=p-i+1,resl=i;
    }
    printf("%d %d\n",resl,res+resl-1);
    bool MED;
    cerr<<(&MED-&MBE)/1048576.0<<" MB, "<<1000*clock()/CLOCKS_PER_SEC<<" ms\n";
    return 0;
}
```
