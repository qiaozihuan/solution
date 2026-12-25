## 题意
在一个 $n\times m$ 的矩形里，有若干个洞，这些洞各自有一个价值，从初始位置开始每次可以向上或向右移动一格，先手最小化到达洞的价值，后手最大化，求所有初始位置开始时结果价值的总和。

## 思路
不难想到 $O(nm)$ 的 dp，$f_{i,j,0}$ 表示先手从 $i,j$ 这个位置开始时的答案，$f_{i,j,1}$ 表示后手，转移：
$$f_{i,j,0}=\min(f_{i+1,j,1},f_{i,j+1,1})$$
$$f_{i,j,1}=\max(f_{i+1,j,0},f_{i,j+1,0})$$
将下面的式子带回上面：
$$f_{i,j,0}=\min(\max(f_{i+1,j+1,0},f_{i+2,j,0}),\max(f_{i+1,j+1,0},f_{i,j+2,0}))$$
$$=\max(f_{i+1,j+1,0},\min(f_{i,j+2,0},f_{i+2,j,0}))$$
那么可以将最后一维先后手的状态去掉。

答案为：
$$\sum_{i=1}^{n}\sum_{j=1}^{m}f_{i,j}$$

考虑优化，感性理解转移过程，先手会向着价值小的洞走，而后手会向着价值大的洞走，且这两个洞一定不在同一个方向，否则被挡在后面的洞一定无法到达。

那么可以想象最后走的过程一定是先后手向不同的方向走，所以在周围没有洞的状态下，$f_{i,j}$ 一定是从 $f_{i+1,j+1}$ 转移过来的，所以同一条对角线上的 $f$ 是相等的（周围没有洞）。

那不妨以 $x-y$ 作为一条对角线的下标，$f_i$ 可以从上下两条对角线转移过来（注意先后手分开处理），因为洞的个数是可以接受的数量级，那么我们将洞以及洞影响到的地方先处理出来，再用 `map` 模拟转移过程，一条对角线上相同的状态就一起处理，复杂度 $O(k\log k)$，可以接受。

## 代码
码风有点丑，勿喷。
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair <int,int>
#define x first
#define y second
using namespace std;
const int mod=998244353;
int n,m,k;
map <pii,int> val;
vector <pii> v;
map <int,int> f,pos;
int ans=0;
void solve(bool o){
	f.clear();
	pos.clear();
	for(pii tmp:v){
		int x=tmp.x,y=tmp.y,id=x-y;
		if((id&1)==o && pos.count(id)) ans=(ans%mod+f[id]*(pos[id]-x)%mod+mod)%mod;
		if(val.count({x,y})) f[id]=val[{x,y}];
		else f[id]= (id&1)==o ? min(f[id-1],f[id+1]) : max(f[id-1],f[id+1]);
		pos[id]=x;
	}
	for(pii tmp:f)
		if((tmp.x&1)==o)
			ans=(ans%mod+tmp.y*min(pos[tmp.x],pos[tmp.x]-tmp.x)%mod+mod)%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1,x,y,c;i<=k;i++){
		cin>>x>>y>>c;
		val[{x,y}]=c;
		for(int dx=0;dx<=2;dx++)
			for(int dy=0;dx+dy<=2;dy++)
				if(dx<x && dy<y)
					v.push_back({x-dx,y-dy});
	}
	sort(v.begin(),v.end(),[&](pii x,pii y){
		return x>y;
	});
	v.erase(unique(v.begin(),v.end()),v.end());
	solve(0);
	solve(1);
	cout<<ans;
	return 0;
}

```
