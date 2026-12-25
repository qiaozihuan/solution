### 思路：

**建议添加“树链剖分”和“分块”标签。**

因为答案肯定满足单调性，即如果使得最低驾驶速度为 $x$，那么 $x$ 之后的都可以实现。

所以可以对于每次询问二分答案，现在来确定上界和下界：

- 下界：社区 $a_i$ 到社区 $b_i$ 之间都不升级的速度的最小值。

- 上界：社区 $a_i$ 到社区 $b_i$ 之间都升级的速度的最小值。

直接去找的话复杂度是 $O(N)$ 的，肯定不优，发现是在树的两个简单路径间查询最小值，可以用树链剖分进行维护。

先将原树的边权转点权，即对于一条边 $(u_i,v_i)$，将边权转化为深度较深的点的点权。

这样维护一个最小值线段树，每次跳重链查询重链最小值，时间复杂度为 $O(\log^2 N)$。（注意当两个点在同一条重链时，不能将深度较低的点权算入答案，因为那记录的是它和它父亲的边权，不在查询范围内）

确立范围 $[L,R]$ 后，现在想想怎么写 ``check`` 函数。

设我们判断 $x$ 是否满足，即需要找到两点的简单路径间所有速度在 $x$ 以下的点升级所花费的总价钱 $sum$，判断 $sum$ 是否小于 $e_i$ 即可。

现在重点是找到两点的简单路径间所有速度在 $x$ 以下的点升级所花费的总价钱 $sum$。

发现还是可以用树链剖分来维护，每次查询一条链上速度在 $x$ 以下的点升级所花费的总价钱，感觉线段树好像没办法直接维护，如果开权值线段树的话树上主席树本蒻蒻又不会。

发现此题时限开的很大，于是就可以使用**分块**大法！

记 $V_{i,j}$ 表示第 $i$ 个块第 $j$ 大的元素。（对每个块直接暴力排序即可，复杂度为 $O(N \log \sqrt{N})$）

记 $S_{i,j}$ 表示第 $i$ 个块内前面 $j$ 大的元素升级所需要的总价钱。

那么我们查询一条重链，如果在同一个块，直接暴力就行；否则，先对散块进行暴力，对于整块 $i$ 二分出第一个大于等于 $x$ 的位置 $id+1$，则 $id$ 为小于 $x$ 且最接近 $x$ 的位置。

那么 $1 \sim id$ 都是小于 $x$ 的，都需要升级，那么可以累加答案为 $S_{i,id}$。

