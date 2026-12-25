## 题意简述

给定一个 $2\times n$ 的矩阵，你有五种砖块可以填进矩阵，且由部分格子已经被填上，求填满矩阵的方案数对 $10^9+7$ 取模。

## 分析

考虑动态规划，设 $f_i$ 表示前 $i$ 列的方案数，边界条件为 $f_{-1}=0， f_0 = f_1 = 1$。

由于部分格子已被提前填上，需要分类讨论。

### 情况一：前三列都未被提前填上
当第 $i, i-1, i-2$ 列都没有被提前填上时，第 $i$ 列的状态可由 $i-1, i-2, i-3$ 列的状态转移：
- 由 $f_{i-1}$ 转移：第 $i$ 列只能用两个 A 砖填充
- 由 $f_{i-2}$ 转移：第 $i, i-1$ 列可用一个 A 砖和 B、C、D、E 砖之一拼合
- 由 $f_{i-3}$ 转移：第 $i, i-1, i-2$ 列可用 BE 砖或 CD 砖拼起来

综上，此时转移方程为：

$$
f_i = f_{i-1} + 4f_{i-2} + 2f_{i-3}
$$

### 情况二：前三列存在格子被提前填上

此时由三种情况，分类讨论一下：

1. 第 $i$ 和 $i-1$ 列均无格子被提前填上，参考情况一，但此时只能由 $f_{i-1}$ 和 $f_{i-2}$ 转移，$f_i=f_{i-1}+4f_{i-2}$。

2. 第 $i$ 和 $i-1$ 列恰好有 $1$ 个格子被提前填上，此时可在第 $i$ 列填两个 A 砖，或在 $i$ 和 $i-1$ 列填 B、C、D、E 砖之一，$f_i = f_{i-1} + f_{i-2}$。

3. 否则，只能在第 $i$ 列填充，$f_i=f_{i-1}$。

## 优化

由于 $n \le 10^{18}$，直接递推不可行，考虑矩阵快速幂优化。

不难发现，对于每个被提前填上的列 $y_i$，只需对 $y_i, y_{i+1}, y_{i+2}$ 列进行特判，因为其余部分均可按情况一直接用矩阵快速幂优化。

总时间复杂度：$O(m \log n)$

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int p=1000000007;
int n,m;
int x[20005],y[20005];
struct mat{
	int a[3][3];
	mat(){
		for (int i=0;i<3;i++)for (int j=0;j<3;j++)a[i][j]=0;
	}
};
mat operator*(mat a,mat b){
	mat c;
	for (int i=0;i<3;i++){
		for (int j=0;j<3;j++){
			for (int k=0;k<3;k++){
				c.a[i][j]=(c.a[i][j]+a.a[i][k]*b.a[k][j])%p;
			}
		}
	}
	return c;
}
set<pair<int,int> > mp;
set<int> se;
mat fpow(mat a,int b){
	mat r;
	b=max(0ll,b);
	r.a[0][0]=r.a[1][1]=r.a[2][2]=1;
	for (;b;a=a*a,b>>=1)if (b&1)r=r*a;
	return r;
}
mat pw(int k){
	mat a;
	a.a[0][0]=a.a[0][1]=a.a[1][2]=1;
	a.a[1][0]=4,a.a[2][0]=2;
	return fpow(a,k);
}
mat ts(int y){
	mat res;
	res.a[0][0]=res.a[0][1]=res.a[1][2]=1;
	int su=(int)(mp.count({1,y}))+(int)(mp.count({2,y}))+(int)(mp.count({1,y-1}))+(int)(mp.count({2,y-1}));
	if (su==1)res.a[1][0]=1;
	else if (su==0)res.a[1][0]=4;
//	bool flag=(mp.count({1,y-1})&&mp.count({2,y}))||(mp.count({2,y-1})&&mp.count({1,y}));
//	if (!flag&&su<=1)res.a[1][0]=1;
	return res;
}
void solve(){
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		cin>>x[i]>>y[i];
		if (y[i]>1)se.insert(y[i]);
		if (y[i]+1<=n)se.insert(y[i]+1);
		if (y[i]+2<=n)se.insert(y[i]+2);
		mp.insert({x[i],y[i]});
	}
	mat res;
	res.a[0][0]=res.a[1][1]=res.a[2][2]=1;
	if (n==1)return void(cout<<1);
	int l=2;
	for (auto&i:se){
		res=res*pw(i-l);
		l=i+1;
		res=res*ts(i);
//		cout<<ts(i).a[1][0]<<'\n';
//		cout<<"ooo\n";
	}
	res=res*pw(n-l+1);
	mat a;
	a.a[0][0]=a.a[0][1]=1;
	cout<<(a*res).a[0][0];
}
signed main(){
	solve();
	return 0;
}
```
