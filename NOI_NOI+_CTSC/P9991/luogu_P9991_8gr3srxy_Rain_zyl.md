## 题目大意

给定序列 $a_n$，多次查询给定区间 $[l,r]$，求其最长的子区间 $[l',r']$，使得 $[l,r]$ 中存在 $[l',r']$ 不存在的元素。

## 题目分析

什么，你的 $2\times 10^6$ 开到了 $4$ 秒？？？

那我们 $O(n\log^2 n)$ 就要来搞事情了！

显然，答案区间应该为某两个相同且相邻的值所夹的区间与查询区间的交。这样的区间有 $O(n)$ 个，设它们为 $[l_i,r_i]$。

查询这玩意的最大值，我们先按左端点扫描线，再按右端点扫描线，具体求法以右端点扫描线为例。

显然，区间 $[l_i,r_i]$ 对区间 $[l,r]$ 产生贡献（扫描线已保证 $r_i\le r$），当且仅当 $l\in[l_i,r_i]$，值为 $r_i-\max(l_i,l)+1$。发现这是一个分段函数，一段为一次函数，一段为常数，李超线段树维护即可。

没了，复杂度 $O(n\log^2n)$。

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
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =2e6+5;
using namespace std;
int n,m,le[N],a[N],pr[N],re[N],tot;
struct segment{
	int k,b;
}d[N<<2];
inline int get(int x,int id){
	if(!id)return 0;
	return d[id].k*x+d[id].b;
}
int xd[N<<2],out[N];
inline void pushdown(int x,int l,int r,int id){
	int Ll=l,Rr=r,X=x;
	while(1){
		if(!xd[x])xd[x]=id;
		if(get(mid,id)>get(mid,xd[x]))swap(xd[x],id);
		if(get(l,id)>get(l,xd[x]))X=L,Rr=mid;
		else if(get(r,id)>get(r,xd[x]))X=R,Ll=mid+1;
		if(X==x)return;
		x=X,l=Ll,r=Rr;
	}
}
inline void modify(int x,int l,int r,int Ll,int Rr,int id){
	if(Ll>Rr)return;
	if(OK)return pushdown(x,l,r,id),void();
	if(Ll<=mid&&Rr>=l)modify(lc,Ll,Rr,id);
	if(Ll<=r&&Rr>mid)modify(rc,Ll,Rr,id);
}
inline int query(int x,int l,int r,int p){
	int ans=get(p,xd[x]);
	while(1){
		ans=max(ans,get(p,xd[x]));
		if(l==r)return ans;
		if(p<=mid)r=mid,x=L;
		else l=mid+1,x=R;
	}
}
struct node{
	int l,id;
};
vector<node>p[N],q[N];
int main(){
	n=read(),m=read();
	repn(i){
		int x=read();
		a[i]=x,le[i]=pr[x]+1,pr[x]=i;
	}
	repm(i){
		int l=read(),r=read();
		p[r].pb({l,i}),q[l].pb({r,i});
	}
	repn(i){
		d[++tot]={0,i-le[i]},modify(Root,1,le[i],tot),d[++tot]={-1,i},modify(Root,le[i]+1,i-1,tot);
		E(i)out[y.id]=max(query(Root,y.l),0);
	}
	memset(xd,0,sizeof(xd)),tot=0;
	repn(i)pr[a[i]]=n+1;
	per(i,n,1)re[i]=pr[a[i]]-1,pr[a[i]]=i;
	per(i,n,1){
		d[++tot]={0,re[i]-i},modify(Root,re[i],re[i],tot),d[++tot]={1,-i},modify(Root,i+1,re[i]-1,tot);
		for(auto y:q[i])out[y.id]=max(out[y.id],query(Root,y.l));
	}
	repm(i)pf(out[i]),putchar('\n');
	return 0;
}
```
