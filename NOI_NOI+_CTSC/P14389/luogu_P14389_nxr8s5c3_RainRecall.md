随机化算法。

考虑对于每个 $i$，求出它能到达的一个极大区间 $[l,r]$，这里我们预处理 $lst_i,nxt_i$ 表示一个门前/后第一个与它类型相同的钥匙，这样可以对于一个区间 $O(1)$ 往两边拓展 $1$ 的长度。

然后暴力拓展是 $O(n^2)$ 的，考虑神秘优化：如果一个点的区间已经被算完了，我们直接把这个点的区间**并到**当前的区间里，然后继续拓展。

这样如果遍历 $i=1,2,\dots,n$，依次处理其区间，复杂度还是 $O(n^2)$ 的。但是我们**随机一个排列**，按照这个顺序处理区间，看上去就比较对。

证明考虑对于每个门，去看有多少点能经过它，那么考虑所有从左边跨过它的点（右边同理分析），设这样的点的集合是 $S$，那么 $S$ 里面的点想要到达门那么必须要满足它比它右边所有在 $S$ 中的点都靠前出现（否则会把之前出现的并入当前区间导致跳过该门）。那么把 $S$ 中的点按照下标从大到小看，其出现时间期望有 $O(\log n)$ 个前缀最小值，于是每个门的贡献是 $O(\log n)$，求和是 $O(n\log n)$。

于是我们获得了一个很短的单 log 做法：


::::success[代码]
```cpp
#include<bits/stdc++.h>
#define N 500005
using namespace std;
mt19937 rnd(time(0));
int n,q,c[N],l[N],r[N],lst[N],nxt[N];
vector<int>g[N];
int tmp[N],p[N];
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<n;++i)cin>>c[i];
	for(int i=1;i<=n;++i)l[i]=r[i]=i;
	for(int i=1;i<=n;++i){
		int k;cin>>k;
		while(k--){
			int x;cin>>x;
			g[i].push_back(x);
		}
	}
	for(int i=1;i<=n;++i){
		for(int x:g[i])tmp[x]=i;
		if(i<n)lst[i]=tmp[c[i]];
	}
	for(int i=1;i<=n;++i)tmp[i]=n+1;
	for(int i=n;i>=1;--i){
		for(int x:g[i])tmp[x]=i;
		if(i>1)nxt[i-1]=tmp[c[i-1]];
	}
	for(int i=1;i<=n;++i)p[i]=i;
	shuffle(p+1,p+n+1,rnd);
	for(int j=1;j<=n;++j){
		int i=p[j];
		while(1){
			int ff=0;
			if(l[i]>1&&nxt[l[i]-1]<=r[i])--l[i],ff=1;
			if(r[i]<n&&lst[r[i]]>=l[i])++r[i],ff=1;
			if(!ff)break;
			int L=min(l[i],l[l[i]]);
			int R=max(r[i],r[r[i]]);
			l[i]=L;r[i]=R;
		}
	}
	cin>>q;
	while(q--){
		int x,y;cin>>x>>y;
		if(l[x]<=y&&y<=r[x])cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
```
