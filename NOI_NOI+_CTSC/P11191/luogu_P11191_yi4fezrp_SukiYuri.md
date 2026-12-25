看到题解区的大佬们都在使用离线算法，本蒟蒻就班门弄斧，分享一个在线算法吧。

---

思路也不见得多新奇，就是可持久化线段树结合根号分治。

拿到题目，我想到对于每个操作 $mod_{i}$，找到 $last_{i}$，为使得 $mod_{i}$ 上的节点能上台表演的最大操作编号，然后将每次查询转换为询问区间 $[l,r]$ 中所有满足 $last_{i}<l$ 的 $i$ 的个数。

但是发现区间 $[l,r]$ 中，可能有一些节点出现不止一次使答案错误，所以我们定义 $prs_{u}$ 为枚举到当前操作 $mod_{i}$ 时，满足按照区间 $[prs_{u},i]$ 依次进行操作后，节点 $u$ 能上台表演的最大操作编号。特别地，当 $u$ 无法上台表演时，令 $prs_{u}=0$。 

这样我们就可以将询问 $[l,r]$ 的问题转换为询问枚举到第 $r$ 个操作时，满足$prs_{u}<l$ 的节点个数。 

首先来解决 $prs$ 的处理，对于第 $i$ 次操作：
$$ prs_{u}=
\begin{cases}
i & (u,1) \in E \\
\underset{(u,v) \in E} \max \{ prs_v \} & otherwise 
\end{cases}
$$
其中，$E$ 为边集。
  
发现这样每次操作都需要遍历一遍 $u$ 的出边，会被菊花图卡炸，所以考虑根号分治。

定义 $deg_{u}$ 为节点 $u$ 的出度，$m$ 为图的边数。

- 若 $deg_{u} \leq \sqrt{m}$ 则暴力修改，过程如上所述。
- 否则，对 $u$ 的所有出边建一条反向边，在枚举到 $u$ 的出边所连的节点时顺便把 $prs_{u}$ 更新了。

可以证明，满足 $deg_{u} > \sqrt{m}$ 的节点 $u$ 不会超过 $\sqrt{m}$ 个，若认为点数 $n$ 与边数 $m$ 同阶，时间复杂度可粗略表示为 $O(n \sqrt{n})$。

再说说可持久化线段树，显然，每次操作后，我们的 $prs$ 数组都会被改变，都需要一棵线段树来维护，而直接开 $k$ 棵线段树空间又是不允许的。
 
我们发现每次新的操作可看作是对 $prs$ 的一次单点修改，可以看作是一次插入加一次删除，这样就可以愉快地用可持久化线段树啦！

不懂的同学可以看看[模板题1](https://www.luogu.com.cn/problem/P3919)
 和[模板题2](https://www.luogu.com.cn/problem/P3834)
 ，虽然提高组考场上大概率用不上（？）

代码如下：

```cpp
#include <bits/stdc++.h>
#define fr(i,a,b) for(int i=(a);i<=(b);++i) 

using namespace std;

const int N=2e5+5,S=632;
int prs[N],ftr[N],rt[N]; 
// 现在节点上的值，将来节点上的值......
// present，future
// ftr相当于prs的一个副本，因为prs还要维护删除工作，所以不能直接赋值
bool by[N];
vector<int> e[N],b[N];
int task,n,m,k,q;

struct PST {
	int lc[N*40],rc[N*40],sum[N*40],tot;
	inline void ins(int &o,int pre,int l,int r,int p,int d) {
		o=++tot; sum[o]=sum[pre];
		lc[o]=lc[pre]; rc[o]=rc[pre];
		if(l==r) {
			sum[o]+=d;
			return;
		}
		int mid=l+r>>1;
		if(p<=mid) ins(lc[o],lc[pre],l,mid,p,d);
		else ins(rc[o],rc[pre],mid+1,r,p,d);
		sum[o]=sum[lc[o]]+sum[rc[o]];
	}
	inline int ask(int cu,int l,int r,int k) {
		if(r<=k) return sum[cu];
		int mid=l+r>>1;
		int res=ask(lc[cu],l,mid,k);
		if(mid<k) return res+ask(rc[cu],mid+1,r,k);
		else return res;
	}
}pst;
int main() {
//	cout<<sqrt(4e5);   输出: 632...
	ios::sync_with_stdio(0);
	cin>>task;
	cin>>n>>m>>k>>q;
	fr(i,1,m) {
		int u,v; cin>>u>>v;
		e[u].push_back(v);
		by[u]|=(v==1);
	}
	fr(i,1,n) if(e[i].size()>S) {
		for(int t:e[i]) 
			b[t].push_back(i);
	}
	pst.ins(rt[0],rt[0],0,k,0,n-1); // 注意从0开始！！！
	fr(i,1,k) {
		int u; cin>>u;
		pst.ins(rt[i],rt[i-1],0,k,prs[u],-1);
		if(by[u]) ftr[u]=prs[u]=i;
		else if(e[u].size()<=S) 
			for(int t:e[u]) 
				ftr[u]=max(prs[t],ftr[u]);
		prs[u]=ftr[u];
		for(int t:b[u]) ftr[t]=max(ftr[t],prs[u]);
		pst.ins(rt[i],rt[i],0,k,prs[u],1);
	}
	while(q--) {
		int l,r;
		cin>>l>>r;
		cout<<pst.ask(rt[r],0,k,l-1)<<'\n';
	}
	return 0;
}
```
