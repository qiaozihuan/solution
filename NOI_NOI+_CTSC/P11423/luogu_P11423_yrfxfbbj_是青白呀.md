直接考虑 BFS 树的形态过于复杂。我们先观察一些性质。

> 性质 $1$：走 $1$ 步即可遍历完成当且仅当存在一个入度为 $0$ 的点。在剩余的情况中，最小步数一定为 $2$。

考虑构造后半部分的解：我们取出出度最大的点 $a$，设其连向的点集为 $S$，连向它的点集为 $T$。$S$ 中的点显然可以一步到达，考虑若 $T$ 中存在一个点 $x$ 使得 $a$ 不能两步到达它，则 $x$ 向任意一个 $S$ 中的点都会连正向边。又因为 $x$ 向 $a$ 有连边，因此 $x$ 出度至少为 $|S|+1$，与 $a$ 出度最大矛盾。因此 $a$ 一定能两步到达所有点。

不妨考虑随机一个点 $a$ 扫一圈，划分出 $S$ 和 $T$ 两个集合。

> 性质 $2$：合法的点一定存在于集合 $T$ 中。

证明：

- 若存在一个点不含有入度，则它是唯一答案。其显然在 $T$ 中。
- 否则，$T$ 一定可以一步到 $a$，两步到 $S$。我们只需要考虑是否存在一个 $T$ 中的点两步内能到 $T$ 中所有其他点。注意到 $T$ 的导出子图仍然是竞赛图，根据性质 $1$，我们知道这样的点必定存在。

因此，我们可以每次在当前集合内随机一个 $a$ 扫一遍，递归至 $T$ 集合的子问题直到 $|T|=0$，此时 $a$ 就是答案。

考虑这样做的询问次数。由于 $a$ 是随机找到的，且交互库不自适应，设当前问题规模为 $m$，则每一次删去点的期望数量是 $\frac m2$。总询问次数期望为 $n+\frac n2 +\frac n4+\dots=2n$，可以通过。实际运行结果基本上小于这个值。

```cpp
#include<bits/stdc++.h>
#include"altar.h"
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define qingbai qwq
using namespace std;
typedef long long ll;
const int N=1e6+5,M=5e5+5,S=(1<<18)+5,inf=(ll)1e18+7,mo=998244353;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-inf;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
vector<int>cdd,res;
int altar(int n){
	cdd.clear(),res.clear();
	rep(i,1,n)
	    cdd.push_back(i);
	while(cdd.size()>1){
		random_shuffle(cdd.begin(),cdd.end());
		res.clear();
		int x=cdd.back();
		cdd.pop_back();
		for(auto y:cdd)
		    if(!sense(x,y))res.push_back(y);
		if(res.empty())return x;
		swap(cdd,res);
	}
	return cdd.back();
}

```
