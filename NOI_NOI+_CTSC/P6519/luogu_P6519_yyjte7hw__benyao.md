# P6519 [CEOI 2010] bodyguards (day1)
:::info[题目大意]
给定一个 (0,1)-矩阵每一行和每一列的元素之和，判断是否存在这样的矩阵。
:::
## 问题转化
记矩阵各行元素和为 $p_1\ge p_2\ge\cdots\ge p_n$，各列元素和为 $q_1\ge q_2\ge\cdots\ge q_m$ 。

考虑建立二分图，其左部点为 $x_1, x_2, \cdots, x_n$，其度数为 $p_1, p_2, \cdots, p_n$，右部点为 $y_1, y_2, \cdots, y_m$，其度数为 $q_1, q_2, \cdots, q_m$，题意表明 $\sum_{i=1}^n p_i=\sum_{i=1}^mq_i$。

点 $x_i$ 和 $y_j$ 间存在边可以一一对应矩阵 $(i,j)$ 位置为 $1$。
显然存在符合题意的矩阵当且仅当能构造与其对应的简单二分图。

## 判定方法
**定理（Gale-Ryser 定理）** 给定两个非负整数数列 $p_1\ge p_2\ge\cdots\ge p_n$ 和 $q_1\ge q_2\ge\cdots\ge q_m$ 满足 $\sum_{i=1}^n p_i=\sum_{i=1}^mq_i$，存在一个简单二分图使得左部点的度数分别 $p_1, p_2, \cdots, p_m$，右部点的度数分别为 $q_1, q_2, \cdots, q_m$ 的充分必要条件是 $\forall k\in[1,n],\sum_{i=1}^kp_i\le\sum_{i=1}^m\min\{q_i, k\}$。
:::info[证明]
记二分图左部点为 $x_1, x_2, \cdots, x_n$，右部点为 $y_1, y_2, \cdots, y_m$。不妨设 $\forall i\in[1,n],deg(x_i)=p_i$ 和 $\forall i\in[1,m],deg(y_i)=q_i$。

**必要性** 

对于每一个右部点 $y_i$，它最多和左部的 $k$ 个点中的 $\min\{q_i,k\}$ 个有边相连，故 $\forall k\in[1,n],\sum_{i=1}^kp_i\le\sum_{i=1}^m\min\{q_i, k\}$。

**充分性**

考虑归纳法构造。

若我们已经构造出一个简单二分图满足 $\deg(x_k)<p_k,
\forall i\in[1,k-1],\ \deg(x_i)=p_i,
\forall i\in[k+1,n],\ \deg(x_i)=0,
\forall i\in[1,m],\ \deg(y_i)\le q_i,$，考虑如何添加或修改若干条边使得 $\deg(x_k)\leftarrow \deg(x_k)+1$，且除了 $\deg(x_k)<p_k$ 以外的所有条件仍然满足。

我们必然能找到一个 $y_a$ 使得 $\deg(y_a)<\min\{q_a,k\}$，否则 $\sum_{i=1}^k p_i > \deg(x_k)+\sum_{i=1}^{k-1}p_i
= \sum_{i=1}^m \deg(y_i)
= \sum_{i=1}^m \min\{q_i,k\}$，矛盾。

如果还没有边 $(x_k,y_a)$ 则加入该边。

否则必然存在 $b\in[1,k-1]$ 使得没有边 $(x_b,y_a)$。又因为 $\deg(x_b)=p_b\ge p_k>\deg(x_k)$，所以一定存在 $y_c$ 使得有边 $(x_b,y_c)$、没有边 $(x_k,y_c)$。删去边 $(x_b,y_c)$，加入边 $(x_b,y_a),(x_k,y_c)$。

上述操作是使得 $\deg(x_k)\leftarrow \deg(x_k)+1$ 的一个合法构造。

初始 $k=1,\ \forall i\in[1,n],\ \deg(x_i)=0$ ，当 $\deg(x_k)<p_k$ 时不断调用上述构造，然后令 $k\leftarrow k+1$。此时若 $k=n+1$ 则已经构造出一个满足条件的二分图。

这里充分性的证明相当于贪心建边，有重边则交换边调整。
:::
## 程序实现
前缀和+二分维护不等式两端。
只需检查所有 $l \in [1, m]$：
$$
\sum_{j=1}^{l} q_j \le \sum_{i=1}^{n} \min(p_i, l)$$
因为各列和相同的段内部，$q_j$ 为常数，且 $\sum_{j} q_j$ 与 $\sum_i \min(p_i, l)$ 在段内都是线性的，最大值出现在各段端点，所以只需在每个列段处理完后检查一次即可。
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;
int n,m,l,r,sum1,sum2,v[200005],h[200005],s[200005];
pii a[200005],b[200005];
int check(int k){
	int x=upper_bound(v,v+n,k)-v;
	return s[x]+(h[n]-h[x])*k;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i=0;i<n;i++){
		cin >> a[i].first >> a[i].second;
		r+=a[i].first*a[i].second;
	}
	cin >> m;
	for(int i=0;i<m;i++){
		cin >> b[i].first >> b[i].second;
		l+=b[i].first*b[i].second;
	}
	if(r!=l){
		cout << 0<<endl;return 0;
	}
	sort(a,a+n);
	sort(b,b+m,greater<pii>());
	for(int i=0;i<n;i++){
		v[i]=a[i].first;
		h[i+1]=h[i]+a[i].second;
		s[i+1]=s[i]+a[i].first*a[i].second;
	}
	for(int i=0;i<m;i++){
		sum1+=b[i].second;
		sum2+=b[i].first*b[i].second;
		if(sum2>check(sum1)){
			cout << 0<<endl;return 0;
		} 
	}
	cout <<1<<endl;
	return 0;
}
```
