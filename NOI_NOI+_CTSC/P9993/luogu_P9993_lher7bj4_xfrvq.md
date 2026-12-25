主播好菜。

注意到 $n,m=5\times10^5$，时限 $\tt40s$（大于 3dmq。神奇），且原问题纯根号不好做，考虑根号带 $\log$。

有 $n=5\times10^5$ 时 $n\sqrt n\log n\approx7\times10^9$，$n\sqrt{n\log n}\approx10^9$。果断猜测是大常数的根号下 $\log$。事实上是小常数的根号 $\log$。小丑了。

---

我们考虑偏序关系可以用 `数列分块入门` 套路。维护块内排序数组，在里面二分。历史最值呢？我们尝试下分块来做吧。

考虑维护每个位置当前值 $a_i$。历史最值 $b_i$。每个块的标记。每轮散块暴力改并更新历史值。整块直接加到标记上。询问就拿历史最值加上块的标记。

假了 /xk。原因是历史最值取得的时候，当时块的标记不等于此刻的。

考虑对于每个块，在做散块修改前下放标记。即一个位置同一时刻只处在两种状态之一：

+ 没有标记（刚被下放 $t=0$），$b_i$ 已经与 $a_i$ 取 $\max$。
+ 有标记 $t$，$a_i$ 的实际值是 $a_i+t$，$b_i$ 没有与 $a_i+t$ 取 $\max$，但是与 $a_i$，及 $a_i$ 之前的版本取过 $\max$。

于是一个位置的历史最大值就是 $\max(a_i+t,b_i)$。

很好。但还是假的 /xk/xk。原因是一个块可能先被整体加了又被整体减了，期间标记从未被下放。于是我们还要维护标记的历史最值 $T$。一个位置的实际值是 $a_i+t$，而历史值就是 $\max(a_i+T,b_i)$。

看起来没什么问题了。我们思考如何套上块内排序数组吧。我们把一个块的 $a_i$ 升序，在只修改整块时这个排序总是对的。改散块就把排序数组重构。

我们再维护 $a_i$ 升序时的 $b_i$，发现因为是偏序关系，对于一个整块询问会用到 **排序后块内一个前缀的 $b_i$ 值**。于是我们把这个排序后的 $b_i$ 进行前缀 $\max$。询问的时候二分一下就好了。

注意对一个块，在下放标记之后一定更新排序数组。即保证 $a_i,b_i$ 和排序数组一定处于同一版本。

综上所述是简单题。我也不知道什么是 Ynoi ez round 但是居然会有这种题。同时主播一边口嗨一边交 20 发才过。令人忍俊不禁。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;

const int N = 5e5 + 5,S = 714;

int n,m,B,C,st[S],ed[S],bl[N];
ll x,a[N],b[N],t[S],T[S];
pair<ll,ll> s[N];

void init(int i){
	for(int j = st[i];j <= ed[i];++j) b[j] = max(b[j],a[j] + T[i]),a[j] += t[i];
	t[i] = T[i] = 0;
}

void upd0(int i,int l,int r,ll x){
	init(i);
	for(int j = l;j <= r;++j) b[j] = max(b[j],a[j] += x);
	for(int j = st[i];j <= ed[i];++j) s[j] = make_pair(a[j],b[j]);
	sort(s + st[i],s + ed[i] + 1);
	for(int j = st[i] + 1;j <= ed[i];++j)
		s[j].second = max(s[j].second,s[j - 1].second);
}

void upd(int l,int r,ll x){
	if(bl[l] == bl[r]) return upd0(bl[l],l,r,x);
	upd0(bl[l],l,ed[bl[l]],x); upd0(bl[r],st[bl[r]],r,x);
	for(int i = bl[l] + 1;i < bl[r];++i) T[i] = max(T[i],t[i] += x);
}

void qry(int l,int r,ll x,ll v = -1e18){
	if(bl[l] == bl[r]){
		for(int i = l;i <= r;++i)
			if(a[i] + t[bl[l]] < x) v = max({v,a[i] + T[bl[l]],b[i]});
	} else {
		for(int i = l;i <= ed[bl[l]];++i)
			if(a[i] + t[bl[l]] < x) v = max({v,a[i] + T[bl[l]],b[i]});
		for(int i = st[bl[r]];i <= r;++i)
			if(a[i] + t[bl[r]] < x) v = max({v,a[i] + T[bl[r]],b[i]});
		for(int i = bl[l] + 1;i < bl[r];++i){
			if(s[st[i]].first + t[i] >= x) continue;
			auto p = prev(lower_bound(s + st[i],s + ed[i] + 1,make_pair(x - t[i],ll(-1e18))));
			v = max({v,p->second,p->first + T[i]});
		}
	}
	if(v == -1e18) printf("-inf\n");
	else printf("%lld\n",v);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%lld",a + i);
	B = sqrt(n),C = (n - 1) / B + 1;
	for(int i = 1;i <= C;++i){
		st[i] = ed[i - 1] + 1;
		ed[i] = min(st[i] + B - 1,n);
		for(int j = st[i];j <= ed[i];++j)
			bl[j] = i,s[j] = make_pair(a[j],b[j] = a[j]);
		sort(s + st[i],s + ed[i] + 1);
	    for(int j = st[i] + 1;j <= ed[i];++j)
	        s[j].second = max(s[j].second,s[j - 1].second);
	}
	for(int o,l,r;m--;){
		scanf("%d%d%d%lld",&o,&l,&r,&x);
		o == 1 ? upd(l,r,x) : qry(l,r,x);
	}
	return 0;
}
```
