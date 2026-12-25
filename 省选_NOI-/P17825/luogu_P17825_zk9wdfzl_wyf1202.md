### 题目分析

操作次数是 $n\log n$ 量级的，我们使用分治构造操作序列。考虑要解决子问题 `solve(x,y,z,L,R)`，即将第 $x$ 堆顶部（其余两堆是 $y,z$）编号属于 $[L,R]$ 的箱子排序。

对于每个问题找到编号的中点 $m$，将第 $x$ 堆顶部的 $R-L+1$ 个箱子依次取出：
- 编号不超过 $m$ 的放入第 $y$ 堆。
- 编号大于 $m$ 的放入第 $z$ 堆。

这样就将原问题划分成两个规模更小的子问题。

接下来 **先递归处理编号较小的一半，再处理编号较大的一半**。设当前子问题要把这些物品放置在 $y$ 上，则我们先将左半部分排序放到 $y$ 上，再将右半部分排序也堆上去。由于 $y,z$ 等价，我们实际只用给一个 `op` 表示是否堆回到 $x$。

边界情况 $L=R$ 时，只有一个箱子，直接根据 `op` 决定是否移动。如果原序列已经有序，则无需进行操作。

由于较大的编号总是在较小编号的上方，因此可以保证最终顺序正确。

### 复杂度分析

每层分治中，每个箱子最多移动一次，每个箱子在递归终点最多再移动一次。操作次数满足 $K\le n(\lceil\log_2 n\rceil+1)$。当 $n\le500$ 时，有 $K\le500(9+1)=5000$，足以通过。

时间复杂度和空间复杂度均为 $O(n\log n)$。

:::info[参考代码]
```cpp
#define int long long
#define pb emplace_back
const int N=1e6+5;
int n,m; vector<int>s[4];
vector<pair<int,int>>res;
inline void upd(int u,int v){
	s[v].pb(s[u].back()),s[u].pop_back(),res.pb(u,v);
}
inline void solve(int x,int y,int z,int L,int R,bool op=1){
	if(L==R){
		if(op)upd(x,y);
		return;
	}
	int mid=L+R>>1;
	for(int i=1;i<=R-L+1;++i)
		if(s[x].back()<=mid)upd(x,y);
		else upd(x,z);

	if(op){
		solve(y,x,z,L,mid,0);
		solve(z,y,x,mid+1,R);
	} else {
		solve(y,x,z,L,mid);
		solve(z,x,y,mid+1,R);
	}
}
inline void OIer_WiFi(){
	scanf("%lld%lld",&n,&m);
	bool srt=0;
	for(int i=1,x;i<=n;++i)
		scanf("%lld",&x),s[1].pb(x),srt|=(x!=i);

	if(srt)solve(1,2,3,1,n,0);
	printf("%zu\n",res.size());
	for(auto [x,y]:res) printf("%lld %lld\n",x,y);
}
signed main(){OIer_WiFi();}
```
:::
