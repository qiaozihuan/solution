这不就是 CF2150E1 吗。

和 CF2150E1 类似，我们把整个序列二分，假如两半的集合为 $L,R$，假如我们知道当前序列的集合 $S$，那么我们不妨询问 $S$ 每个数是否在 $L$ 中，假如得到的左边的数集合为 $X$。

- $|X|=|L|-1$，那么继续往左边递归即可。
- $|X|=|L|$，那么我们询问 $X$ 每个数是否在 $|R|$ 中，如果有数是的话，那么就找到了。否则，递归右边即可。

考虑到由于往左和往右递归的次数不同，那么我们希望找到一个最优分割点。

注意到我们往左边本质上用 $|X|$ 次操作排除了 $|X|-|L|$ 个数，往右边则用 $|X|+|L|$ 次操作排除了 $|L|$ 个数。

平衡一下可得 $\frac{|X|}{|X|-|L|}=\frac{|X|+|L|}{|L|}$，可得 $|L|=\frac{\sqrt 5-1}2|X|$ 时最优，于是过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
bool chiedi(vector<int> S, int x);

const double cut=0.618;

int solve(int l,int r,vector<int> v){
	int mid=l*(1-cut)+r*cut;
	vector<int> L;
	for(int i=l;i<=mid;i++) L.push_back(i);
	vector<int> X,Y;
	for(int i:v){
		if(chiedi(L,i-1)) X.push_back(i);
		else Y.push_back(i);
	}
	if(X.size()<L.size()) return solve(l,mid,X);
	else{
		vector<int> R;
		for(int i=mid+1;i<=r;i++) R.push_back(i);
		for(int i:X){
			if(chiedi(R,i-1)){
				return i;
			}
		}
		return solve(mid+1,r,Y);
	}
}

int delibera(int n){
	vector<int> v;
	for(int i=1;i<=n;i++) v.push_back(i);
	return solve(0,n,v)-1;
}
```
