考虑对于每一个 $n$，设 $s_i$ 表示在 $i$ 级窗口的最大学的体积值。

根据题意：

$$s_{i} = \max \limits_{j 整除 i} s_j + \lfloor \frac{n}{j} \rfloor - \lfloor \frac{i}{j} \rfloor + 1$$

首先第一个性质：若 $j$ 整除 $i$，则必然有 $s_i \ge s_j$。

接着，考虑若 $s_j$ 将它的值转移给 $s_k$ 且 $i$ 是 $j$ 的因子，显然此时不需要将 $s_i$ 转移给 $s_k$。

所以对于每一个 $s_i$，他的最优化转移一定是 $i$ 除以他的某个质因子。

考虑观察 $n = 10$ 的情况：

其中 $s_2, s_3, s_5, s_7$ 的最优化转移为 $s_1$，$s_4, s_6, s_{10}$ 的最优化转移为 $s_2$，$s_8$ 的最优化转移为 $s_4$，$s_9$ 的最优化转移为 $s_3$。

令 $p_i$ 表示将 $i$ 质因数分解后，最大的质数。

此时通过观察和推理得到，$s_i$ 的最优化转移一定是 $s_{\frac{i}{p_i}}$。

考虑预处理答案。

对于每次加入元素 $n$，那么只有当编号为 $n$ 的因子的窗口进行操作才会和只有 $n - 1$ 个元素时的状态不同。

那么若让 $i$ 连向 $\frac{i}{p_i}$ 连一条边，此时加入元素 $n$ 的操作可以看作是给编号为 $n$ 的因子的子树全体加一，为了方便处理，新加入的元素我们直接暴力算 $s_n$，这样并不影响时间复杂度。

接着由于枚举因子不好实现，考虑枚举倍数，那么相当于固定住了要进行加一操作的子树，而相应的因为树高只有 $O(\log_n)$ 级别，所以在枚举倍数时可以暴力算出当前有多少个点在要进行加一操作的子树内，然后统计答案。

注意这样算出来的结果相当于是对答案数组做了一个差分，记得最后还得对这个答案数组前缀和。

时间复杂度：$O(n \log_{2} n \times \log_{2} n)$。

空间复杂度：$O(n)$。

由于常数较小并且树高跑不满，所以可以通过此题。

代码入下：

```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 2e6 + 5;

int T, n, id, p[N], siz[N];
long long ans[N];

long long get(int x, int n){
	if(x == 1) return 1;
	return get(p[x], n) + n / p[x] - x / p[x] + 1;
}

void init(int n){
	p[1] = 0;
	for(int i = 2; i <= n; i++){
		if(!p[i]){
			p[i] = i;
			for(int j = (i << 1); j <= n; j += i) p[j] = max(p[j], i);
		}
	}
	for(int i = 2; i <= n; i++){
		p[i] = i / p[i];
	}
  for(int i = 1; i <= n; i++){
    int sum = 1;
		for(int j = (i << 1); j <= n; j += i){
      if(sum > 1) ans[j] += sum - 1;
      for(int k = j; k; k = p[k]){
        if(k == i) sum++;
      }
		}
	}
	siz[1] = 1;
	for(int i = 2; i <= n; i++){
    ans[i] += ans[i - 1];
		ans[i] += get(i, i);
	}
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	init(N - 5);
	cout << p[8] << '\n';
	cin >> T;
	while(T--){
		cin >> n;
		cout << ans[n] + 1 << '\n';
	}
	return 0;
}

```
