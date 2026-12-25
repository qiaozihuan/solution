不基于树分治的单 $\log$ 做法。

记题面中的 $mod$ 为 $P$，那么题目相当于对于每个点求出以它为起点，路径长度 $\bmod\ P$ 的最大值。

任选一点作为根，并求出根到点 $i$ 的距离 $d_i$（在模 $P$ 意义下）。

考虑在每对点 $(x,y)$ 的 $\text{LCA}$ 统计路径 $x\rightsquigarrow y$ 的贡献。

枚举 $\text{LCA}(x,y)=p$，那么 $\operatorname{dis}(x\rightsquigarrow y)\equiv d_x+d_y-2d_p\pmod P$。

依次考虑 $p$ 的每个子树，每次处理一个子树和前面所有子树间的路径。对于统计 $p$ 为端点的情况，可以把单点 $p$ 也看作子树进行计算。

设这两部分的集合分别是 $A,B$，考虑启发式合并，令 $|A|\le|B|$。

### 更新 $A$ 中点的答案

枚举 $x\in A$，求出 $a_x=(d_x-2d_p)\bmod P,b_x=P-a_x$。

那么有

$$
(d_x+d_y-2d_p)\bmod P\\
=(a_x+d_y)\bmod P\\
=
\begin{cases}
d_y-b_x+P&d_y<b_x\\
d_y-b_x&d_y\ge b_x
\end{cases}
$$

第一种情况恒大于第二种，因此优先在 $y\in B$ 的 $d_y$ 中找 $b_x$ 的**严格**前驱更新答案。

若找不到**严格**前驱才考虑第二种，此时取 $d_y$ 的最大值最优。

### 更新 $B$ 中点的答案

对于 $B$ 可以得出和 $A$ 一样的最优答案的结论，但不能够枚举每个点更新。

不难发现取哪一种情况只和 $x\in A$ 的 $b_x$ 中 $d_y$ 的**严格**后继有关。

因此按 $d_y$ 排序后将 $b_x$ 作为分割点，分割出的每一块都是取它右边第一个分割点最优。

具体地，将 $b$ 排序后枚举位置 $i$，所有 $d_y\in[b_{i-1},b_i)$ 的 $y$ 最优值都是 $d_y-b_x+P$。

特别地，对于 $d_y$ 大于等于最后一个 $b$ 的 $y$，对应着没有后继的情况，只能取 $d_y-b_1$。

---

用 `set` 维护前驱，使用启发式合并维护，更新 $A$ 的答案显然可以随便做。

对于更新 $B$ 的答案，发现操作是对一个区间用形如 $d_y+C$（$C$ 为常数）的东西 chkmax。

因此可以用以 $d_x$ 为下标，线段树存 $f_x=ans_x-d_x$ 的值，这样是对一个区间进行 $f_x\to\max(f_x,C)$。

可以用懒标记维护，对于属于 $B$ 的限制也可以在懒标记中记录，注意特殊处理 $d_x$ 相同的情况。

---

前面的是我想的 $\mathcal O(n\log^2n)$ 做法，GPT 大人说改进一下就能做到单 $\log$。

用 FHQ Treap 代替 `set` 维护前驱。

发现在线段树上打懒标记也可以换成在 Treap 上搞，因此 Treap 的节点记录的是 $(d_x,x)$ 的二元组，这样两部分能共用一个 Treap。

FHQ Treap 朴素的给一个区间打标记的方法，是分裂出对应区间打上标记，之后在合并回去。若这样做复杂度显然还是双 $\log$。

但这里需要同时给若干无交区间打标记，可以每次取**最中间**分割点分，分裂完挨个打上标记后再一起合并。

原本对于将 $A$ 合并到 $B$ 的操作也将 $A$ 内的点看作分割点，不断取**最中间**的分割点分裂，插入完毕后再一起合并回去。

GPT 声称这样做就是单 $\log$ 了：

设 $k=|A|,s=|B|$。每个 $x\in A$ 产生一个查询事件 $(b_x,-x)$ 和一个插入事件 $(d_x,x)$。插入事件由中序遍历得到，查询事件以 $d_x=2d_p\bmod P$ 为界分成两段，各自倒序生成。归并两类事件只需 $\mathcal O(k)$。

每次取中间事件分裂 Treap，再按「左半、当前事件、右半」的顺序处理。扫到一段旧 $B$ 时，给整段打标记，并记录最近一个非空段的最大 $d_y$。扫到查询事件时，这个值就是所需的严格前驱，因此每次查询只需 $\mathcal O(1)$。

