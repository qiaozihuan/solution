## 思路

何意味，模拟赛 T2 这么糖。

考虑每个矩形覆盖的过程。发现其实就是在 $x$ 轴、$y$ 轴上的两个线段，选取线段或其补集，最后组成一个矩形。

所以其实两个坐标轴之间是没有关系的，问题转化为一维，以 $x$ 轴上的为例，不妨加入一条线段 $[0,X]$，问题变成了 $n$ 条线段，任意选取本身或补集，交区间的最大值。

对区间离散化，然后考虑每一个内部没有线段端点的小区间，发现对于每个区间是其本身还是补集包含这个子区间是可以确定的。

考虑区间能否合并。发现区间合并的充要条件是两个区间的被包含关系相同，这个可以哈希处理，每次异或上一个随机值即可，然后维护相同段的哈希权值和，答案即为权值和的最大值。

## 代码

注意使用 `mt19937_64`。

```cpp
ll solve(const vector<pii> &vec,int x)
{
	memset(c,0,sizeof c);
	_Mp.clear(),lsh.clear();
	for(auto [a,b]:vec) lsh.push_back(a),lsh.push_back(b);
	lsh.push_back(0),lsh.push_back(x);
	sort(lsh.begin(),lsh.end());
	lsh.erase(unique(lsh.begin(),lsh.end()),lsh.end());
	for(auto [a,b]:vec)
	{
		int tmpa=lower_bound(lsh.begin(),lsh.end(),a)-lsh.begin(),
			tmpb=lower_bound(lsh.begin(),lsh.end(),b)-lsh.begin();
		ull hsh=mt();
		c[tmpa]^=hsh;
		c[tmpb]^=hsh;
	}
	ull r=0;
	ll ans=0;
	for(int i=0;i<(int)lsh.size()-1;i++)
	{
		r^=c[i];
		_Mp[r]+=lsh[i+1]-lsh[i];
		ans=max(ans,_Mp[r]);
	}
	return ans;
}
```
