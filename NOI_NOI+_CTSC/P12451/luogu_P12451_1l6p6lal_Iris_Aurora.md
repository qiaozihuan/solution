> 有一个 $n$ 个节点的未知无向图 $G$，
>
> 会给到你 $n$ 张图，每张图是删除原图中一个节点以及其相连的所有边后，将剩余 $n-1$ 个点重新随机编号为 $1\sim n-1$ 后的图，保证每张图删除的原图节点互不相同。
>
> 你要根据这 $n$ 张图得到 $G$ 中所有连通块的大小，并从小到大输出。
>
> $3\le n\le 300$。

不妨设 $G$ 中连通块有 $k$ 个，大小为 $a_1\sim a_k$，$a_1\le a_2\le \cdots\le a_k$。

考虑删除一个点 $u$ 的影响：

- $u$ 是孤立点，连通块个数变为 $k-1$。
- $u$ 不是孤立点但 $u$ 是割点，连通块个数变为 $>k$。
- 否则 $u$ 是非割点，连通块个数仍为 $k$。

注意到一定能找出一个孤立点或者非割点删除，使得连通块个数为 $k-1$ 或 $k$。

> 图中一定有孤立点或非割点，因为我们对于大小 $\ge 2$ 的连通块建立生成树，生成树至少有 $1$ 个叶子，
>
> 删除生成树的叶子不影响其它节点的连通性。

于是我们只保留连通块数量最小的图（连通块数量为 $k-1$ 或 $k$），考虑如何恢复原图连通块大小。

若原图没有孤立点：那么每次相当于将 $a_1\sim a_k$ 中选择一个 $a_j\to a_j-1$，然后给你重新排序后的序列 $b$。发现这些序列中 $b_i$ 一定 $\le a_i$，因为要么 $j<i$ 第 $i$ 个数不变，要么有 $j>i$，$a_j-1$ 之后排到 $a_i$ 前面，此时第 $i$ 个数只会变小或不变。

所以取所有序列中第 $i$ 个数的最大值 $ans_i=\max\{b_i\}$，我们认为 $ans_i=a_i$。

此时我们还原的 $\sum ans_i$ 应该 $=n$，但如果 $\not=n$，考虑是出现了什么情况：

- 若原图存在 $t$ 个孤立点时，会出现 $t$ 个一样的 $t-1$ 个 $1$ 开头的 $b$ 序列，因为我们保留连通块数量最小的图，所以此时我们其实保留了 $k-1$ 个连通块的图，加上一个孤立点即可。
- 否则存在 $ans_i<a_i$，这个 $i$ 一定 $=1$，不然 $j<i$ 时，$b_i=a_i$，然后我们要让无论哪个 $a_i$ 减 $1$ 后的 $b$ 序列都 $=[a_1-1,a_2,a_3,\cdots,a_k]$，推出此时 $a_1=a_2=\cdots a_k$，所以令 $ans_1\to ans_1+1$ 即可。

考虑怎么判断原图是否存在孤立点，记录 $=ans$ 的序列 $b$ 有 $nw$ 个，如果 $nw=\sum [ans_i=1]+1$，那么原图有孤立点。

时间复杂度 $\mathcal{O}(n(m\alpha(n)+n\log n))$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 3e2 + 10;

int n,m,nw=0,sum=0,cnt1=0;
int fa[MAXN],siz[MAXN];
vector<int>Ans;

int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}

int main(){
	freopen("graph.in","r",stdin);
	freopen("graph.out","w",stdout);
	scanf("%d",&n);
	FL(tm,1,n){
		scanf("%d",&m);
		FL(i,1,n-1) fa[i]=i,siz[i]=1;
		FL(i,1,m){
			int u,v;
			scanf("%d%d",&u,&v);
			u=find(u),v=find(v);
			if(u==v) continue;
			fa[u]=v,siz[v]+=siz[u];
		}
		vector<int>V;
		FL(i,1,n-1) if(find(i)==i) V.push_back(siz[i]);;
		sort(V.begin(),V.end());
		if(Ans.empty()||(int)Ans.size()>(int)V.size()) Ans=V,nw=0;
		else if((int)Ans.size()==(int)V.size())
			for(int i=0;i<(int)Ans.size();i++)
				if(Ans[i]<V[i]) Ans[i]=V[i],nw=0;
		nw+=(Ans==V);
	}
	for(auto i:Ans) sum+=i,cnt1+=(i==1);
	if(sum<n){
		if(nw==cnt1+1) Ans.push_back(1);
		else Ans[0]++;
	}
	sort(Ans.begin(),Ans.end());
	printf("%d\n",(int)Ans.size());
	for(auto i:Ans) printf("%d ",i);
	puts("");
}
```
