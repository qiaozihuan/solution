::::info[fun]
和 Deepseek 智斗，想说服它这题可以图论建模然后神秘染色，然后搞来搞去自己想到正解了/hanx。
::::

## 思路

把每个区间看成点，两个区间相交就连边。我认为有 $n$ 行就有 $n$ 种颜色可以染，颜色编号为 $1$ 到 $n$。

为了满足题目中的限制，两个点之间有直接连边时，颜色编号差的绝对值必须大于 $1$。

::::info[团]
指一个点集中，任意两个点之间都有直接连边。

最大团即最大的满足这个条件的点集。
::::

不难想到，对图中的一个团，给他们分别隔一位染色，肯定是最优的。

设图中最大团的大小为 $w$，那么要给这个团中的点染色，形如 $1,3,5 \dots 2w-1$，这样肯定可以保证满足限制。

但是总共只有 $n$ 个颜色啊！若 $2w-1>n$，必然最少有 $2w-1-n$ 个相邻结点对染色存在冲突。

::::info[证明 $2w-1-n$ 是下界]
前提是 $2w-1>n$。

这是因为团内 $w$ 个点两两有边，必须占 $w$ 个不同颜色；且任意两个颜色差要大于 $1$，也就是要隔位放，最紧凑需要 $2w-1$ 个颜色。

现在只有 $n$ 个颜色，缺了 $2w-1-n$ 个颜色，每缺一个颜色就至少有一对原本能隔开的点被迫相邻，从而产生 $1$ 点贡献，所以答案至少是 $2w-1-n$。

::::

想到这里，这道题思路就完善了。

找最大团，即找一个点被区间覆盖的次数最多。可以使用扫描线。

如何构造染色方案？考虑给每个点代表的区间按照左端点排序，用小根堆来处理颜色分配。

堆里存每种颜色被使用的最后一个区间的右端点以及该颜色编号。处理当前区间时，先把堆中所有右端点小于当前区间左端点的颜色弹出，放进一个可复用颜色集合。

然后从这些颜色里取编号最小的颜色，如果没有，就新建一个颜色。这样得到的颜色数恰好为 $w$。每种颜色内部放的区间两两不相交，所以这些区间可以放在同一行。

接着把这 $w$ 种颜色按编号顺序确定它们实际所在的行。具体地，令当前行号 `now = 1`，按颜色编号 $1$ 到 $w$ 依次分配。对于第 $i$ 种颜色，它所在的行就是 `now`，然后 `now++`；如果 $i < w$ 且剩余行数足够插入空行，即 $n - now + 1 > w - i$，则再 `now++`。这样能保证所有行号不超过 $n$，且实际产生的相邻冲突数恰好为 $ans$。

::::info[证明恰好为 $ans$]
在扫描线分配颜色时，颜色编号是递增创建的。每当新建一种颜色，都是因为当前区间与所有颜色对应的区间都重叠。

因此，颜色编号相邻的两种颜色，它们对应的区间一定重叠。

行号分配恰好让 $2w-1-n$ 对相邻颜色编号被分到相邻行号，这些行号对必然产生冲突；其余相邻颜色编号之间至少隔了一行，不产生冲突。

所以冲突数恰好为 $2w-1-n$，等于下界。

::::

最后按原输入顺序输出每个区间对应颜色的行号即可。

复杂度 $O(n \log n)$。

## 代码

注意多测清空，~不然你就变成泡腾片~。

::::success[code]
```cpp
// code by Umbrella.
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define pii pair<int,int>
#define fir first
#define sec second
#define pb push_back
namespace Umbrella{
	struct Node{
		int l,r,idx;
	};
	struct Qu{
		int r,c;
		bool operator<(const Qu& o)const{
			return r>o.r;
		}
	};
	int n;
	Node a[200005];
	int col[200005];
	bool cmp(Node x,Node y){
		return x.l<y.l;
	}
	inline void solve(){
		cin>>n;
		rep(i,1,n){
			cin>>a[i].l>>a[i].r;
			a[i].idx=i;
		}
		sort(a+1,a+n+1,cmp);
		priority_queue<Qu> pq;
		set<int> ue;
		int nc=1;
		rep(i,1,n){
			while(!pq.empty()&&pq.top().r<a[i].l){
				int c=pq.top().c;
				pq.pop();
				ue.insert(c);
			}
			int c;
			if(!ue.empty()){
				c=*ue.begin();
				ue.erase(ue.begin());
			}else{
				c=nc++;
			}
			col[a[i].idx]=c;
			pq.push({a[i].r,c});
		}
		int w=nc-1;
		int ans=max(0LL,2*w-1-n);
		cout<<ans<<'\n';
		int row[200005];
		int now=1;
		rep(i,1,w){
			row[i]=now;
			now++;
			if(i<w&&n-now+1>w-i) now++;
		}
		rep(i,1,n) cout<<row[col[i]]<<' ';
		cout<<'\n';
	}
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int _T=1;
	cin>>_T;
	while(_T--){
		Umbrella::solve();
	}
	return 0;
}

/*

————啊哈哈，没错。
————诺亚不需要这种看了就羞愧的画。诺亚最讨厌这些画了。

*/
```
::::
