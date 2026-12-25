## 1、概念

重儿子：一个节点的儿子中，子树大小最大的儿子。

轻儿子：不是重儿子的儿子。

重边：一个节点连向她重儿子的边。

重链：一条全是重边的链。显然最上面的节点是轻儿子。

下图就是一棵剖好的树：

![](https://cdn.luogu.com.cn/upload/image_hosting/f113x2hd.png)

摘自 oi-wiki。

## 2、性质

1、一个节点会且只会被包含在一条重链中，轻儿子链顶，重儿子在链里。

2、设当前子树大小为 $n$，那么一个轻儿子的子树大小 $\le \frac n 2$，显然如果大于 $\frac n 2$ 那么没有一个儿子比她大，她就是重儿子了。

3、一个树的重链数量是 $\log n$ 级别的。由 2 可知每经过一个轻儿子子树大小就会除以 $2$。

## 3、树剖实现 LCA

记 $son_x$ 为 $x$ 的重儿子，$size_x$ 为 $x$ 的子树大小，$top_x$ 为 $x$ 所在的重链的链顶，$fa_x$ 为 $x$ 的父亲，$d_x$ 为 $x$ 的深度，即到根的距离。

预处理两个 dfs，第一个求子树大小和重儿子和父亲和深度，第二个求 $top$。

```cpp
inline void dfs1(int x){
	siz[x]=1;
	for(auto i:v[x]){
		if(i!=fa[x]){
			d[i]=d[x]+1,fa[i]=x;
			dfs1(i);
			siz[x]+=siz[i];
			if(siz[i]>siz[son[x]]) son[x]=i;//找重儿子
		}
	}
}
inline void dfs2(int x){
	if(!son[x])return;
	top[son[x]]=top[x],dfs2(son[x]);//先遍历重儿子
	for(auto i:v[x]){
		if(!top[i]) top[i]=i,dfs2(i);
	}
}
```

求 LCA 时，如果不在同一条重链上，先跳深度大的链，在同一条重链上，深度小的就是 LCA。时间复杂度 $O(\log n)$，由性质 3 可得。

```cpp
inline int LCA(int x,int y){
	int fx=top[x],fy=top[y];
	while(fx!=fy){
		if(d[fx]<d[fy]) swap(fx,fy),swap(x,y);//跳深度大的
		x=fa[fx],fx=top[x];//到下一条重链上
	}
	return d[x]<d[y]?x:y;
}
```

## 4、本题实现

记 $seg_x$ 为 $x$ 在数列上的位置，$rev_x$ 为数列上 $x$ 表示的节点，对于 $x$ 有 $rev_{seg_x}=x$。第二次 dfs 时处理出来。

遍历时先走重儿子，因为这样重链的上的点可以看作序列上一段区间。

例如这棵树：

![](https://cdn.luogu.com.cn/upload/image_hosting/tu0q28q3.png)

红链可以看作区间 $[1,5]$，蓝链可看作区间 $[8,10]$。$8$ 是区间 $[6,6]$，$10$ 是区间 $[7,7]$。

```cpp
inline void dfs1(int x){
	siz[x]=1;
	for(auto i:v[x]){
		if(i!=fa[x]){
			d[i]=d[x]+1,fa[i]=x;
			dfs1(i);
			siz[x]+=siz[i];
			if(siz[i]>siz[son[x]]) son[x]=i;
		}
	}
}
inline void dfs2(int x){
	if(!son[x])return;
	seg[son[x]]=++seg[0],rev[seg[0]]=son[x];//使同一条重链上区间连续
	top[son[x]]=top[x],dfs2(son[x]);
	for(auto i:v[x]){
		if(!top[i]){
			seg[i]=++seg[0],rev[seg[0]]=i;
			top[i]=i,dfs2(i);
		}
	}
}
```

不难发现找两点的路径其实就是找 LCA，跳重链时修改算共献即可，最后在同一条链上时也有贡献。

初始序列 $[1,1,4,5,1,4,1,1,4,5]$。

映射到树对应的序列 $[1,1,5,1,4,1,5,4,1,4]$。

![](https://cdn.luogu.com.cn/upload/image_hosting/tu0q28q3.png)

当对 $6$ 到 $9$ 的路径加 $1$ 时，先跳蓝链，序列变为 $[1,1,5,1,4,1,5,5,2,5]$，现在她们都在红链上，再修改红链，序列变为 $[2,2,6,2,5,1,5,5,2,5]$。


```cpp
inline int QSUM(int x,int y){
	int fx=top[x],fy=top[y],res=0;
	while(fx!=fy){
		if(d[fx]<d[fy]) swap(x,y),swap(fx,fy);
		res+=query(1,1,seg[0],seg[fx],seg[x]);
		x=fa[fx],fx=top[x]; 
	}
	if(d[x]>d[y]) swap(x,y);
	res+=query(1,1,seg[0],seg[x],seg[y]);
	return res; 
} 
inline void Modify(int x,int y,int z){
	int fx=top[x],fy=top[y];
	while(fx!=fy){
		if(d[fx]<d[fy]) swap(x,y),swap(fx,fy);
		modify(1,1,seg[0],seg[fx],seg[x],z);
		x=fa[fx],fx=top[x]; 
	}
	if(d[x]>d[y]) swap(x,y);
	modify(1,1,seg[0],seg[x],seg[y],z);//同一条重链时
}
```

修改子树和询问子树，注意到 $seg_x$ 是 $x$ 的进栈时间，出栈时一共经过了 $size_x-1$ 个点，所以出栈时间是 $seg_x+size_x-1$，她的子树在序列上就是区间 $[seg_x,seg_x+size-1]$。因为线段树是 $O(\log n)$ 的所以算上树剖是 $O(n \log^2 n)$。
 
```cpp
#include<bits/stdc++.h>
#define N 100005
#define rd read()
#define int long long
using namespace std;
int m,n,rt,md,x,y,z,op,a[N];
int siz[N],d[N],son[N],seg[N],rev[N],fa[N],top[N];
int tag[N<<2],tr[N<<2];
vector<int>v[N];
inline int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
			f=-1;
		ch=getchar();
	}
	while(ch>='0' && ch<='9')
		x=x*10+ch-'0',ch=getchar();
	return x*f;
}
inline void dfs1(int x){
	siz[x]=1;
	for(auto i:v[x]){
		if(i!=fa[x]){
			d[i]=d[x]+1,fa[i]=x;
			dfs1(i);
			siz[x]+=siz[i];
			if(siz[i]>siz[son[x]]) son[x]=i;
		}
	}
}
inline void dfs2(int x){
	if(!son[x])return;
	seg[son[x]]=++seg[0],rev[seg[0]]=son[x];
	top[son[x]]=top[x],dfs2(son[x]);
	for(auto i:v[x]){
		if(!top[i]){
			seg[i]=++seg[0],rev[seg[0]]=i;
			top[i]=i,dfs2(i);
		}
	}
}
inline void add(int k,int l,int r,int v){
	tr[k]=(tr[k]+(r-l+1)*v)%md;
	tag[k]=(tag[k]+v)%md;
}
inline void pushdown(int k,int l,int r){
	if(tag[k]){
		int mid=l+r>>1;
		add(k<<1,l,mid,tag[k]);
		add(k<<1|1,mid+1,r,tag[k]);
		tag[k]=0;
	}
}
inline void pushup(int k){tr[k]=tr[k<<1]+tr[k<<1|1];}
inline void build(int k,int l,int r){
	if(l==r){tr[k]=a[rev[l]];return;}
	int mid=l+r>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
	pushup(k);
}
inline void modify(int k,int l,int r,int x,int y,int v){
	if(x<=l&&r<=y){add(k,l,r,v);return;}
	int mid=l+r>>1;
	pushdown(k,l,r);
	if(x<=mid) modify(k<<1,l,mid,x,y,v);	
	if(y>mid) modify(k<<1|1,mid+1,r,x,y,v);
	pushup(k);
}//正常线段树
inline int query(int k,int l,int r,int x,int y){
	if(x<=l&&r<=y) return tr[k];
	int mid=l+r>>1,res=0;
	pushdown(k,l,r);
	if(x<=mid) res+=query(k<<1,l,mid,x,y);
	if(y>mid) res+=query(k<<1|1,mid+1,r,x,y);
	return res; 
}
inline int QSUM(int x,int y){
	int fx=top[x],fy=top[y],ans=0;
	while(fx!=fy){
		if(d[fx]<d[fy]) swap(x,y),swap(fx,fy);
		ans+=query(1,1,seg[0],seg[fx],seg[x]);
		x=fa[fx],fx=top[x]; 
	}
	if(d[x]>d[y]) swap(x,y);
	ans+=query(1,1,seg[0],seg[x],seg[y]);
	return ans; 
} 
inline void Modify(int x,int y,int z){
	int fx=top[x],fy=top[y];
	while(fx!=fy){
		if(d[fx]<d[fy]) swap(x,y),swap(fx,fy);
		modify(1,1,seg[0],seg[fx],seg[x],z);
		x=fa[fx],fx=top[x]; 
	}
	if(d[x]>d[y]) swap(x,y);
	modify(1,1,seg[0],seg[x],seg[y],z); 
} 
signed main(){
	cout.tie(0);
	n=rd,m=rd,rt=rd,md=rd;
	for(int i=1;i<=n;i++) a[i]=rd;
	for(int i=1;i<n;i++){
		x=rd,y=rd;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	d[rt]=seg[rt]=seg[0]=1;
	top[rt]=rev[1]=rt;
	dfs1(rt);dfs2(rt);build(1,1,seg[0]);
	for(int i=1;i<=m;i++){
		op=rd,x=rd;
		if(op==1) y=rd,Modify(x,y,rd);
		if(op==2) cout<<QSUM(x,rd)%md<<'\n';
		if(op==3) modify(1,1,seg[0],seg[x],seg[x]+siz[x]-1,rd);
		if(op==4) cout<<query(1,1,seg[0],seg[x],seg[x]+siz[x]-1)%md<<'\n';
	}
	return 0;
} 
```
