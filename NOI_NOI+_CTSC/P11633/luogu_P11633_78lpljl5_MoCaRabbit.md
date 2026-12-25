先用经典转化，通过每次给一个区间 $+1$ 的办法构造一个序列 $t$ 需要做 $t_1+\max(0,t_i-t_{i-1})$ 次。

你设 $dp_{i,j}$ 为 $t_i=j$ 的时候的最优价值。

然后你就会暴力 DP 了。

但此时这个 DP 好像优化不了啊。

你细究一下性质，就会发现你有时候一次操作没有用，你可以留到之后再做也不急。

所以你只有三种操作：

1. 增加 $t$ 到 $a_i$ 去杀人。

2. 减小 $t$ 到 $a_i-1$ 去救人。

3. 不动。

然后你会发现，你就可以离散化之后线段树维护了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
int n,m,a[1000010],b[1000010],u[2000010],T;
int t[4000010],d[4000010],tag[4000010];
inline void upd(int p,int v){
	t[p]+=v,d[p]+=v,tag[p]+=v;
}
inline void pushdown(int p){
	if(!tag[p]) return;
	upd(p*2,tag[p]),upd(p*2+1,tag[p]),tag[p]=0;
}
inline void update(int x,int v,int l=0,int r=T,int root=1){
	if(l==x && x==r){
		t[root]=max(t[root],v),d[root]=max(d[root],v+u[x]*m);
		return;
	}
	int mid=l+r>>1;
	pushdown(root);
	if(x<=mid) update(x,v,l,mid,root*2);
	else update(x,v,mid+1,r,root*2+1);
	t[root]=max(t[root*2],t[root*2+1]),d[root]=max(d[root*2],d[root*2+1]); 
}
inline void update2(int l,int r,int v,int x=0,int y=T,int root=1){
	if(l<=x && y<=r) return upd(root,v);
	int mid=x+y>>1;
	pushdown(root);
	if(l<=mid) update2(l,r,v,x,mid,root*2);
	if(mid<r) update2(l,r,v,mid+1,y,root*2+1);
	t[root]=max(t[root*2],t[root*2+1]),d[root]=max(d[root*2],d[root*2+1]); 
}
inline int ask(int l,int r,int x=0,int y=T,int root=1){
	if(l<=x && y<=r) return t[root];
	int mid=x+y>>1,ans=-1e18;
	pushdown(root);
	if(l<=mid) ans=max(ans,ask(l,r,x,mid,root*2));
	if(mid<r) ans=max(ans,ask(l,r,mid+1,y,root*2+1));
	return ans;
}
inline int ask2(int l,int r,int x=0,int y=T,int root=1){
	if(l<=x && y<=r) return d[root];
	int mid=x+y>>1,ans=-1e18;
	pushdown(root);
	if(l<=mid) ans=max(ans,ask2(l,r,x,mid,root*2));
	if(mid<r) ans=max(ans,ask2(l,r,mid+1,y,root*2+1));
	return ans;
}
inline void solve(){
	cin>>n>>m,T=0;
	for(int i=1;i<=n;i++) cin>>a[i]>>b[i],u[++T]=a[i],u[++T]=a[i]-1;
	sort(u,u+T+1);
	T=unique(u,u+T+1)-u-1;
	for(int i=1;i<=4*T;i++) t[i]=d[i]=-1e18,tag[i]=0;
	update(0,0);
	for(int i=1;i<=n;i++){
		int pos=lower_bound(u,u+T+1,a[i])-u;
		update(pos-1,ask(pos,T)),update(pos,ask2(0,pos-1)-a[i]*m),update2(pos,T,b[i]);
	}
	cout<<ask(0,T)<<"\n";
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--) solve(); 
	return 0;
} 
```
