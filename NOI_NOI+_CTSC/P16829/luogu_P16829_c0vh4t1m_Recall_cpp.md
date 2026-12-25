官方题解。

首先肯定要转 dfs 序变成序列操作。 

## Subtask 1

直接模拟即可。

## Subtask 2,3

菊花只涉及全局和单点操作。

链的部分分只有前缀操作。

## Subtask 4

注意到每个数的质因子个数不到 $10$ 个。

$\operatorname{lcm}$ 相当于每个质因子的指数都取到区间内 $a_i$ 的这一项质因子的指数的最大值（没有该质因子指数为 $0$）。

对每个质数开一个 ST 表，用来求 $l$ 块到 $r$ 块中的指数最大值。

预处理出 $l$ 块到 $r$ 块的 $\operatorname{lcm}$。

整块答案好求。

散块类似 P4168 的方法，判断有没有可能成为最大值，顺便记录每个质因数的指数最大值相较于整块的结果增加了多少。

时间复杂度 $O(n\sqrt n)$，约有一个 $10$ 的常数。


## Subtask 5

$\gcd$ 操作的本质和 $\operatorname{lcm}$ 类似，是将原来的质因子的指数和 $y$ 的指数取 $\min$。

因为 $a_i$ 较小，质数不多，考虑对每一个质数开一个吉司机线段树。

修改变为每一个质因数的区间取 $\min$，查询为区间 $\max$。

距离正解不远了。

## Subtask 6

一个数 $x$ 中，$> \sqrt x $ 的质因子最多出现 $1$ 次。

考虑根号分治，对于 $\le316$ 的质数，每个质数开一颗吉司机线段树，大约需要 $65$ 颗。

这一部分的做法和 Subtask 5 类似。

其中 $316$ 约为 $\sqrt {100000}$。

对于 $> 316$ 的质数，查询就是区间内所有不相同的数的乘积。

记录每一个大质数上一次出现的位置，对答案有贡献当且仅当 $i\in [l,r]$ 且 $lst_i<l$。

记每个点为 $(i,lst_i)$，查询即为求 $x\in[l,r],y<l$ 的点权积。

每次操作就是将所有不是 $y$ 因数的大质数变成 $1$。

这个长得就像偏序问题啊，考虑离线下来做。

每个数最多变成 $1$ 一次，现在问题在于如何快速找到这些数。

考虑再维护一个 beats 状物，存区间大质数的 $\operatorname{lcm}$，如果修改操作的 $y$ 是当前节点 $\operatorname{lcm}$ 的倍数，说明一整个区间都不用修改。

如果 $\operatorname{lcm}$ 为 $1$，说明一整个区间都被删光了。

否则，继续递归去找。

但是这个 $\operatorname{lcm}$ 肯定不能直接存，注意到如果 $\operatorname{lcm}$ 比 $10^5$ 大了，那么整个区间内一定有不是 $y$ 的因数的数，所以直接赋一个 $10^5 +1$ 即可。

然后就找到了所有修改操作删去的大质数的位置。

设删去的位置为 $i$，则修改可以看作在 $(i,lst_i),(nxt_i,i)$ 位置除以这个位置的数，在 $(nxt_i,lst_i)$ 位置乘上这个数。

把询问拆成两份，分别为 $[1,l-1]$ 和 $[l,r]$。

然后因为是离线的，所以要记录修改和查询的时间，初始序列的修改时间为 $0$。

修改对查询有贡献当且仅当修改的三维均小于等于查询。

然后就变成 cdq 的板子了。

代码如下。

