## 题目大意

给定一个序列 $a_n$，若干次询问区间 $[l,r]$ 有多少个子区间满足出现的数的个数为奇数。

## 题目分析

~~所以 Ynoi eazy round 的意思是没有带根号的东西吗。~~

显然，这就是三个套路凑一起的题。

显然，对右端点扫描线，同时维护每个左端点的答案。

显然，出现过的数为奇数的条件，可以转换为 $01$ 异或。

显然，对于当前扫到的右端点的权值，只会影响到这个值上一次出现的位置之后的左端点，且效果相当于区间翻转。

显然，查询变成了历史区间和。

显然，区间翻转和区间历史和可以用线段树维护，对于一个节点只需建立三个懒标记：儿子是否要翻，当前的区间和算了多少遍贡献，当前的区间和的反转算了多少遍贡献。

显然，复杂度 $O((n+m)\log n)$，轻松通过。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R L|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,n)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1e6+5,M=1e6+5,inf=(1LL<<31)-1,mod=998244353;
const ll llf=1e18;
const ui base=13331;
using namespace std;
int n=read(),a[N],m,pr[N],le[N];
ll out[N];
struct node{
	int l,id;
};
vector<node>q[N];
struct seg{
	int w,laz1,laz2;
	bool laz;
	ll s;
}xd[N<<2];
inline void rev(int x,int l,int r){
	xd[x].laz^=1,xd[x].w=r-l+1-xd[x].w,swap(xd[x].laz1,xd[x].laz2);
}
inline void insert(int x,int l,int r,int k1,int k2){
	xd[x].s+=1LL*k1*xd[x].w+1LL*k2*(r-l+1-xd[x].w),xd[x].laz1+=k1,xd[x].laz2+=k2;
}
inline void pushdown(int x,int l,int r){
	if(xd[x].laz)xd[x].laz=0,rev(lc),rev(rc);
	insert(lc,xd[x].laz1,xd[x].laz2),insert(rc,xd[x].laz1,xd[x].laz2),xd[x].laz1=xd[x].laz2=0;
}
inline void getup(int x){
	xd[x].w=xd[L].w+xd[R].w,xd[x].s=xd[L].s+xd[R].s;
}
inline void modify(int x,int l,int r,int Ll,int Rr){
	if(OK)return rev(x,l,r),void();
	pushdown(x,l,r);
	if(Ll<=mid&&Rr>=l)modify(lc,Ll,Rr);
	if(Ll<=r&&Rr>mid)modify(rc,Ll,Rr);
	getup(x);
}
inline ll query(int x,int l,int r,int Ll,int Rr){
	if(OK)return xd[x].s;
	pushdown(x,l,r);
	if(Rr<=mid)return query(lc,Ll,Rr);
	if(Ll>mid)return query(rc,Ll,Rr);
	return query(lc,Ll,Rr)+query(rc,Ll,Rr);
}
int main(){
	repn(i){
		int x=read();
		le[i]=pr[x]+1,pr[x]=i;
	}
	m=read();
	repm(i){
		int l=read(),r=read();
		q[r].pb({l,i});
	}
	repn(i){
		modify(Root,le[i],i),insert(Root,1,0);
		for(auto y:q[i])out[y.id]=query(Root,y.l,i);
	}
	repm(i)pf(out[i]),putchar('\n');
	return 0;
}
```
