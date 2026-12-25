## 题目大意
有 $n$ 个物品，初始价值为 $a_i$，每过一秒每个物品的价值会变化 $b_i$。第 $i$ 个物品只能在 $0 \sim i-1$ 秒取，且第 $i$ 个物品必须在第 $i+1$ 个物品前取。你要选择一个数字 $k$，在合法的时间内必须取完 $1\sim k$ 的全部物品（$k$ 可以为 $0$）。还有一些限制，你在第 $i$ 秒前取的物品必须恰好为前 $p_i$ 个物品（若 $p_i$ 为 `-1` 则无限制）。请最大化你取的物品价值。

数据范围：
- $1 \le n \le 10^6$。
- $-10^9 \le a_i,b_i \le 10^9$。
- 数据保证有解。

## 分析
我们不难发现一件事情：每个物品可以被取得时间是一段区间 $[t_{min},t_{max}]$，并且从前到后扫一遍时这两个值是单调不降的，可以 $O(n)$ 预处理。

考虑从前往后依次将物品加入，同时保持每一步都是最优解。

如果新加入的物品的 $b_i \ge 0$，那么直接取到 $t_{max}$，由于上一步保证了前 $i-1$ 个物品时最优的，新加入的也是最优的，所以总体必然是最优的。

如果加入的新物品 $b_i < 0$，那么先将其取到物品 $i-1$ 的位置，然后将其合并为一个物品，如果依然满足 $b < 0$，就继续执行此操作，直到到达 $t_{min}$ 或者 $b >= 0$ 为止。可以证明这一定是最优的。

由于每次合并物品总数便会减 $1$，所以总合并次数一定是 $O(n)$ 的。

## AC 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1000010;
int n,p[N];
ll a[N],b[N];
int t_min[N],t_max[N];
struct node{int l;ll b;int pos;}stk[N];
int l,r;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i = 1;i <= n;i++) cin>>a[i]>>b[i];
	for(int i = 1;i <= n;i++) cin>>p[i];
	int num = 0,lst = 0,kmin = 0;
	for(int i = 1;i <= n;i++){
		int now = max(i,p[i]);
		kmin = max(kmin,p[i]);
		for(int j = num+1;j <= now;j++){
			t_min[j] = lst;
			t_max[j] = i-1;
		}
		if(p[i]!=-1){
			lst = i;
		}
		if(num<now) num = now;
	}
	
	ll ans = 0,res = 0;
	l = 1;
	for(int k = 1;k <= n;k++){
		while(l<=r&&stk[l].pos<=t_min[k]) l++;
		res += a[k];
		if(b[k]>=0){
			stk[++r] = {t_min[k],b[k],t_max[k]};
			res += b[k]*t_max[k];
		}
		else{
			stk[r+1] = {t_min[k],b[k],max(t_min[k],stk[r].pos)};
			r++;
			res += stk[r].pos*stk[r].b;
			while(l<r){
				stk[r-1].b += stk[r].b;
				stk[r-1].l = max(stk[r-1].l,stk[r].l);
				r--;//合并
				if(stk[r].b<0){
					res -= stk[r].b*stk[r].pos;
					stk[r].pos = max(stk[r].l,stk[r-1].pos);
					res += stk[r].b*stk[r].pos;
				}
				else break;
			}
		}
		if(k==kmin) ans = res;
		if(k>kmin) ans = max(ans,res);
	}
	cout<<ans;
}
```
