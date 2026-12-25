考虑以性价比最高的来排序并建立同余最短路，因为你显然想让性价比最高的选得越多越好。那么显然，对于非性价比物品，最多只会选 $m-1$ 个，否则就会在路径上出现环，此时把路径上的全部元素换成最高性价比那个就行了。

SPFA？最坏复杂度是 $O(nm^2)$ 的，而且讨论区给出了 hack。

现在我们回到 dp 的转移，注意到背包 dp 有无序性，因此你先转移哪个是没有影响的。

在模 $m$ 意义下转移，容易发现 $i$ 会形成 $\gcd(v_i,m)$ 个环，而环长之和是 $O(nm)$ 的。容易发现在环上转移时，因为没有负权边，所以没有负环，因此转两圈一定能覆盖所有方案，总时间复杂度 $O(nm)$。

回归本题，本题加入了权值，注意到最终会加入 $\lfloor\dfrac{V}{v}\rfloor c$，考虑记录 $g(i)$ 表示达到状态 $i$ 时，达到的是几倍的 $v$，那么剩下要加入的就是 $(\lfloor\dfrac{V}{v}\rfloor-g(i))c$，那么对于 $i,i'$，$i'$ 比 $i$ 优的条件就是：

$$f(i)+(\lfloor\dfrac{V}{v}\rfloor-g(i))c<f(i')+(\lfloor\dfrac{V}{v}\rfloor-g(i'))c$$

这是容易维护的。容易发现，在转移时，我们不需要显式记录 $g$，我们直接在转移时维护 $f-gc$ 即可。

因为我们选出的是性价比最大的，因此在 $v$ 相同的时候 $c$ 更优，所以其它的贡献走一整圈都是小于等于 $0$ 的，因此不存在正环。

为什么要转两圈呢？因为每个点都可以作为起点，所以你第一圈的时候其实还在寻找起点，第二圈才是转移。

::::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
#define int long long
#define inf 0x3f3f3f3f3f3f3f3fLL
using namespace std;
const int N=55,M=1e5+5;
int n,q,f[M];
struct node{
	int c,v;
	friend bool operator <(const node &a,const node &b){ return a.c*b.v>b.c*a.v; }
}p[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;++i) cin>>p[i].v>>p[i].c;
	sort(p+1,p+n+1);
	for(int i=0;i<p[1].v;++i) f[i]=-inf;
	f[0]=0;
	for(int i=1;i<=n;++i) for(int j=0,lim=__gcd(p[1].v,p[i].v);j<lim;++j) for(int c=0,t=j,cnt=0;c<2;c+=(t==j)){
		int to=(t+p[i].v)%p[1].v,d=(t+p[i].v)/p[1].v;
		f[to]=max(f[to],f[t]+p[i].c-d*p[1].c);
		t=to,cnt+=d;
	}
	while(q--){
		int V;
		cin>>V;
		int ans=f[V%p[1].v]+(V/p[1].v)*p[1].c;
		if(ans<0) cout<<-1<<endl;
		else cout<<ans<<endl;
	}
	return 0;
}
```
::::
