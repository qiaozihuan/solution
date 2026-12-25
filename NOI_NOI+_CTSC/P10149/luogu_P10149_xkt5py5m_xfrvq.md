首先 $5\times10^5$ 自然想到常数小的根号分治。对 $i,k$ 的颜色根号分治，大小两种情况都可以扫描线套序列分块，然后就做完了……

怎么不太对啊，越写越复杂。怎么办呢。

太菜建议多练。考虑莫队。考虑右端点移动加入位置 $r$，这时的贡献是 $\sum\limits_{a_p=a_r}f(p,r)$，其中 $\forall a_l=a_r,f(l,r)=\sum\limits_{l\le p\le r}[a_p\le a_l]$，

这不废话吗。但注意 $a_l=a_r$，考虑令 $b_i=\sum\limits_{1\le j\le i}[a_j\le a_i]$ 有 $f(l,r)=b_r-b_l$。这就好统计了。而 $b_i$ 是二维数点，树状数组算。

最后要统计的是 $\sum_p(b_r-b_p)$，套路地拆成 $\sum b_r-\sum b_p$，对于任意颜色 $c$，莫队维护 $a_p=c$ 的 $p$ 个数 $s_c$ 以及 $b_p$ 之和 $t_c$ 即可。

注意讨论一下绝对值。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 5e5 + 5;

int n,m,B,a[N],T[N],s[N];
ll b[N],t[N],tot,ans[N];
struct zzh{ int l,r,i; } Q[N];

void add(int p){ for(;p <= n;++T[p],p += p & -p); }

void qry(int p,ll &s){ for(;p;s += T[p],p &= p - 1); }

void upd(int p,int x){
	tot += abs(b[p] * s[a[p]] - t[a[p]]) * x;
	s[a[p]] += x,t[a[p]] += b[p] * x;
}

int main(){
	scanf("%d%d",&n,&m),B = n / sqrt(m);
	for(int i = 1;i <= n;++i) scanf("%d",a + i),qry(a[i] - 1,b[i]),add(a[i]);
	for(int i = 1;i <= m;++i) scanf("%d%d",&Q[i].l,&Q[i].r),Q[i].i = i;
	sort(Q + 1,Q + m + 1,[](zzh p,zzh q){
		return p.l / B != q.l / B ? p.l < q.l : ((p.l / B) & 1) ^ (p.r < q.r);
	});
	for(int i = 0,l = 1,r = 0;i <= m;++i){
		while(r < Q[i].r) upd(++r,1);
		while(l > Q[i].l) upd(--l,1);
		while(r > Q[i].r) upd(r--,-1);
		while(l < Q[i].l) upd(l++,-1);
		ans[Q[i].i] = tot;
	}
	for(int i = 1;i <= m;++i) printf("%lld\n",ans[i]);
	return 0;
}
```