这样时间复杂度为：$O(Q \times \log^2 N \times \sqrt{N})$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=100100,M=sqrt(N)+100,INF=1e16; 
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
class Edge{
public:
	ll v;
	ll w1,w2;
	ll data;
};
class Node{
public:
	ll l,r;
	ll Min1,Min2;
}X[N<<2];
class Min{
public:
	ll x,y;
	Min(ll _x,ll _y){
		x=_x;
		y=_y;
	}
	Min(){};
	friend Min min(const Min &a,const Min &b){
		Min h;
		h.x=min(a.x,b.x);
		h.y=min(a.y,b.y);
		return h;
	}
};
struct St{
	ll x,y;
	bool operator<(const St&rhs)const{
		return x<rhs.x;
	}
	bool operator<(const ll&rhs)const{
		return x<rhs;
	}	
};
ll T,n,l,r,x,y,k,q,h,cnt=0;
ll fa[N],d[N],p[N],z[N],t[N];
ll w1[N],w2[N],c[N];
ll A[N],B[N],K[N],W1[N],W2[N],C[N];
ll L[N],R[N],H[M];
ll S[M][M];
St V[M][M];
vector<Edge> E[N];
void add(ll u,ll v,ll w1,ll w2,ll c){
	E[u].push_back({v,w1,w2,c});
	E[v].push_back({u,w1,w2,c});
}
void dfs1(ll u,ll f){
	p[u]=1;
	for(auto t:E[u]){
		ll v=t.v;
		if(v==f)
		  continue;
		fa[v]=u;
		d[v]=d[u]+1;
		w1[v]=t.w1,w2[v]=t.w2,c[v]=t.data;
		dfs1(v,u);
		p[u]+=p[v];
		if(p[v]>p[z[u]])
		  z[u]=v; 
	}
}
void dfs2(ll u,ll k){
	A[u]=++cnt;
	B[cnt]=u;
	t[u]=k;
	W1[cnt]=w1[u],W2[cnt]=w2[u],C[cnt]=c[u];
	if(!z[u])
	  return ;
	dfs2(z[u],k);
	for(auto t:E[u]){
		ll v=t.v;
		if(v==fa[u]||v==z[u])
		  continue;
		dfs2(v,v);
	}
}
void pushup(ll k){
	X[k].Min1=min(X[k<<1].Min1,X[k<<1|1].Min1);
	X[k].Min2=min(X[k<<1].Min2,X[k<<1|1].Min2);
}
void init(ll x){
	ll l=L[x],r=R[x];
	H[x]=0;
	for(int i=l;i<=r;i++)
	  V[x][++H[x]]={W1[i],C[i]};
	sort(V[x]+1,V[x]+H[x]+1);
	for(int i=1;i<=H[x];i++)
	  S[x][i]=S[x][i-1]+V[x][i].y;
}
void init(){
	ll k=sqrt(n);
	T=n/k;
	if(n%k!=0)
	  T++;
	for(int i=1;i<=T;i++){
		L[i]=(i-1)*k+1;
		R[i]=i*k;
	} 
	R[T]=n;
	for(int i=1;i<=n;i++)
	  K[i]=(i-1)/k+1;
	for(int i=1;i<=T;i++)
	 init(i);
}
void build(ll k,ll l,ll r){
	X[k].l=l,X[k].r=r;
	if(l==r){
		if(l==1)
		  X[k].Min1=X[k].Min2=INF;
		else{
			X[k].Min1=W1[l];
			X[k].Min2=W2[l];			
		}
		return ;
	}
	ll mid=(l+r)>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
	pushup(k);
}
Min qurey(ll k,ll l,ll r){
	if(X[k].l==l&&r==X[k].r)
	  return {X[k].Min1,X[k].Min2};
	ll mid=(X[k].l+X[k].r)>>1;
	if(r<=mid)
	  return qurey(k<<1,l,r);
	else if(l>mid)
	  return qurey(k<<1|1,l,r);
	else
	  return min(qurey(k<<1,l,mid),qurey(k<<1|1,mid+1,r));
}
Min Find(ll u,ll v){
	Min ans(INF,INF);
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		ans=min(ans,qurey(1,A[t[u]],A[u]));
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	if(u!=v)
	  ans=min(ans,qurey(1,A[u]+1,A[v]));
	return ans;
}
ll Find(ll x,ll y,ll z){
	ll ans=0;
	ll l=K[x],r=K[y];
	if(l==r){
		for(int i=x;i<=y;i++)
		  if(W1[i]<z)
		    ans+=C[i];
	}
	else{
		for(int i=x;i<=R[l];i++)
		  if(W1[i]<z)
		    ans+=C[i];
		for(int i=L[r];i<=y;i++)
		  if(W1[i]<z)
		    ans+=C[i];	
		for(int i=(l+1);i<=(r-1);i++){
			if(V[i][1].x>=z)
			  continue;
			ll t=lower_bound(V[i]+1,V[i]+H[i]+1,z)-(V[i]+1);
			ans+=S[i][t];
		}	
	}
	return ans;
}
bool check(ll u,ll v,ll z,ll k){
	ll ans=0;
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		ans+=Find(A[t[u]],A[u],k);
		u=fa[t[u]];
		if(ans>z)
		  return 0;
	}	
	if(d[u]>d[v])
	  swap(u,v);
	if(u!=v)
	  ans+=Find(A[u]+1,A[v],k);
	if(ans>z)
	  return 0;
	return 1;
}
int main(){
	n=read();
	for(int u,v,a,b,c,i=1;i<n;i++){
		u=read(),v=read(),a=read(),b=read(),c=read();
		add(u,v,a,c,b);
	}
	dfs1(1,1);
	dfs2(1,1);
	build(1,1,cnt);
	init();
	q=read();
	while(q--){
		x=read(),y=read(),h=read();
		Min k=Find(x,y);
		l=k.x,r=k.y;
		while(l<r){
			ll mid=(l+r+1)>>1;
			if(check(x,y,h,mid))
			  l=mid;
			else
			  r=mid-1;
		}
		write(l);
		putchar('\n');
	}
	return 0;
}
```
