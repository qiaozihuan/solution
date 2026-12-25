## 题目大意
在一颗树上，每个节点有两个元素 $R_i$，$B_i$。对每个节点 $x$，求其字数内有多少个 $y$ 满足 $R_y\le R_x$，$B_y\le B_x$。

## 题目分析

显然的三维偏序，对树 dfs。

则对于一对 $(i,j)$。对 $j$ 产生贡献条件是：

$R_i\le R_j$，$B_i\le B_j$，$dfn_j<dfn_i\le dfn_j+siz_j-1$。

这时候有些同学就会问了：啊博主这不是四维偏序吗？

这时候有些厉害的同学就会答到：啊这最后两维放在树状数组上差分一下不就行了！

复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned long long
#define e(x) for(int i=h[x];i;i=nxt[i])
#define Pi pair<int,int>
#define ui unsigned int 
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =2e5+5,M=5e6+5,inf=2147000000;
const ll mod=998244353;
using namespace std;
int n=read(),h[N],to[N*2],nxt[N*2],ans[N],cnt,Time;
struct node{
	int id,a,b,dfn,siz;
}a[N];
inline void add(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;
}
inline void dfs(int x,int fa){
	a[x].dfn=++Time,a[x].siz=1;
	e(x){
		int y=to[i];
		if(y^fa)dfs(y,x),a[x].siz+=a[y].siz;
	}
}
inline bool cmp(node a,node b){
	if(a.a^b.a)return a.a<b.a;
	if(a.b^b.b)return a.b<b.b;
	return a.dfn>b.dfn;
}
inline bool cpm(node a,node b){
	return a.b<b.b;
}
int t[N];
inline void ad(int x,int k){
	while(x<=n)t[x]+=k,x+=x&-x; 
}
inline int query(int x){
	int ans=0;
	while(x)ans+=t[x],x-=x&-x;
	return ans;
}
inline void cdq(int l,int r){
	if(l==r)return;
	cdq(l,mid),cdq(mid+1,r);
	sort(a+l,a+mid+1,cpm),sort(a+mid+1,a+r+1,cpm);
	int Ll=l;
	rep(Rr,mid+1,r){
		while(Ll<=mid&&a[Ll].b<=a[Rr].b)ad(a[Ll++].dfn,1);
		ans[a[Rr].id]+=query(a[Rr].dfn+a[Rr].siz-1)-query(a[Rr].dfn);
	}
	while(Ll>l)ad(a[--Ll].dfn,-1);
}
int main(){
	for(int i=1,x,y;i^n;i++)x=read(),y=read(),add(x,y),add(y,x);
	rep(i,1,n)a[i].a=read(),a[i].b=read(),a[i].id=i;
	dfs(1,0);
	sort(a+1,a+n+1,cmp);
	cdq(1,n);
	rep(i,1,n)if(ans[i])pf(ans[i]),putchar('\n');
	return 0;
}
```
