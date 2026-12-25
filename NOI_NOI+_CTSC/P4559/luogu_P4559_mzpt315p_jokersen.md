来一份根号做法。

---

首先有一结论：

>学生跑到最终的位置时，他们的相对位置不改变至少是最优解之一。

:::info[证明]
引理：

若 $a\le b,c\le d$ 则有 $|a-c|+|b-d|\le |a-d|+|b-c|$。

由 $a\le b,c\le d$ 注意到：

$$
\begin{align}
\max(a,c)+\max(b,d)\le \max(a,d)+\max(b,c)\\
\min(a,c)+\min(b,d)\ge \min(a,d)+\min(b,c)
\end{align}
$$

而 $|x-y|=\max(x,y)-\min(x,y)$，$(1)-(2)$ 即为待证式。

---

设学生 $x$ 初始位置为 $a_x$，跑到最终的位置为 $p_x$ 且为最优解。

假设 $p$ 满足 $\exists i,j$ 使得 $a_i<a_j$ 且 $p_i>p_j$。

$i,j$ 耗费的体力为 $|a_i-p_i|+|a_j-p_j|$。

考虑交换 $i,j$ 的位置，耗费的体力变为 $|a_i-p_j|+|a_j-p_i|$。

由引理可知 $|a_i-p_j|+|a_j-p_i|\le|a_i-p_i|+|a_j-p_j|$，即交换 $i,j$ 的位置一定不劣，也为最优解。因此所有最优解都可以交换成相对位置不改变的情况。
:::

按学生的位置 $a_i$ 从左到右往区间中填，假设有 $m$ 名学生，第一个可用的位置为 $t$，则总消耗体力为：

$$
\sum_{i=1}^m|a_i-t-i+1|
$$

若 $a_i\ge t-i+1$：

$$
\sum_{i=1}^m|a_i-t-i+1|\\
=\sum_{i=1}^m(a_i-t-i+1)\\
=\sum_{i=1}^m a_i-(t-1)m+\frac{m(m+1)}{2}
$$

对于 $a_i<t-i+1$ 的情况是类似的，在此不再赘述。

考虑使用莫队+值域分块，这里取块长为 $\sqrt{V}$，对于每个值域块维护块内的元素和与元素个数，可以在莫队移动指针时 $\mathcal O(1)$ 维护。

若第一个可填位置在块左边或块右边，可以用上面的式子 $\mathcal O(1)$ 求出。

若第一个可填位置在块中间，样的情况只会出现一次，可以暴力扫一遍块内的元素计算答案，时间复杂度 $\mathcal O(\sqrt{V})$。

总时间复杂度 $\mathcal O(n(\sqrt{n}+\sqrt{V}))$（将 $n,m$ 看作同一数量级）。

```cpp
#include<bits/stdc++.h>
#define N 500005
#define V 1000005
using namespace std;
using ll=long long;
const int B=1000;
struct Query{
	int l,r,k,id;
	bool operator<(const Query &t){
		if(l/B^t.l/B) return l/B<t.l/B;
		return l/B&1?r>t.r:r<t.r;
	}
}q[N];
bitset<V>vis;
ll ans[N],sum[V/B+5];
int n,m,a[N],cnt[V/B+5];
void add(int x){sum[x/B]+=x=a[x],cnt[x/B]++,vis[x]=true;}
void del(int x){sum[x/B]-=x=a[x],cnt[x/B]--,vis[x]=false;}
ll query(int x){
	ll res=0;
	for(int i=0;i*B<=V;i++) if(cnt[i]){
		int c=cnt[i];ll s=sum[i];
		int l=i*B,r=min((i+1)*B-1,(int)1e6);
		if(l>=x) res+=s-(c*(c+(x<<1)-1ll)>>1),x+=c;
		else if(r<=x) res+=(c*(c+(x<<1)-1ll)>>1)-s,x+=c;
		else for(int j=l;j<=r;j++) if(vis[j]) res+=abs(x-j),x++;
	}return res;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%d",a+i);
	for(int i=1;i<=m;i++) q[i].id=i,
		scanf("%d%d%d",&q[i].l,&q[i].r,&q[i].k);
	sort(q+1,q+m+1);
	for(int i=1,l=1,r=0;i<=m;i++){
		auto t=q[i];
		while(l>t.l) add(--l);
		while(r<t.r) add(++r);
		while(l<t.l) del(l++);
		while(r>t.r) del(r--);
		ans[t.id]=query(t.k);
	}for(int i=1;i<=m;i++) printf("%lld\n",ans[i]);
	return 0;
}
```
