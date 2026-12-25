## 题目大意

在一条长为 $L$ 的公路上有 $n$ 个家庭，现在要标记其中的三个家庭与终点。对于每个家庭，其花费为人数乘终点方向第一个被标记的点与其的距离。最小化总花费。

## 题目分析

设 $f_{i,j}$ 表示前 $i$ 个家庭，标记了 $j$ 个家庭且 $i$ 被标记的最小花费，则答案为 $f_{n+1,4}$。容易列出转移式：

$f_{i,j}=\min\limits_{0\le k\le i-1}(f_{k,j-1}+\sum\limits_{k+1\le j\le i-1}t_k(d_i-d_k))$

记 $t$ 的前缀和数组为 $w$，即 $w_i=\sum\limits_{1\le j\le i}t_j$，$t_i\times d_i$ 的前缀和数组为 $wd$，即 $wd_i=\sum\limits_{1\le j\le i}t_jd_j$。

则转移式可以化为：

$f_{i,j}=\min\limits_{0\le k\le i-1}(-d_iw_k+f_{k,j-1}+wd_k+d_iw_{i-1}-wd_{i-1})$

显然，与 $k$ 有关的值是一个一次函数，李超线段树维护即可，复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define int ll
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1LL)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<ll,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1e5+5,M=1e6+5,inf=(1LL<<31)-1;
const ll llf=inf,mod=998244353,bas=131;
const ui base=13331;
using namespace std;
int n=read()+1,d[N],w[N],wd[N],tot;
struct segment{
	ll k,b;
}s[N<<2];
inline ll get(int x,int id){
	if(!id)return llf;
	return s[id].k*x+s[id].b;
}
int xd[N<<2][5];
inline void pushdown(int x,int l,int r,int id,int k){
	if(!xd[x][k])xd[x][k]=id;
	if(get(d[mid],id)<get(d[mid],xd[x][k]))swap(xd[x][k],id);
	if(get(d[l],id)<get(d[l],xd[x][k]))pushdown(lc,id,k);
	if(get(d[r],id)<get(d[r],xd[x][k]))pushdown(rc,id,k);
}
inline int query(int x,int l,int r,int p,int k){
	int nk=get(d[p],xd[x][k]);
	if(l==r||!xd[x][k])return nk;
	if(p<=mid)return min(nk,query(lc,p,k));
	return min(nk,query(rc,p,k));
}
signed main(){
	d[n]=read();
    rep(i,1,n-1)d[i]=read(),w[i]=read()+w[i-1],wd[i]=wd[i-1]+d[i]*(w[i]-w[i-1]);
	s[++tot]={0,0};pushdown(Root,tot,0);
	rep(i,1,n)per(j,4,1){
		int nw=query(Root,i,j-1)+d[i]*w[i-1]-wd[i-1];
		if(i==n){
			pf(nw);return 0;
		}
		s[++tot]={-w[i],nw+wd[i]};
		pushdown(Root,tot,j);
	}
	return 0;
}
```
