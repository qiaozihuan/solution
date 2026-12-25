# 前言
赛时就会了个 $n\sqrt{n}\log^2{n}$ 的做法经过一同计算（~~瞎几把算~~）成功算出比暴力还慢的时间复杂度，就没打了。
# 思路
首先我们发现区间查询，果断上莫队但是我们发现我们不太好维护删除一个点之后的答案，所以考虑回滚莫队，对于我们加入一个点 $x$ 我们发现它能改变状态的那些点（及从不可以变到可以）一定是他的祖先，而且因为存在祖先关系的情况下合法的一定是一条从根节点开始的链，那么考虑倍增对于加入的点我们跳到第一个祖先使得 $\sum_{dfn_x}^{ed_x} a_i\geq k$（就是转到 dfs 序上了）然后就更新一下答案即可。
# 代码
打得依托。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e5+10;
int f[N][18];
int tr[N],tt[N];
int lowbit(int x) {
	return x&-x;
}
int n,q,k,len;
void add(int x,int k,int tr[]) {
	for(;x<=n;x+=lowbit(x)) tr[x]+=k;
}
int Ans(int x,int tr[]) {
	int res=0;
	for(;x;x-=lowbit(x)) res+=tr[x];
	return res;
}
int l[N],r[N];
vector<int>v[N],ve[N];
int ans[N];
bool cmp(int x,int y) {
	return r[x]<r[y];
}
int dfn[N],mp[N],idx,ed[N],dep[N];
void dfs(int x,int fa) {
	dfn[x]=++idx;
	dep[x]=dep[fa]+1;
	mp[idx]=x;
	f[x][0]=fa;
	for(auto to:ve[x]) {
		if(to==fa) continue;
		dfs(to,x);
	}
	ed[x]=idx;
}
void init() {
	rep(j,1,16) {
		rep(i,1,n) {
			f[i][j]=f[f[i][j-1]][j-1];
		}
	}
}
#define bl(x) ((x-1)/len+1)
void solve() {
	in(n),in(q),in(k);
	rep(i,1,n-1) {
		int x,y;
		in(x),in(y);
		ve[x].pb(y);
		ve[y].pb(x);
	}
	len=sqrt(n);
	dfs(1,0);
	init();
	rep(i,1,q) {
		in(l[i]),in(r[i]);
		v[bl(l[i])].pb(i);
	}
	rep(i,1,bl(n)) sort(v[i].begin(),v[i].end(),cmp);
	rep(i,1,bl(n)) {
		int R=min(i*len,n);
		int rnow=R-1;
		rep(j,1,n) tt[j]=tr[j]=false;
		int res1=false;
		for(auto id:v[i]) {
			int l1=l[id],r1=r[id];
			int lnow=R;
			if(r1-l1+1<=len) {
				int res=0;
				rep(j,l1,r1) {
					add(dfn[j],1,tr);
					int xx=j;
					if(Ans(ed[j],tr)-Ans(dfn[j]-1,tr)>=k) {
						res=max(res,dep[j]);
					}else if(dep[xx]-1>res){
						rep1(l,16,0) {
							int now=f[xx][l];
							if(!now) continue;
							if(Ans(ed[now],tr)-Ans(dfn[now]-1,tr)<k) {
								xx=now;
							}
						}
						res=max(res,dep[xx]-1);
					}
				}
				ans[id]=res;
				rep(j,l1,r1) add(dfn[j],-1,tr);
			}else {
				while(rnow<r1) {
					rnow++;
					add(dfn[rnow],1,tt);
					if(dep[rnow]<=res1) continue;
					if(Ans(ed[rnow],tt)-Ans(dfn[rnow]-1,tt)>=k) {
						res1=max(res1,dep[rnow]);
					}else {
						int xx=rnow;
						rep1(l,16,0) {
							int now=f[xx][l];
							if(!now) continue;
							if(Ans(ed[now],tt)-Ans(dfn[now]-1,tt)<k) {
								xx=now;
							}
						}
						res1=max(res1,dep[xx]-1);
					}
				}
				int res2=0;
				vector<int>del;
				while(lnow>l1) {
					lnow--;
					add(dfn[lnow],1,tt);
					del.pb(dfn[lnow]);
					int xx=lnow;
					if(dep[xx]<=max(res2,res1)) continue;
					if(Ans(ed[xx],tt)-Ans(dfn[xx]-1,tt)>=k) {
						res2=max(res2,dep[xx]);
					}else {
						rep1(l,16,0) {
							int now=f[xx][l];
							if(!now) continue;
							if(Ans(ed[now],tt)-Ans(dfn[now]-1,tt)<k) {
								xx=now;
							}
						}
						res2=max(res2,dep[xx]-1);
					}
				}
				ans[id]=max(res1,res2);
				for(auto to:del) add(to,-1,tt);
			} 
		}
	}
	rep(i,1,q) printf("%d\n",ans[i]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
