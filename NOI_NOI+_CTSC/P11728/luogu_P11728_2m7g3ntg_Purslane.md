# Solution

容易发现每个机器人的位置关于时间是分段一次函数，而段的总和为 $O(n+m)$。

而 $|x| = \max\{x,-x\}$，所以对于每个机器人用李超线段树维护 $pos(t)$ 和 $-pos(t)$ 的最大值即可，复杂度 $O(n \log^2 V + q \log V)$。

```cpp
#include<bits/stdc++.h>
#define ll long long 

#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int r,n,m,q,a[MAXN];
ll lstt[MAXN],lstk[MAXN],lstx[MAXN];
namespace DS{
	const int MAXM=1e7+10;
	#define mid (l+r>>1)
	struct Seg {int k;ll b;bool op;ll f(ll x) {return k*x+b;}}t[MAXM];
	int ls[MAXM],rs[MAXM],tot;
	void update(int &u,int l,int r,int x,int y,Seg sg) {
		if(x>y) return ;
		if(!u) u=++tot;
		if(x<=l&&r<=y) {
			if(!t[u].op) return t[u]=sg,void();
			if(t[u].f(mid)<sg.f(mid)) swap(t[u],sg);
			if(l==r) return ;
			if(t[u].k>sg.k) update(ls[u],l,mid,x,y,sg);
			else update(rs[u],mid+1,r,x,y,sg);
			return ;
		}
		if(x<=mid) update(ls[u],l,mid,x,y,sg);
		if(y>mid) update(rs[u],mid+1,r,x,y,sg);
		return ;
	}	
	ll query(int u,int l,int r,int pos){
		ll ans=0;
		if(!u) return 0;
		if(t[u].op) ans=max(ans,t[u].f(pos));
		if(l==r) return ans;
		if(pos<=mid) return max(ans,query(ls[u],l,mid,pos));
		else return max(query(rs[u],mid+1,r,pos),ans);
	}
};
vector<int> qr;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) cin>>a[i],lstx[i]=a[i];
	ffor(i,1,m) {
		int t; string S;
		cin>>t>>S;
		if(S=="command") {
			int id;ll nv;
			cin>>id>>nv;
			//lstt[id]~t-1
			DS::update(r,0,1000000000,lstt[id],t-1,{lstk[id],lstx[id]-1ll*lstt[id]*lstk[id],1});
			DS::update(r,0,1000000000,lstt[id],t-1,{-lstk[id],-lstx[id]+1ll*lstt[id]*lstk[id],1});
			lstx[id]+=(t-lstt[id])*lstk[id],lstt[id]=t,lstk[id]=nv;
		}
		else qr.push_back(t);
	}
	ffor(id,1,n) {
		int t=1000000000;
		DS::update(r,0,1000000000,lstt[id],t-1,{lstk[id],lstx[id]-1ll*lstt[id]*lstk[id],1});
		DS::update(r,0,1000000000,lstt[id],t-1,{-lstk[id],-lstx[id]+1ll*lstt[id]*lstk[id],1});	
	}
	for(auto id:qr) cout<<DS::query(r,0,1000000000,id)<<'\n';
	return 0;
}
```
