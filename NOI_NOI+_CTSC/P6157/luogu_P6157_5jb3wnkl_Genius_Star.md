### 思路：

先考虑第一个问题，求一条链上两个点权不同的点 $x,y$，他的得分是 $w_x \bmod w_y$，要使得得分最大。

容易发现，记 $Max_1$ 为链上最大值，$Max_2$ 为链上严格次大值，则 $Max_2 \bmod Max_1=Max_2$ 是最大得分。

简单证明一下，定义序列 $a$ 是链上所有权值按照从小到大的排序所得，即满足 $a_1 \le a_2 \le a_3 \cdots a_{n-1} \le a_n$。

对于每个 $a_i$ 和 $a_j$，考虑如下两种情况：

- 如果 $a_i<a_j$，则 $a_i \bmod a_j = a_i$。

- 如果 $a_i > a_j$，则 $a_i \bmod a_j < a_j$。

对比这两种情况，显然情况 $1$ 一定能得到最优解。

那我们这题思路就出来了，考虑树剖 + 线段树维护链上的最大值和严格次大值，那小 A 的得分为 $Max_2$。

再考虑小 B，也考虑这样的思路，但是如果小 A 的两个点都被选了，如果整棵树上的最大值和严格次大值和小 A 相同，且数字只有一个，那么小 B 不能选这两个点，需要选整棵树上的严格第 $3$ 大和严格第 $4$ 大，小 B 的得分就是树上的严格第 $4$ 大。

则对于小 B 来说，需要维护严格前 $4$ 大，每次对于每一个数开一个桶，看一下小 A 的选数有没有影响到小 B，如果影响到，则用严格 $3,4$ 大去更新答案。

两个区间严格前 $4$ 大合并时，考虑归并排序的思路，逐一比较，放入新数组，这样会快一点儿。

时间复杂度：$O(N \log^2 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=100100,M=10001000,T=4; 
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
struct St{
	ll a,b,c,d;
};
struct Node{
	ll l,r;
	St Max;
}X[N<<2];
ll n,q,cnt,op,x,y;
ll X1[10],X2[5];
ll a[N],p[N],d[N],z[N],t[N];
ll A[N],B[N],W[N];
ll fa[N];
short f[M];
vector<ll> E[N];
inline void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs1(ll u,ll f){
	p[u]=1;
	for(auto v:E[u]){
		if(v==f)
		  continue;
		d[v]=d[u]+1;
		fa[v]=u;
		dfs1(v,u);
		p[u]+=p[v];
		if(p[v]>p[z[u]])
		  z[u]=v;
	}
}
inline void dfs2(ll u,ll k){
	t[u]=k;
	A[++cnt]=u;
	B[u]=cnt;
	W[cnt]=a[u];
	f[a[u]]++;
	if(!z[u])
	  return ;
	dfs2(z[u],k);
	for(auto v:E[u]){
		if(v==fa[u]||v==z[u])
		  continue;
		dfs2(v,v);
	}
}
inline St Union(St l, St r){
	X1[1]=l.a,X1[2]=l.b,X1[3]=l.c,X1[4]=l.d;
	X1[5]=r.a,X1[6]=r.b,X1[7]=r.c,X1[8]=r.d; 
	X2[1]=X2[2]=X2[3]=X2[4]=0;
	ll L=1,R=T+1;
	for(int i=1;i<=T;i++){
		while(L<=T&&X1[L]==X2[i-1])
		  L++;
		while(R<=2*T&&X1[R]==X2[i-1])
		  R++;
		if(L>T&&R>2*T)
		  break;
		if(L>T){
			X2[i]=X1[R++];
			continue;
		}
		if(R>2*T){
			X2[i]=X1[L++];
			continue;
		}
		if(X1[L]>X1[R])
		  X2[i]=X1[L++];
		else if(X1[L]<X1[R])
		  X2[i]=X1[R++];
		else{
			X2[i]=X1[L];
			L++,R++;
		}
	}
	return {X2[1],X2[2],X2[3],X2[4]};
}
inline void pushup(ll k){
	X[k].Max=Union(X[k<<1].Max,X[k<<1|1].Max);
}
inline void build(ll k,ll l,ll r){
	X[k].l=l,X[k].r=r;
	if(l==r){
		X[k].Max={W[l],0,0,0};
		return ;
	}
	ll mid=(l+r)>>1;
	build(k<<1,l,mid);
	build(k<<1|1,mid+1,r);
	pushup(k);
}
inline void add(ll k,ll i,ll v){
	if(X[k].l==i&&i==X[k].r){
		f[X[k].Max.a]--;
		X[k].Max.a+=v;
		f[X[k].Max.a]++;
		return ;
	}
	ll mid=(X[k].l+X[k].r)>>1;
	if(i<=mid)
	  add(k<<1,i,v);
	else
	  add(k<<1|1,i,v);
	pushup(k);
}
inline St qurey(ll k,ll l,ll r){
	if(X[k].l==l&&r==X[k].r)
	  return X[k].Max;
	ll mid=(X[k].l+X[k].r)>>1;
	if(r<=mid)
	  return qurey(k<<1,l,r);
	else if(l>mid)
	  return qurey(k<<1|1,l,r);
	else
	  return Union(qurey(k<<1,l,mid),qurey(k<<1|1,mid+1,r));
}
inline St Find(ll u,ll v){
	St ans={0,0,0,0};
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		St h=qurey(1,B[t[u]],B[u]);
		ans=Union(ans,h);
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	St h=qurey(1,B[u],B[v]);
	ans=Union(ans,h);
	return ans;
}
inline void solve(ll x,ll y){
	St t1=Find(x,y),t2=X[1].Max;
	ll a1=t1.a,a2=t1.b,b1=0,b2=0;
	if(!a2){
		puts("-1");
		return ;
	}
	ll x1=t2.a,x2=t2.b,x3=t2.c,x4=t2.d;
	if(f[a1]==1){
		if(x1==a1)
		  x1=0;
		if(x2==a1)
		  x2=0;
		if(x3==a1)
		  x3=0;
		if(x4==a1)
		  x4=0;
	}
	if(f[a2]==1){
		if(x1==a2)
		  x1=0;
		if(x2==a2)
		  x2=0;
		if(x3==a2)
		  x3=0;
		if(x4==a2)
		  x4=0;
	}
	b1=max({x1,x2,x3,x4});
	if(b1==x1)
	  b2=max({x2,x3,x4});
	if(b1==x2)
	  b2=max(x3,x4);
	if(b1==x3)
	  b2=x4;
	write(a2);
	putchar(' ');
	write(b2);
	putchar('\n');
}
int main(){
	n=read();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	for(int i=1;i<=n;i++)
	  a[i]=read();
	dfs1(1,1);
	dfs2(1,1);
	build(1,1,cnt);
	q=read();
	while(q--){
		op=read(),x=read(),y=read();
		if(!op)
		  add(1,B[x],y);
		else
		  solve(x,y);
	}
	return 0;
}
```
