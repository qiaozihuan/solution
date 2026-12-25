### 题目描述

给你一个长度为 $n$ 的序列，选取一个数 $m$，使得这个序列中对 $m$ 进行取模后相同的数字数量最多。在此条件下输出最大的 $m$。

### 思路

**规律：**如果两个数模 $m$ 同余，那么它们的**差值**一定是 $m$ 的倍数。因此 $m$ 的质因子一定是差值的质因子。但要注意，**合数 $m$ 也可能是最优解**（比如多个差值的最大公约数是 $6$，虽然它的质因子 $2$ 和 $3$ 也满足条件，但 $m=6$ 本身更大）。所以我们在统计质因子时，必须同时维护这些差值的**最大公约数**。

**暴力思路：**
直接枚举 $m$ 从 $2$ 到 $10^7$，每次把整个数组扫一遍统计余数，时间复杂度 $O(NM)$，必然超时。

**正解思路（随机化）：**

因为 $m$ 一定是某两个数差值的约数，所以我们可以：

1. 随机挑选一个数作为基准点 $x$。
2. 计算所有数与 $x$ 的差值 $d_i$。
3. 如果 $d_i = 0$，说明该数与 $x$ 相等，必定属于同余组，统计进 $eq$。
4. 如果 $d_i > 0$，分解 $d_i$ 的质因数。对于每个质因子 $q$：

- 记录它出现的次数 $c_{q}$。
- 维护包含该质因子的所有差值的**最大公约数** $g_{q}$。

5. 当前质因子 $q$ 能覆盖的最大同余数量就是 $c_{q} + eq$。
6. 如果这个数量超过了历史最大值，或者数量相等但 $g_{q}$ 更大，就更新答案。
7. 随机重复 $25$ 次，以极大概率覆盖最优解。

:::warning[温馨提醒]
**一定要删掉 `long long`, 不然你会爆空间**。
:::

### 代码实现

:::success[AC code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const int M=1e7+7;
int n;
int a[N];
int p[M];  // 最小质因子
int g[M];  // 最大公约数
int c[M];  // 计数
char v[M]; // 时间戳（判断当前轮次是否访问过）
int mx;
int ans=1;
int idx=2;
// 预处理最小质因子
void init(){
	for(int i=2;i<=mx;i++){
		if(!p[i]){
			for(int j=i;j<=mx;j+=i){
				if(!p[j]){
					p[j]=i;
				}
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		mx=max(mx,a[i]);
	}
	init();
	srand(time(0));
	// 随机化算法，随机选取基准点寻找最优解
	for(int t=1;t<=25;t++){
		int id=rand()%n+1;
		int x=a[id];
		int eq=0; // 与基准点相等的元素数量
		vector<int> vc; // 当前轮次出现的质因子
		for(int i=1;i<=n;i++){
			int d=abs(a[i]-x); // 当前数与基准点的差值
			if(d==0){
				eq++; // 差值为0，属于同余组
				continue;
			}
			int tmp=d;
			while(tmp>1){
				int q=p[tmp]; // 提取质因子
				if(v[q]!=t){
					v[q]=t; // 本轮首次遇到该质因子
					c[q]=1;
					g[q]=d; // 初始化最大公约数
					vc.push_back(q);
				}
				else{
					c[q]++; // 出现次数+1
					g[q]=__gcd(g[q],d); // 更新最大公约数
				}
				while(tmp%q==0){
					tmp/=q; // 除尽该质因子
				}
			}
		}
		// 统计当前轮次的最优解
		for(int q:vc){
			int total=c[q]+eq; // 总覆盖数量
			if(total>ans||(total==ans&&g[q]>idx)){
				ans=total;
				idx=g[q];
			}
		}
	}
	cout<<ans<<" "<<idx;
	return 0;
}
```
:::
