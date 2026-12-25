[[USACO21JAN] Dance Mooves G](https://www.luogu.com.cn/problem/P7298)

质量非常高的一道题，在此题中我们认为 $N$ 与 $K$ 同阶。

规定 $K$ 次交换为一轮置换，经过一轮置换之后，每头牛都会到达下一个位置（也有可能是原地不动）。

不妨将每个位置看成一个点，记点 $i$ 的前驱点为 $\text{pre}(i)$，后继点为 $\text{nxt}(i)$。

若将每头牛所在的当前位置和经过一轮置换之后的位置之间连上一条有向边，就会得到一个由若干个环构成的森林（可能存在自环），该部分的证明可以参考鸽巢原理。

这样每轮置换都可以看成每头牛从当前点沿着出边到达下一个点，不难发现在 $M$ 轮交换中，总共完成了 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 轮置换，经过 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 轮置换之后又进行了 $M-K\cdot\left\lfloor \dfrac{M}{K}\right\rfloor$ 次交换。

对于每一个点，我们可以整理出两个不可重集合 $T_i$ 和 $S_i$，$T_i$ 表示点 $i$ 在 $K$ 次交换中经过的点构成的集合，$S_i$ 表示点 $i$ 在 $M-K\cdot\left\lfloor \dfrac{M}{K}\right\rfloor$ 次交换中经过的点构成的集合。

特别地，$i \in S_i \subseteq T_i$ 且 $\sum\limits_{i=1}^n\left|T_i\right|$ 的大小是 $\mathcal{O}(N)$ 的。

接下来我们对 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 进行分类讨论。



------------



**第一种情况：** $\left\lfloor \dfrac{M}{K}\right\rfloor=0$

此时一轮置换都无法完成，显然每个点的答案即为 $\left|S_i\right|$，可以开一个桶进行快速统计。


------------
接下来我们需要对每个环单独统计答案，设当前环所含的点构成的集合为 $C$ 


**第二种情况：** $\left\lfloor \dfrac{M}{K}\right\rfloor>0$ 且 $\left\lfloor \dfrac{M}{K}\right\rfloor\geq\left|C\right|$ 

此时该环上的所有点都可以在 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 轮置换中到达，且环上每个点对应的点集 $T_j\ (j\in C)$ 中的点都会被环上的每个点到达。

于是该环上所有点的答案均为

$$\left|\bigcup_{j\in C}T_j\right|$$

求并集时可以使用一个桶进行判重。


------------

**第三种情况：** $\left\lfloor \dfrac{M}{K}\right\rfloor>0$ 且 $\left\lfloor \dfrac{M}{K}\right\rfloor < \left|C\right|$ 

此时对于环上的每一个点，不失一般性，记出发点为 $l$，经过 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 轮置换后到达的节点为 $r$。

将路径分为两部分，对于路径 $l\rightarrow \text{pre}(r)$，沿途点中所有的 $T_j\ (j\in\{l\rightarrow \text{pre}(r)\})$ 中的点都是会被到达的。

接下来单独考虑点 $r$，在经过 $\left\lfloor \dfrac{M}{K}\right\rfloor$ 轮置换后将从 $r$ 出发再进行 $M-K\cdot\left\lfloor \dfrac{M}{K}\right\rfloor$ 次交换，也就是说从 $r$ 出发还会到达点集 $S_r$ 中的所有点。

于是点 $l$ 的答案即为

$$\left|\left(\bigcup_{j\in\{l\rightarrow \text{pre}(r)\}}T_j\right)\bigcup S_r\right|$$

接下来考虑怎么通过 $l$ 的答案计算 $\text{nxt}(l)$ 的答案，容易发现 $\text{nxt}(l)$ 对应的答案为

$$\left|\left(\bigcup_{j\in\{\text{nxt}(l)\rightarrow r\}}T_j\right)\bigcup S_{\text{nxt}(r)}\right|$$

换句话说，我们只需要在 $l$ 的答案中去掉 $T_l\ ,\ S_r$ 的贡献，再加上 $T_r$ 和 $S_{\text{nxt}(r)}$ 的贡献，就可以计算出 $\text{nxt}(l)$ 的答案。

发现这个东西可以很轻松地用双指针维护。具体地说，先将断环成链并将一部分前缀复制至链尾，然后用双指针依次扫描。

开一个桶记录每个点出现了多少次，每次当右指针移向下一个点时，扫描下一个点的 $T,S$ 点集，对于点集中的每一个点，都在对应的桶上加一。若某个桶从空桶变成了含值的状态，则该点对答案的贡献为一。

同理，在左指针移向下一个点之前，应当移除这个点对应的点集当中的点对答案的贡献，操作与维护时右指针类似，若某个桶从含值状态变成了空桶，则应该扣除这个点对答案的贡献。



------------


**时间复杂度：**

由于我们只需要依次遍历每个点的 $T,S$ 点集，所以时间复杂度是均摊 $\mathcal{O}(N)$ 的。

既然你能找到这题，我相信你能瞬间做出来的。

```Code:```

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
using namespace std;
const ll N=200010,M=2000010,INF=0x3f3f3f3f;
inline ll max(ll x,ll y){return x>y?x:y;}
inline ll min(ll x,ll y){return x<y?x:y;}
inline void swap(ll &x,ll &y){x^=y^=x^=y;}
ll n,K,m,tms,opt,ls[N],rs[N],p[N],t[N],ans[N],vis[N],nxt[N];
vector<ll> v[N],s[N],q;
int main(){
	scanf("%lld%lld%lld",&n,&K,&m);
	for(ll i=1;i<=n;i++)
		p[i]=i,v[i].push_back(i);
	for(ll i=1;i<=K;i++){
		scanf("%lld%lld",&ls[i],&rs[i]);
		v[p[ls[i]]].push_back(rs[i]);
		v[p[rs[i]]].push_back(ls[i]);
		swap(p[ls[i]],p[rs[i]]); 
	}
	for(ll i=1;i<=n;i++)nxt[p[i]]=i;
	for(ll i=1;i<=n;i++){
		if(vis[i])continue;
		vis[i]=1;
		for(ll j=nxt[i];j;j=nxt[j]){
			if(j==i)break;
			vis[j]=1;
		}
	}
	tms=m/K,opt=m%K;
	for(ll i=1;i<=n;i++)p[i]=i,s[i].push_back(i);
	for(ll i=1;i<=opt;i++){
		s[p[ls[i]]].push_back(rs[i]);
		s[p[rs[i]]].push_back(ls[i]);
		swap(p[ls[i]],p[rs[i]]);
	}
	memset(vis,0,sizeof(vis));
	if(!tms){
		for(ll i=1;i<=n;i++){
			ll sum=0;
			for(ll j=0;j<(ll)s[i].size();j++)
				!t[s[i][j]]?++sum,++t[s[i][j]]:++t[s[i][j]];
			printf("%lld\n",sum);
			for(ll j=0;j<(ll)s[i].size();j++)
				--t[s[i][j]];
		}
		return 0;
	}
	for(ll i=1;i<=n;i++){
		if(vis[i])continue;
		vis[i]=1;q.push_back(i);
		for(ll j=nxt[i];j;j=nxt[j]){
			if(j==i)break;
			vis[j]=1;q.push_back(j);
		}
		ll sum=0;
		if((ll)q.size()<=tms){
			for(ll j=0;j<(ll)q.size();j++)
				for(ll k=0;k<(ll)v[q[j]].size();k++)
					!t[v[q[j]][k]]?++sum,++t[v[q[j]][k]]:++t[v[q[j]][k]];
			for(ll j=0;j<(ll)q.size();j++){
				for(ll k=0;k<(ll)v[q[j]].size();k++)
					--t[v[q[j]][k]];
				ans[q[j]]=sum;
			}
		}
		else{
			for(ll j=0;j<tms;j++)
				q.push_back(q[j]);
			ll l=0,r=0;
			for(r=0;r<tms;r++)//r=tms
				for(ll k=0;k<(ll)v[q[r]].size();k++)
					!t[v[q[r]][k]]?++sum,++t[v[q[r]][k]]:++t[v[q[r]][k]];
			for(ll k=0;k<(ll)s[q[r]].size();k++)
				!t[s[q[r]][k]]?++sum,++t[s[q[r]][k]]:++t[s[q[r]][k]];
			ans[q[l]]=sum;
			while(l<=r){

				for(ll k=0;k<(ll)s[q[r]].size();k++)
					t[s[q[r]][k]]==1?--sum,--t[s[q[r]][k]]:--t[s[q[r]][k]];
				for(ll k=0;k<(ll)v[q[r]].size();k++)
					!t[v[q[r]][k]]?++sum,++t[v[q[r]][k]]:++t[v[q[r]][k]];
				++r;
				if(r==(ll)q.size())break;
				for(ll k=0;k<(ll)s[q[r]].size();k++)
					!t[s[q[r]][k]]?++sum,++t[s[q[r]][k]]:++t[s[q[r]][k]];
				for(ll k=0;k<(ll)v[q[l]].size();k++)
					t[v[q[l]][k]]==1?--sum,--t[v[q[l]][k]]:--t[v[q[l]][k]];
				++l;
				ans[q[l]]=sum;
			}
			for(;l<(ll)q.size();l++)
				for(ll k=0;k<(ll)v[q[l]].size();k++)
					--t[v[q[l]][k]];
		}
		q.clear();
	}
	for(ll i=1;i<=n;i++)
		printf("%lld\n",ans[i]);
	return 0;
}
```