分裂递归的同一层，各个调用涉及的节点互不相交，节点总数至多 $s+k$。若这一层有 $t$ 个调用，由对数函数的凹性，分裂与拼接的期望总开销为 $\mathcal O\left(t\log\!\left(\dfrac{s+k}{t}+2\right)\right)$。从最深一层往上数，第 $j$ 层至多有 $\mathcal O\left(\dfrac{k}{2^j}\right)$ 个调用，对各层求和得到单次合并的期望开销为 $\mathcal O\left(k\log\left(\dfrac sk+1\right)\right)$。

将这笔开销均摊给 $A$ 的 $k$ 个点。每个点分到的开销为 $\mathcal O(\log(s+k)-\log k)$，恰好对应它所在集合大小的对数增量。每个点所在集合的大小只增不减，因此它的总开销为 $\mathcal O(\log n)$，总时间复杂度为期望 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
using T=pair<int,int>;enum{N=100005};
unsigned pri[N];vector<pair<int,int>>s[N];
mt19937 rd(20120412);vector<int>vec;vector<T>q;
int n,P,Mx,Pre,d[N],f[N],rt[N],lc[N],rc[N],sz[N],mx[N],tag[N];
void upd(int x,int v){f[x]=max(f[x],v),tag[x]=max(tag[x],v);}
void push(int x){upd(lc[x],tag[x]),upd(rc[x],tag[x]),tag[x]=-1e9;}
void pull(int x){sz[x]=sz[lc[x]]+sz[rc[x]]+1,mx[x]=rc[x]?mx[rc[x]]:x;}
void split(int x,T v,int &l,int &r){
	if(!x){l=r=0;return;}push(x);
	if(T(d[x],x)<v) l=x,split(rc[x],v,rc[l],r);
	else r=x,split(lc[x],v,l,lc[r]);pull(x);
}
int merge(int l,int r){
	if(!l||!r) return l|r;return pri[l]<pri[r]?
		push(l),rc[l]=merge(rc[l],r),pull(l),l:
		(push(r),lc[r]=merge(l,lc[r]),pull(r),r);
}
void flat(int x){
	if(x) push(x),flat(lc[x]),vec.push_back(x),
		flat(rc[x]),lc[x]=rc[x]=0,pull(x);
}
int opt(int k,int l,int r){
	if(l==r) return k?Pre=d[mx[k]]:0,upd(k,vec[l]),k;
	int p=l+r>>1,L,R;auto [v,x]=q[p];
	split(k,q[p],L,R),L=opt(L,l,p);x>0?L=merge(L,x):
	f[-x]=max(f[-x],((~Pre?Pre:Mx)-v+P)%P-d[-x]);
	return merge(L,R=opt(R,p+1,r));
}
int meld(int A,int B,int v){
	if(sz[A]>sz[B]) swap(A,B);vec={},flat(A);vector<T>ins,qry;
	for(int x:vec) ins.push_back({d[x],x});
	int p=lower_bound(ins.begin(),ins.end(),T(v,0))-ins.begin();
	for(int i=p-1;~i;i--){auto [x,y]=ins[i];qry.push_back({v-x,-y});};
	for(int i=ins.size()-1;i>=p;i--){auto [x,y]=ins[i];qry.push_back({v-x+P,-y});};
	q={},ranges::merge(ins,qry,std::back_inserter(q));
	int k=q.size();vec.resize(k+1);vec[k]=-qry.front().first;
	for(int i=k-1;~i;i--){auto [x,y]=q[i];vec[i]=y<0?P-x:vec[i+1];}
	Pre=-1,Mx=d[mx[B]];return opt(B,0,k);
}
void dfs(int x,int fa){
	sz[x]=1,tag[x]=-1e9,f[x]=-d[rt[x]=mx[x]=x],pri[x]=rd();
	for(auto [p,w]:s[x]) if(p^fa) d[p]=(d[x]+w)%P,
		dfs(p,x),rt[x]=meld(rt[x],rt[p],2*d[x]%P);
}
int main(){
	scanf("%d%d",&n,&P);
	for(int i=n,u,v,w;--i;) scanf("%d%d%d",&u,&v,&w),
		s[u].push_back({v,w}),s[v].push_back({u,w});
	dfs(1,0),flat(rt[1]);for(int i=1;i<=n;printf("%d\n",f[i]+d[i]),i++);
	return 0;
}
```
