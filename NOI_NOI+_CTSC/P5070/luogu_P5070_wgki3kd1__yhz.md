扫描线套扫描线？

一道代码很短的 Ynoi，但是看了一堆题解看不懂。现在 AC 了回来写篇题解。

### 题目

每次查询一段区间中长度为 $k=1,2,\ldots,10$ 的**极长值域**连续段个数。

$1\leq n,m,a_i\leq10^6$，$1\leq l\leq r\leq n$。
### 题解

题目没有强制在线，考虑离线。数据范围让我们想到扫描线。

记现在右端点为 $r$，$last_x$ 为值 $x$ 上一次出现的位置。我们尝试维护此时**每对 $(l,k)$** 的答案。

**考虑 $a_r$ 会对哪些位置的答案做出影响。**

由于 $k\le10$，我们考虑 $[a_r-11,a_r+11]$ 这些**值**的位置。我们就再拿一根扫描线**从 $r$ 往左**扫 $last_{x}$ 这些位置（$x\in[a_r-11,a_r+11]$，这里只扫 $23$ 个点而不是 $n$ 个点）。

下图为扫描的过程（横坐标为下标，纵坐标为值）：

![](https://cdn.luogu.com.cn/upload/image_hosting/4mi8ildl.png)

记现在左边扫描线到**位置** $t$，位置 $[t,r]$ 一段的含 $a_t$ 的**值域**连续段位 $[u,v]$，下一个扫到的位置为 $z$。

于是 $u,v$ 可以位运算求出，$z=max(last_{a_r},last_{a_{u-1}},last_{a_{v+1}})$（若第 2 或 3 项超出了和 $a_r$ 差 $11$ 的范围，则那一项不算入）。

考虑 $a_r$ 对 $l\in(z,t]$ 的影响（上图中灰色部分）：
- 若 $a_r\not\in[u,v]$，则 $a_r$ 对 $l\in(z,t]$ **没有**影响；
- 若 $a_r\in[u,v]$，则 $a_r$ 未加入时 $l\in(z,t]$ 有值域连续段 $[u,a_r)$ 和 $(a_r,v]$，加入后**只有**连续段 $[u,v]$。

> 有 $r$ 和 $t$ 两个扫描线，为何是 $a_r$ 将两个值域连续段合并而非 $a_t$？
>
> 因为我们要维护的是 $l\in(z,t]$ 的答案，从**固定的 $l$** 的角度来看，是 $r$ 在向右移动。

于是我们需要对 $l\in(z,t]$ 操作：
- 长度为 $a_r-u$ 的连续段数量 $-1$；
- 长度为 $v-a_r$ 的连续段数量 $-1$；
- 长度为 $u-v+1$ 的连续段数量 $+1$。

这可以对每种长度开一个树状数组维护。

然后就做完了。

记 $K=10$，则时间复杂度 $O((n+m)K\log n)$，空间复杂度 $O(nK)$。

### 1.4 KB 的代码
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll rd(){ll x=0;char c=getchar();while(!isdigit(c))c=getchar();
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x;}
const ll A=1e6+35,K=11;
ll n,q,a[A],ans[A],d[K+2][A],las[A];
struct qry{ll l,r,id;}g[A];struct pa{ll p,x;}b[10005];

void _u(ll id,ll p,ll v){for(ll i=p;i<=A-5;i+=(i&-i))d[id][i]+=v;}
void upd(ll id,ll l,ll r,ll v){
	if(id>=1&&id<=K-1&&l<=r)_u(id,l,v),_u(id,r+1,-v);}
ll chk(ll id,ll p){ll s=0;for(ll i=p;i;i-=(i&-i))s+=d[id][i];return s;}

ll finl(ll w,ll p){w=(~w)&((1<<p)-1);return w?__lg(w)+1:0;}
ll finr(ll w,ll p){w=~(w>>p);return __lg(w&-w)+p-1;} 
int main(){
	n=rd(),q=rd();
	F(i,1,n)a[i]=rd(),a[i]+=15;
	F(i,1,q)g[i].l=rd(),g[i].r=rd(),g[i].id=i;
	sort(g+1,g+q+1,[](qry a,qry b){return a.r<b.r;});
	ll pos=1;
	F(r,1,n){ll w=0,L=las[a[r]]+1,o=a[r]-K;
		las[a[r]]=r;
		F(i,0,K*2)b[i]={las[o+i],i};
		sort(b,b+K*2+1,[](pa a,pa b){return a.p>b.p;});
		F(i,0,K*2){
			ll x=b[i].x,r=b[i].p;
			if(r<L)break;
			w|=1ll<<x;
			ll u=finl(w,x),v=finr(w,x);
			if(u<=K&&K<=v){/////
				ll l=L;
				if(u)l=max(l,las[o+u-1]+1);
				if(v<K+K)l=max(l,las[o+v+1]+1);
				upd(K-u,l,r,-1);
				upd(v-K,l,r,-1);
				upd(v-u+1,l,r,1);
			}/////
		}while(pos<=q&&g[pos].r==r){
			ll l=g[pos].l,s=0;
			F(i,1,10)s=s*10+chk(i,g[pos].l)%10;
			ans[g[pos].id]=s;pos++;
		}
	}F(i,1,q)printf("%010lld\n",ans[i]);
	return 0;
}
```
