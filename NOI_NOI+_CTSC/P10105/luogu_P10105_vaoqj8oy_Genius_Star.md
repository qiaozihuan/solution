### 思路：

我们只关心每个点往外最长的三条链，这个可以换根 DP 做一下，设三条链从大到小为 $a,b,c$。

那么每个询问我们就需要找一个点，满足这个点到三个点 $(x,y,z)$ 的距离是某个数，这个题目没有给出，但是可以根据给的三个数解个方程得到：

$$\begin{cases} x+y=u \\x+z=v\\ y+z=w\end{cases}$$

解方程得：

$$\begin{cases} x=u+v-w \\y=u-v+w\\ z=-u+v+w\end{cases}$$

设 $x \le y \le z$，则我们需要找到一个点满足 $x \le a,y \le b,z \le c$。

考虑三维偏序，第一维开桶倒着扫，第二维线段树下标，第三维区间最大值。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll N=200200,M=20,T=3; 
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
struct Node{
	ll l,r;
	ll data;
}X[N<<2];
struct St{
    ll x,y,z;
}W[N];
struct Pair{
	ll x,y;
	bool operator<(const Pair&rhs)const{
		if(x==rhs.x)
		  return y<rhs.y;
		return x<rhs.x;
	}
}Max[N][T];
ll n,q;
ll d[N],F[N][M];
ll ans[N];
vector<Pair> Q[N];
vector<ll> E[N],G[N];
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
void dfs1(ll u,ll fa){
    d[u]=d[fa]+1;
    ll son=0;
    for(ll i=0;i<3;i++)
	  Max[u][i]={0,u};
    for(auto v:E[u]){
    	if(v==fa)
    	  continue;
        son++;
        F[v][0]=u;
        for(ll j=1;j<20;j++)
		  F[v][j]=F[F[v][j-1]][j-1];
        dfs1(v,u);
        auto k=Max[v][0];
		k.x++;
        for(ll j=0;j<3;j++)
		  if(k.x>=Max[u][j].x)
		    swap(k,Max[u][j]);
    }
}
void dfs2(ll u,ll fa,Pair k){
    for(ll i=0;i<3;i++)
	  if(k.x>=Max[u][i].x)
	    swap(k,Max[u][i]);
    for(auto v:E[u]){
    	if(v==fa)
    	  continue;
        Pair t;
        if(Max[u][0].y==Max[v][0].y)
		  t=Max[u][1];
        else 
		  t=Max[u][0];
        t=max(t,k);
        t.x++;
        dfs2(v,u,t);
    }
}
ll lca(ll x,ll y){
    if(d[x]>d[y])
	  swap(x,y);
    for(ll i=M-1;i>=0;i--)
	  if(d[F[y][i]]>=d[x])
	    y=F[y][i];
    if(x==y)
	  return x;
    for(ll i=M-1;i>=0;i--)
	  if(F[x][i]!=F[y][i])
	    x=F[x][i],y=F[y][i];
    return F[x][0];
}
ll dis(ll x,ll y){
    return d[x]+d[y]-2*d[lca(x,y)];
}
ll get(ll x,ll y,ll k){
    ll z=lca(x,y);
    if(k>d[x]-d[z]){
        k=d[x]+d[y]-2*d[z]-k;
        x=y;
    }
    for(ll i=M-1;i>=0;i--)
	  if(d[x]-d[F[x][i]]<=k)
	    k-=d[x]-d[F[x][i]],x=F[x][i];
    return x;
}
void pushup(ll k){
    if(Max[X[k<<1].data][2].x>=Max[X[k<<1|1].data][2].x)
	  X[k].data=X[k<<1].data;
    else 
	  X[k].data=X[k<<1|1].data;
}
void build(ll k,ll l,ll r){
	X[k].l=l,X[k].r=r;
	if(l==r)
	  return ;
	ll mid=(l+r)>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
}
void update(ll k,ll i,ll x){
    if(X[k].l==i&&i==X[k].r){
        if(Max[x][2].x>=Max[X[k].data][2].x)
		  X[k].data=x;
        return;
    }
    ll mid=(X[k].l+X[k].r)>>1;
    if(i<=mid)
	  update(k<<1,i,x);
    else 
	  update(k<<1|1,i,x);
    pushup(k);
}
ll qurey(ll k,ll l,ll r){
    if(l==X[k].l&&X[k].r==r)
	  return X[k].data;
    ll mid=(X[k].l+X[k].r)>>1;
    if(r<=mid)
      return qurey(k<<1,l,r);
    else if(l>mid)
      return qurey(k<<1|1,l,r);
    else{
    	ll t1=qurey(k<<1,l,mid),t2=qurey(k<<1|1,mid+1,r);
    	if(Max[t1][2].x>=Max[t2][2].x)
    	  return t1;
    	else
    	  return t2;
	}
}
bool check(ll x,ll y,ll z,ll u,ll v,ll w,ll p){
    return dis(p,u)==x&&dis(p,v)==y&&dis(p,w)==z;
}
void print(ll a,ll b,ll c){
	write(a);
	putchar(' ');
	write(b);
	putchar(' ');
	write(c);
	putchar('\n');
}
void check(ll i){
    vector<ll> S;
    ll p=ans[i];
    S.push_back(W[i].x);
	S.push_back(W[i].y);
	S.push_back(W[i].z);
	sort(S.begin(),S.end());
    ll u=get(p,Max[p][0].y,S[2]);
	ll v=get(p,Max[p][1].y,S[1]);
	ll w=get(p,Max[p][2].y,S[0]);
    if(check(W[i].x,W[i].y,W[i].z,u,v,w,p))
      print(u,v,w);
    else if(check(W[i].x,W[i].y,W[i].z,u,w,v,p))
	  print(u,w,v);
    else if(check(W[i].x,W[i].y,W[i].z,v,u,w,p))
	  print(v,u,w);
    else if(check(W[i].x,W[i].y,W[i].z,v,w,u,p))
	  print(v,w,u);
    else if(check(W[i].x,W[i].y,W[i].z,w,u,v,p))
	  print(w,u,v);
    else
      print(w,v,u);
}
int main(){
    n=read();
    for(ll u,v,i=1;i<n;i++){
        u=read(),v=read();
        add(u,v);
    }
    dfs1(1,0);
	dfs2(1,0,{0,0});
	build(1,0,n);
    for(ll i=1;i<=n;i++)
	  G[Max[i][0].x].push_back(i);
    q=read();
    for(ll x,y,z,t1,t2,t3,i=1;i<=q;i++){
    	vector<ll> S;
    	x=read(),y=read(),z=read();
    	t1=(x+y-z)>>1,t2=(x-y+z)>>1,t3=(-x+y+z)>>1;
        W[i]={t1,t2,t3};
        S.push_back(t1);
		S.push_back(t2);
		S.push_back(t3);
		sort(S.begin(),S.end());
        Q[S[2]].push_back({i,S[1]});
    }
    for(ll i=n;i>=0;i--){
        for(ll x:G[i])
		  update(1,Max[x][1].x,x);
        for(Pair p:Q[i])
		  ans[p.x]=qurey(1,p.y,n);
    }
    for(ll i=1;i<=q;i++)
      check(i);
    return 0;
}
```
