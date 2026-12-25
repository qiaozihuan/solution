考虑一棵染色成功的树，假设我们使用了 $k(k\neq 1)$ 种颜色，结论是我们一定能找到它的一棵大小为 $\frac{n}{k}$ 的子树满足子树内所有点的颜色相同。

证明使用反证法：如果不存在满足结论的子树则一定存在一个连通块将树分成了上下两个部分，则对于在这个连通块下方的任意一棵子树，一定满足大小为 $\frac{n}{k}$ 的倍数，且不为一倍，那我们就一定能在这棵子树内找到一个同样条件的连通块，最后发现如果不存在满足结论的子树，则流程没有边界，所以一定存在满足结论的子树。

得到结论并找到这样的子树后，我们发现删掉这棵子树后，染色方案不会受到任何影响，所以如果我们不断重复上述过程，则一定能将整棵树删空，通过这我们得到了一个存在 $k$ 种颜色染色方案的必要条件：至少有 $\frac{n}{k}$ 棵子树的大小为 $k$ 的倍数。

同时这个条件也是充分的，因为我们只需要修改一下上述删树过程：每次找到一棵大小为 $k$ 的子树，删掉并全部染成同一种颜色，这样一定能得到一棵合法染色的树。

得到充要条件后考虑编码：只需要记录下每个大小的子树有多少棵，枚举 $n$ 的因数 $d$，把大小为 $d$ 倍数的子树个数加起来为 $sum$，如果 $sum\geq \frac{n}{d}$，就存在合法方案，时间复杂度是远优于调和级数的，注意本题如果使用 `vector` 建树会因为大量 `push_back` 导致 TLE，直接倒着枚举即可，代码如下：

::::info[点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1200005;
vector<int> p;
int n,fa[N],sz[N],cnt[N];
int read(int x=0){
	char ch=getchar();
	while(!isdigit(ch))  ch=getchar();
	for(;isdigit(ch);ch=getchar())
		x=(x<<1)+(x<<3)+(ch^48);
	return x;
}
void solve(int ans=0){
	for(int i=1;i<=n;i++)  cnt[i]=0,sz[i]=1;
	for(int i=n;i>=2;i--)  sz[fa[i]]+=sz[i];
	for(int i=1;i<=n;i++)  cnt[sz[i]]++;
	for(auto x:p){
		int tmp=0;
		for(int i=x;i<=n;i+=x)  tmp+=cnt[i];
		if(tmp>=n/x)  printf("%d\n",x);
	}
}
int main(){
	n=read();
	for(int i=2;i<=n;i++)  fa[i]=read();
	for(int i=1;i*i<=n;i++){
		if(n%i!=0)  continue;
		p.push_back(i);
		if(i*i!=n)  p.push_back(n/i);
	}
	sort(p.begin(),p.end());
	for(int i=1;i<=10;i++){
		printf("Case #%d:\n",i),solve();
		for(int j=2;j<=n;j++)
			fa[j]=(fa[j]+19940105)%(j-1)+1;
	}
}
```
::::
