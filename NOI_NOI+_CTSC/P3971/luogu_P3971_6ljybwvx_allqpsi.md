比赛时没做出来，现在来打题解了。

首先我们拿到一个数组 $a$ 我们便有了一个贪心思路：让 $a_{i}$ 更大的数尽可能小，若两个数的 $a_{i}$ 一样，则让靠后的那个数尽可能小。

为什么是让靠后的那个数尽可能小呢？因为若是前面的数更小，后面的便可从前面的数推过去，就不符合 $a_{i}$ 了。

那我们又推出一个东西：对于一个 $a_{i}$ 它肯定从离它最近的 $a_{i}-1$ 推过来，因为更靠后的那个 $a_{i}-1$ 是最大的。

那我们从那个数推过来知道了，我们便给推过来的那个数与 $i$ 连边，这样便会得到一个树。

这时，我们根据插入边时的顺序的反序跑 dfs 就得到最优的 $x$ 数组了。

为什么呢？别的题解没怎么讲这一点，我来分析一下：插入边的顺序必定是位置在前的数先建边的。我们将此反过来，便可使两个 $a_{i}$ 相等的数更后的数更小。又因为 dfs 的性质，推过来的那个数必定比当前的数更小。因此其 $dfn$ 序便为最优的 $x$ 数组。

如图（有点扭，请别见怪）：

![](https://cdn.luogu.com.cn/upload/image_hosting/0twlb1ua.png)

此图是样例一建出来的图，显然在图中，点一在 $dfn$ 序中的值小于点三的值，点三的值小于点二的值。以此类推，可见此树的 $dfn$ 序必满足 $a$ 数组。因此 $x$ 数组便为：1 4 2 3 了。

貌似前向星更简单实现插入边时的顺序的反序，不过个人更喜欢向量。

还有一点的话就是树的根节点是零，这会让 $dfn$ 序加一，可显然并不会影响结果。

### 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,n) for(int i=1;i<=n;i++)
#define frep(i,n) for(int i=n;i>=1;i--)
#define zfrep(i,n) for(int i=n-1;i>=0;i--)
#define set(ai) memset(ai,0,sizeof(ai));
using namespace std;
const int N=1e5+5;
int n,a,ai[N],dfn[N],l=0,ans=0,f[N];
vector<int>vi[N];
void dfs(int x,int fa){
	dfn[x]=++l;
	zfrep(i,vi[x].size()){
		int v=vi[x][i];
		if(v==fa)continue;
		dfs(v,x);
	}
}
signed main(){
	cin>>n;
	rep(i,n){
		cin>>a;
		vi[ai[a-1]].push_back(i);
		ai[a]=i;
	}
	dfs(0,0);
	l=0;
	frep(i,n){//cout<<dfn[i]<<' ';
		if(f[l]<dfn[i])a=++l,f[l]=dfn[i];
		else a=upper_bound(f+1,f+1+l,dfn[i])-f;
		f[a]=min(f[a],dfn[i]);
		ans+=a;
	}cout<<ans;
}
```

~~制作不易，点个赞呗。~~
