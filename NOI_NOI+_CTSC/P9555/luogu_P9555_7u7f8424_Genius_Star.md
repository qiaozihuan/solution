### 思路：

注意到，每时每刻篮筐内只有 $5$ 种状态，分别为：

- 没有鱼。

- 有一条阳鱼。

- 有一条阴鱼。

- 有两条阴鱼。

- 有两条阳鱼。

则我们可以使用线段树维护区间以 $5$ 种状态进入后分别得到的贡献和离开时篮筐内的状态，则状态转移为：

$$data_i=Ldata_i+Rdata_{Lend_i}$$

$$end_i=Rend_{Lend_i}$$

那么对于一条链上的查询，考虑树链剖分算法，将路径的链都提取出来。

但是这样会有一个顺序的问题，从 $u \to v$ 和从 $v \to u$ 的答案是不一样的。

所以不仅要维护 $[l,r]$ 区间从 $l \to r$ 的贡献，还要维护 $r \to l$ 的贡献。

时间复杂度为 $O((N+Q) \log N)$。

**常数偏大，谨慎使用！**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll N=100100,M=6; 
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
// 1:00,2:01,3:10,4:20,5:02
class St{
public:
	ll data[M]; // 以状态 i 进入后数量为 data[i] 
	ll end[M]; // 以状态 i 出来后状态为 end[i] 
	St(){
		for(int i=1;i<M;i++)
		  end[i]=i;
		memset(data,0,sizeof(data));
	}
	bool empty(){
		for(int i=0;i<M;i++)
		  if(data[i]||end[i])
		    return 0;
		return 1;
	}
	void init(ll x){
		memset(data,0,sizeof(data));
		if(x){
			end[1]=2;
			end[2]=5;
			end[3]=1;
			data[3]=1;
			end[4]=3;
			data[4]=1;
			end[5]=5;
		}
		else{
			end[1]=3;
			end[2]=1;
			data[2]=1;
			end[3]=4;
			end[4]=4;
			end[5]=2;
			data[5]=1;
		}
	}
};
struct Node{
	ll l,r;
	St h,t;
}X[N<<2];
ll n,m,cnt,op,x,y;
ll a[N],d[N],p[N],t[N],z[N],fa[N];
ll A[N],B[N];
vector<ll> E[N];
vector<St> V;
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
void dfs1(ll u,ll f){
	p[u]=1;
	for(auto v:E[u]){
		if(v==f)
		  continue;
		fa[v]=u;
		d[v]=d[u]+1;
		dfs1(v,u);
		p[u]+=p[v];
		if(p[v]>p[z[u]])
		  z[u]=v;
	}
}
void dfs2(ll u,ll k){
	++cnt;
	A[u]=cnt;
	B[cnt]=u;
	t[u]=k;
	if(!z[u])
	  return ;
	dfs2(z[u],k);
	for(auto v:E[u]){
		if(v==z[u]||v==fa[u])
		  continue;
		dfs2(v,v);
	}
}
St Union(St x,St y){
	if(x.empty())
	  return y;
	St ans;
	for(int i=1;i<M;i++){
		ans.data[i]=x.data[i]+y.data[x.end[i]];
		ans.end[i]=y.end[x.end[i]];
	}
	return ans;
}
void pushup(ll k){
	X[k].h=Union(X[k<<1].h,X[k<<1|1].h);
	X[k].t=Union(X[k<<1|1].t,X[k<<1].t);
}
void build(ll k,ll l,ll r){
	X[k].l=l,X[k].r=r;
	if(l==r){
		X[k].h.init(a[B[l]]);
		X[k].t.init(a[B[l]]);
		return ;
	}
	ll mid=(X[k].l+X[k].r)>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
	pushup(k);
}
void add(ll k,ll i,ll v){
	if(X[k].l==i&&i==X[k].r){
		X[k].h.init(v);
		X[k].t.init(v);
		return ;
	}
	ll mid=(X[k].l+X[k].r)>>1;
	if(i<=mid)
	  add(k<<1,i,v);
	else
	  add(k<<1|1,i,v);
	pushup(k);
}
St qurey(ll k,ll l,ll r){
	if(X[k].l==l&&r==X[k].r)
	  return X[k].h;
	ll mid=(X[k].l+X[k].r)>>1;
	if(r<=mid)
	  return qurey(k<<1,l,r);
	else if(l>mid)
	  return qurey(k<<1|1,l,r);
	else
	  return Union(qurey(k<<1,l,mid),qurey(k<<1|1,mid+1,r));
}
St qureyReverse(ll k,ll l,ll r){
	if(X[k].l==l&&r==X[k].r)
	  return X[k].t;
	ll mid=(X[k].l+X[k].r)>>1;
	if(r<=mid)
	  return qureyReverse(k<<1,l,r);
	else if(l>mid)
	  return qureyReverse(k<<1|1,l,r);
	else
	  return Union(qureyReverse(k<<1|1,mid+1,r),qureyReverse(k<<1,l,mid));
}
St qurey(ll u,ll v){
	St l,r;
	while(t[u]!=t[v]){
		if(d[t[u]]>d[t[v]]){
			l=Union(l,qureyReverse(1,A[t[u]],A[u]));
			u=fa[t[u]];
		}
		else{
			r=Union(qurey(1,A[t[v]],A[v]),r);
			v=fa[t[v]];
		}
	}
	if(d[u]>d[v])
	  l=Union(l,qureyReverse(1,A[v],A[u]));
	else
	  r=Union(qurey(1,A[u],A[v]),r);
	return Union(l,r);
}
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)
	  a[i]=read();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	dfs1(1,1);
	dfs2(1,1);
	build(1,1,cnt);
	while(m--){
		op=read(),x=read();
		if(op==1){
			a[x]^=1ll;
			add(1,A[x],a[x]); 
		}
		else{
			y=read();
			write(qurey(x,y).data[1]);
			putchar('\n');
		}
	}
	return 0;
}
```
