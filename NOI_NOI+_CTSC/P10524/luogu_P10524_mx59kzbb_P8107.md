## XJTUPC2024 - 循环移位

三种运算做法本质相同，考虑异或的做法。

预处理 $f_{i,j}$ 表示若循环移位后 $x_i$ 移动到 $x_0$ 的位置时，$x$ 数组每一项的二进制第 $j$ 位与下标二进制第 $j$ 位进行异或后的和。

观察到只有 $i\in[0,2^{j+1})$ 是有用的，因为 $f_{i,j}=f_{i\bmod 2^{j+1},j}$。

考虑递推 $f_{i-1,j}\to f_{i,j}$。可以观察到每 $2^j$ 位会改变一个，其他位置的值不会变（类似于 $\texttt{00001111}\to \texttt{10000111}$，只变了两位）。所以我们每次找到这样的若干位暴力修改即可。

求好 $f$ 数组后就可以暴力枚举 $x_0$ 的位置然后对于每个位置 $O(n)$ 求解了。

复杂度 $\sum_{j=0}^n2^{j+1}\dfrac{2^n}{2^j}=O(n2^n)$。

```cpp
//P10524
#include <bits/stdc++.h>
using namespace std; typedef long long ll;
void solve();int main(){ solve(); return 0; }

const int N = (1 << 20) + 10;
int n, m, a[N];
ll sum[N][20];

int clc(int p, int q, int k, int op){
	p += m;
	if(op == 0){
		return ((p>>k)&1) ^ ((q>>k)&1);
	} else if(op == 1){
		return ((p>>k)&1) & ((q>>k)&1);
	} else {
		return ((p>>k)&1) | ((q>>k)&1);
	}
}
ll calc(int op){
	memset(sum, 0, sizeof(sum));
	for(int j = 0; j < n; ++ j){
		for(int i = 0; i < m; ++ i){
			sum[0][j] += clc(i, a[i], j, op);
		}
		for(int i = 1; i < (1 << j + 1); ++ i){
			sum[i][j] = sum[i-1][j];
			for(int k = (i-1) % (1<<j); k < m; k += (1 << j)){
				sum[i][j] -= clc(k-i+1, a[k], j, op);
				sum[i][j] += clc(k-i, a[k], j, op);
			}
		}
	}
	ll ans = 0;
	for(int i = 0; i < m; ++ i){
		ll now = 0;
		for(int j = 0; j < n; ++ j){
			now += sum[i%(1<<j+1)][j] * (1 << j);
		}
		ans = max(ans, now);
	}
	return ans;
	
}

void solve(){
	scanf("%d", &n);
	m = 1 << n;
	for(int i = 0; i < m; ++ i){
		scanf("%d", &a[i]);
	}
	printf("%lld %lld %lld\n", calc(0), calc(1), calc(2));
}

```