```c++
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<ll,ll> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)/2)
namespace cute_fzj_kuai_ruarua{
	const ll mod=998244353;
	ll ksm(ll a,ll b){
		ll fac=1;
		while(b){
			if(b&1) fac=fac*a%mod;
			a=a*a%mod;
			b>>=1;
		}
		return fac;
	}
	struct beats{
		struct node{
			short mx,mxx;
			node(){
				mx=-1;
				mxx=-1;
			}
		}tr[400001];
		short tag[400001];
		short a[100001];
		void pushup(int x){
			tr[x].mx=max(tr[ls].mx,tr[rs].mx);
			tr[x].mxx=max(tr[ls].mxx,tr[rs].mxx);
			if(tr[ls].mx!=tr[x].mx) tr[x].mxx=max(tr[x].mxx,tr[ls].mx);
			if(tr[rs].mx!=tr[x].mx) tr[x].mxx=max(tr[x].mxx,tr[rs].mx);
		}
		void push_down(int x,int k){
			tr[x].mx=k;
			tag[x]=k;
		}
		void pushdown(int x){
			if(tag[x]==-1) return ;
			if(tr[ls].mx>tr[x].mx) push_down(ls,tag[x]);
			if(tr[rs].mx>tr[x].mx) push_down(rs,tag[x]);
			tag[x]=-1;
		}
		void build(int x,int l,int r){
			tag[x]=-1;
			if(l==r){
				tr[x].mx=a[l];
				return ;
			}
			build(ls,l,mid);
			build(rs,mid+1,r);
			pushup(x);
		}
		void update(int x,int l,int r,int L,int R,int k){
			if(tr[x].mx<=k) return ;
			if(l==r){
				tr[x].mx=k;
				return ;
			}
			if(L<=l&&r<=R){
				if(tr[x].mxx<k){
					push_down(x,k);
					return ;
				}
			}
			pushdown(x);
			if(L<=mid) update(ls,l,mid,L,R,k);
			if(R>mid) update(rs,mid+1,r,L,R,k);
			pushup(x);
		}
		int query(int x,int l,int r,int L,int R){
			if(tr[x].mx==0) return 0;
			if(L<=l&&r<=R) return tr[x].mx;
			pushdown(x);
			int ans=0;
			if(L<=mid) ans=max(ans,query(ls,l,mid,L,R));
			if(R>mid) ans=max(ans,query(rs,mid+1,r,L,R));
			return ans;
		}
	}b[66];
	int n,q,a[100005],pr[100005];
	int prime[100005],cnt=0;
	bool vis[100005];
	int inv[100005];
	int dfn[100005],siz[100005],tot=0,id[100005];
	int lst[100005],nxt[100005],tmp[100005];
	ll ans[100005];
	ve<int>t[100005];
	void dfs(int x,int fa){
		dfn[x]=++tot;
		id[tot]=x;
		siz[x]=1;
		for(auto y:t[x]){
			if(y==fa) continue;
			dfs(y,x);
			siz[x]+=siz[y];
		}
	}
	ll val[400005];
	ve<pair<pii,int> >upd;
	void pushup(int x){
		if(val[ls]==100001||val[rs]==100001) val[x]=100001;
		else{
			val[x]=min(100001ll,val[ls]*val[rs]/__gcd(val[ls],val[rs]));
		}
	}
	void build(int x,int l,int r){
		if(l==r){
			val[x]=pr[l];
			return ;
		}
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void getupd(int x,int l,int r,int L,int R,int k){
		if(val[x]==1) return ;
		if(k%val[x]==0) return ;
		if(l==r){
			upd.pb(mk(mk(l,lst[l]),inv[val[x]]));
			if(nxt[l]!=n+1) upd.pb(mk(mk(nxt[l],l),inv[val[x]]));
			if(nxt[l]!=n+1) upd.pb(mk(mk(nxt[l],lst[l]),val[x]));
			int lst_=lst[l];
			int nxt_=nxt[l];
			if(lst_){
				nxt[lst_]=nxt_;
			}
			if(nxt_!=n+1){
				lst[nxt_]=lst_;
			}
//			pr[l]=1;
			val[x]=1;
			return ;
		}
		if(L<=mid) getupd(ls,l,mid,L,R,k);
		if(R>mid) getupd(rs,mid+1,r,L,R,k);
		pushup(x);
	}
	struct up{
		int t,x,y;
		ll val;
		int opt,id;
		int f;
	}u[1000005];
	ll pw[100005][21];
	bool cmp(up x,up y){
		return x.x<y.x;
	}
	int m=0;
	ll c[1000005];
	void clear(){
		for(int i=0;i<=100001;i++) c[i]=1;
	}
	void add(int x,ll k){
		for(int i=x;i<=100001;i+=lowbit(i)){
			c[i]=c[i]*k%mod;
		}
	}
	ll query(int x){
		ll fac=1;
		for(int i=x;i;i-=lowbit(i)) fac=fac*c[i]%mod;
		return fac;
	}
	void cdq(int l,int r){
		if(l==r) return ;
		cdq(l,mid);
		cdq(mid+1,r);
		sort(u+l,u+mid+1,cmp);
		sort(u+mid+1,u+r+1,cmp);
		int now=l;
		for(int i=mid+1;i<=r;i++){
			while(now<=mid&&u[now].x<=u[i].x){
				if(u[now].opt==1){
					add(u[now].y+1,u[now].val);
				}
				now++;
			}
			if(u[i].opt==2){
				if(u[i].f==1) ans[u[i].id]=ans[u[i].id]*query(u[i].y+1)%mod;
				else ans[u[i].id]=ans[u[i].id]*ksm(query(u[i].y+1),mod-2)%mod;
			}
		}
		for(int i=l;i<now;i++) if(u[i].opt==1) add(u[i].y+1,ksm(u[i].val,mod-2));
	}
	void init(){
		for(int i=2;i<=100000;i++){
			if(!vis[i]){
				prime[++cnt]=i;
			}
			for(int j=1;j<=cnt&&i*prime[j]<=100000;j++){
				vis[i*prime[j]]=1;
				if(i%prime[j]==0) break;
			}
		}
		for(int i=1;i<=100000;i++) inv[i]=ksm(i,mod-2);
		for(int i=1;i<=100000;i++){
			pw[i][0]=1;
			for(int j=1;j<=20;j++) pw[i][j]=pw[i][j-1]*i%mod;
		}
	}
	void main(){
		init();
		clear();
		cin>>n>>q;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<n;i++){
			int x,y;
			cin>>x>>y;
			t[x].pb(y);
			t[y].pb(x);
		}
		dfs(1,0);
		for(int i=1;i<=n;i++){
			int x=a[i];
			for(int j=1;j<=65;j++){
				int cnt=0;
				while(x%prime[j]==0){
					cnt++;
					x/=prime[j];
				}
				b[j].a[dfn[i]]=cnt;
			}
			pr[dfn[i]]=x;
		}
		for(int i=1;i<=n;i++){
			lst[i]=tmp[pr[i]];
			tmp[pr[i]]=i;
		}
		for(int i=1;i<=100000;i++) tmp[i]=n+1;
		for(int i=n;i;i--){
			nxt[i]=tmp[pr[i]];
			tmp[pr[i]]=i;
		}
		for(int i=1;i<=n;i++){
			m++;
			u[m].t=0;
			u[m].x=i;
			u[m].y=lst[i];
			u[m].opt=1;
			u[m].val=pr[i];
		}
		build(1,1,n);
		for(int i=1;i<=65;i++) b[i].build(1,1,n);
		for(int i=1;i<=q;i++){
			int opt,x,l,r,y;
			cin>>opt>>x;
			l=dfn[x];
			r=dfn[x]+siz[x]-1;
			if(opt==1){
				cin>>y;
				upd.clear();
				x=y;
				for(int j=1;j<=65;j++){
					int cnt=0;
					while(x%prime[j]==0){
						cnt++;
						x/=prime[j];
					}
					b[j].update(1,1,n,l,r,cnt);
				}
				getupd(1,1,n,l,r,y);
				for(auto y:upd){
					m++;
					u[m].t=i;
					u[m].x=y.fi.fi;
					u[m].y=y.fi.se;
					u[m].val=y.se;
					u[m].opt=1;
				}
			}else{
				ans[i]=1;
				for(int j=1;j<=65;j++){
					ans[i]=ans[i]*pw[prime[j]][b[j].query(1,1,n,l,r)]%mod;
				}
				m++;
				u[m].opt=2;
				u[m].t=i;
				u[m].id=i;
				u[m].x=r;
				u[m].y=l-1;
				u[m].f=1;
				m++;
				u[m].opt=2;
				u[m].t=i;
				u[m].id=i;
				u[m].x=l-1;
				u[m].y=l-1;
				u[m].f=-1;
			}
		}
		cdq(1,m);
		for(int i=1;i<=q;i++){
			if(ans[i]) cout<<ans[i]<<endl;
		}
	}
}
using namespace cute_fzj_kuai_ruarua;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cute_fzj_kuai_ruarua::main();
	return 0;
}
```
