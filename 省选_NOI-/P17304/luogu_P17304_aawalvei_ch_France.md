[点击此处食用更佳。](https://www.luogu.com.cn/article/aawalvei)

## 赛时经历：

我认为这道题目还是很难的，比赛的时候这道题我花了很长的时间。

## 思路：

  这道题的关键在于把 LCA 问题转化为树上的中位数问题。对于任意三个不同的点 $r,u,v$，以 $r$ 为根时 $u,v$ 的最近公共祖先恰好是这三个点在树上的中位数点（即到三个点距离之和最小的点，或者说是三条路径两两相交的唯一交点）。因此，题目要求的 $lca_{u \oplus v}(u,v)$ 其实就是三点 $u \oplus v,u,v$ 的中位数。
  
于是原问题转化为：对每一对不同的非零点 $a,b$，设 $c=a \oplus b$，求三点 $a,b,c$ 的中位数节点。我们需要对每个节点 $x$ 统计它作为这样的中位数出现的次数的奇偶性，最后把所有出现奇数次数的节点编号异或起来。

先处理包含 $0$ 节点的点对。如果点对 $0,x$ 参与，那么 $c=0 \oplus x=x$，三点是 $0,x,x$，其中两个点相同，中位数就是 $x$。这种情况会让 $x$ 的出现次数增加 $1$。所以我们可以先记录每个非零点 $x$ 额外加一次，也就是在最终答案中把 $x$ 异或一次。

对于剩下的点对 $(a,b)$，$a,b$ 均不为 $0$，且 $a \neq b$。我们固定一个节点 $x$，考虑它在哪些点对中会成为中位数。去掉节点 $x$ 后，树会分成若干个连通块。对于点对 $(a,b)$ 以及 $c=a \oplus b$，三点的中位数是 $x$ 当且仅当 $a,b,c$ 中至少有两个节点分别位于去掉 $x$ 后不同的连通块中（且不在包含 $x$ 的那个连通块，但这里我们只考虑非零点，所以只需看 $a,b,c$ 所在的连通块）。更具体地，由于三点中任意两点不可能相同，且三点总和是偶数（因为 $a \oplus b \oplus c=0$），我们可以推导出：三点 $a,b,c$ 的中位数为 $x$ 的充要条件是这三个点不在去掉 $x$ 后的同一个连通块里，并且没有两个点落在同一个连通块（即它们分布在至少两个不同的连通块中）。

不过直接枚举点对仍然太复杂。设去掉 $x$ 后，非零点集 $V_{0}$ 被分成若干连通块，块大小分别为 $m_1,m_2,\cdots,m_k$。考虑所有可能的 $(a,b)$ 对，其中 $c=a \oplus b$。如果三个点 $a,b,c$ 全部落在同一个连通块内，那么中位数显然不会是 $x$。如果它们至少分布在两个连通块中，那么中位数是 $x$ 的次数就需要计算。经过推导，可以得到：对于固定的 $x$，符合条件的点对数目的奇偶性等于总非零点对数 $C(|V|-1,2)$ 的奇偶性异或每个连通块内部点对数之和的奇偶性。

设：
$$s_x=\sum C(m_i,2) \bmod 2$$
那么满足条件的点对数目的奇偶性为：
$$C(2^{n}-1,2) \bmod 2 \oplus s_x$$
此外，还要注意到包含 $0$ 的那个连通块比较特殊，因为我们的点集不包括 $0$。在去掉 $x$ 后，$0$ 所在的那个连通块中，非零节点的个数为 $m_0-1$（其中 $m_0$ 是该连通块的总节点数，包括 $0$）。这个修正体现在 $S_x$ 的计算中需要额外减去 $0$ 的影响，但我们可以直接用下面的方式：

最终，对于每个非零点 $x$，它作为中位数出现的总次数奇偶性为：
$$c(2^{n}-1,2) \bmod 2 \oplus s_x' \oplus ((2^{n}-sub_x-1) \bmod 2)$$
其中 $sub_x$ 是以 $0$ 为根时 $x$ 的子树大小（即包含 $x$ 的那一侧的节点数），$2^{n}-sub_x$ 是去掉 $x$ 后包含 $0$ 的那个连通块的总节点数。这个式子的最后一项来自对含 $0$ 连通块的修正，因为 $0$ 本身不参与点对，所以该块中非零节点数为 $(2^{n}-sub_x-1)$，它的奇偶性会影响 $s_x$ 的贡献。

总的来说，我们可以先做一次以 $0$ 为根的 DFS 得到每个节点的父节点和子树大小。然后对于每个节点 $x$，枚举与它相邻的每条边，得到去掉 $x$ 后每个连通块的大小 $sz$。对于每个 $sz$，计算 $C(sz,2) \bmod 2$，它等于 $1$ 当且仅当 $sz \bmod 4$ 为 $2$ 或 $3$。把这些值异或起来得到 $s_x'$（注意这里包含所有连通块，包括含 $0$ 的块）。然后根据公式，我们还需要把含 $0$ 的那块的特殊修正考虑进去：具体操作是，如果 $x \neq 0$，令 $B=(2^{n}-sub_x-1) \bmod 2$，那么 $x$ 的出现次数奇偶性等于 $K \oplus s_x' \oplus B$，其中 $K=C(2^{n}-1,2) \bmod 2 \oplus 1$（因为之前已经处理了含 $0$ 点对的额外一次，所以这里要异或 $1$ 来抵消）。如果结果是 $1$，就把 $x$ 异或到答案上。

## 复杂度分析：

总时间复杂度：$O(2^n)$。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
using namespace std;
int t;
long long n;
signed main(){
	I_love_ch;
	China;
	France;
	cin>>t;
	while(t--){
		cin>>n;
		n=1<<n;
		int tot=0;
		vector<int> head(n,-1);
		vector<int> to(2*(n-1));
		vector<int> nxt(2*(n-1));
		auto add=[&](int from,int too){
			to[tot]=too;
			nxt[tot]=head[from];
			head[from]=tot++;
		};
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			add(u,v);
			add(v,u);
		}
		vector<int> fa(n,-1);
		vector<int> q;
		q.reserve(n);
		q.push_back(0);
		fa[0]=-1;
		for(int j=0;j<(int)q.size();j++){
			int u=q[j];
			for(int i=head[u];i!=-1;i=nxt[i]){
				int v=to[i];
				if(v==fa[u]) continue;
				fa[v]=u;
				q.push_back(v);
			}
		}
		vector<int> sub(n,1);
		for(int j=n-1;j>=0;j--){
			int u=q[j];
			for(int i=head[u];i!=-1;i=nxt[i]){
				int v=to[i];
				if(fa[v]==u) sub[u]+=sub[v];
			}
		}
		long long tott=(n-1)*(n-2)/2;
		int k=(int)((tott&1)^1);
		int ans=0;
		for(int u=0;u<n;u++){
			int cnt=0;
			for(int i=head[u];i!=-1;i=nxt[i]){
				int v=to[i];
				int size=0;
				if(fa[v]==u) size=sub[v];
				else if(fa[u]==v) size=n-sub[u];
				else continue;
				int sum=(size&2)?1:0;
				cnt=cnt^sum;
			}
			if(u==0) continue;
			int sum1=(n-sub[u]-1)&1;
			int sum2=cnt^sum1;
			if(sum2^k) ans^=u;
		}
		cout<<ans<<"\n";
	}
	ch_France;
}
```
