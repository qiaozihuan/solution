## 8pts

用 $O(2^n)$ 的暴力枚举每个数选还是不选，并在选出 $m$ 个数时判断其是否满足条件。

## 35pts

考虑一个 $dp_{i,j,k}$ 表示从 $1$ 到 $i$ 中选出了 $j$ 个数，其异或和为 $k$ 是否可行，再用一个 $pre_{i,j,k}$ 来存方案，时间复杂度 $O(n^3)$。 

## 100pts

记 $p=\lfloor \log{n}\rfloor$。我们先只考虑 $m\ge2^p$ 的情况，有以下构造方式：

先选取 $1$ 到 $2^p-1$ 共 $2^p-1$ 个数，接着在从 $2^p$ 到 $n$ 中选取奇数个数，这样我们就可以得到一个二进制最高位上全部是 $1$ 的数，记作 $r$。可以发现，当 $m$ 为奇数时，我们可以从 $1$ 到 $2^p-1$ 选出一个数并将它删去使 $r$ 满足条件；当 $m$ 为偶数时，我们则可以从 $1$ 到 $2^p-1$ 选出两个数使 $r$ 满足条件。但是，当 $r$ 等于 $2^{p+1}-1$ 时，我们是无法满足条件的，但是，当 $m$ 为偶数时：我们可以选择 $1$ 到 $n-4$ 以满足条件；当 $m$ 为奇数时：我们可以选择 $1$ 到 $2^p-1$ 和 $2^p+2$ 到 $n$ 以满足条件。

同时，我们能发现一个问题：我们构造的方案只能够满足 $m\ge2^p$ 的方案。

所以接下来考虑如何构造 $m<2^p$ 的方案：

1. 当 $p=0$ 或 $1$ 即 $n$ 为 $1,2,3$ 时构造显然。

2. 当 $n>3$ 时，我们假设当 $n$ 为 $1$ 到 $2^{p}-1$ 时都能够被成功构造，则我们可以先选出 $2^{p}-1$ 和 $2^{p}$ 共两个数使他们的异或和为 $2^{p+1}-1$，然后，$2^{p}-1$ 又能被变成 $1$ 到 $2^{p}-2$ 中的 $2$ 到 $2^{p-1}-1$ 个数的异或和，所以，我们一共可以用 $2$ 到 $2^{p-1}$ 个数来构造；此外我们则可以先选出 $1$ 到 $2^{p}-2$ 和 $2^{p}$ 共 $2^{p}-1$ 个数来构造，同时，我们也留下了一个 $2^{p}-1$。当 $n$ 为 $1$ 到 $2^{p}-1$ 都能够被成功构造时，我们总可以选出 $2$ 到 $2^{p-1}-1$ 个数在 $1$ 到 $2^{p}-2$ 以满足它们的异或和等于 $2^{p}-1$，此处，我们就可以删去 $2$ 到 $2^{p-1}-1$ 个数再加上一个数以使得 $m$ 的个数减去 $1$ 到 $2^{p-1}-2$。我们又能发现这时 $m$ 最小为 $(2^{p}-1)-(2^{p-1}-2)=2^{p}-2^{p-1}+1=2^{p-1}+1$。满足条件。

接下来考虑几种无解的情况：

- 当 $n$ 为 $2^p-2$ 且 $m=n-1$ 或 $n-2$ 时无解。

- 其他情况下，当 $n$ 为 $2^p-1$ 且 $m=n$ 时无解。

- 其他情况下，当 $n$ 为奇数且 $m=n$ 或 $m=n-1$ 时无解。

- 其他情况下，当 $n$ 为偶数且 $m=n$ 时无解。

- 其他情况下，当 $n$ 不为 $2^p-1$ 且 $m=1$ 时无解。

时间复杂度 $O(m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t, n, m, pos, flg;
int LOG[1000005];
struct node {
	vector<int> pre;
};
inline node solve(int n, int m) {
    if(m == 0) {
		node t;
		return t;
	}
	if(m == 1) {
		node t; 
		t.pre.push_back((1 << LOG[n] + 1) - 1);
		return t;
	} 
	if(m <= (1 << LOG[n] - 1)) {
		node t = solve((1 << LOG[n]) - 1, m - 1);        
		t.pre.push_back(1 << LOG[n]);
		return t;
	} else {
        if((1 << LOG[n]) - 1 == m) {
            node t;
            for(int i = 1; i <= (1 << LOG[n]) - 2; i++) t.pre.push_back(i);
            t.pre.push_back(1 << LOG[n]);
            return t;
        }
		node t = solve((1 << LOG[n]) - 2, (1 << LOG[n]) - m), t1;
		t1.pre.push_back(1 << LOG[n]);
		t1.pre.push_back((1 << LOG[n]) - 1);
		int j = 0;
        sort(t.pre.begin(), t.pre.end());
        t.pre.push_back(0); 
        for(int i = 1; i <= (1 << LOG[n]) - 2; i++) {
			while(j < t.pre.size() - 1 && t.pre[j] < i) j++;
			if(i == t.pre[j]) continue;
			t1.pre.push_back(i);
		}
		return t1;
	}
}
int main() {
	for(int i = 2; i <= 1000000; i++) {
		LOG[i] = LOG[i >> 1] + 1;
	}
	scanf("%d", &t);
	while(t--) {
        flg = 0;
		scanf("%d %d", &n, &m);
		if((1 << LOG[n] + 1) - 2 == n && (m == n - 1 || m == n - 2)) {
			puts("-1");
			continue;
		}
		if((1 << LOG[n] + 1) - 2 == n && m == n) {
			for(int i = 1; i <= n; i++) {
				printf("%d ", i);
			}
			puts("");
			continue;
		}
		if(n == (1 << LOG[n] + 1) - 1 && m == n - 1) {
			for(int i = 1; i <= m; i++) {
				printf("%d ", i);
			}
			puts("");
			continue;
		}
		if(m == 1) {
			if(n == (1 << LOG[n] + 1) - 1) {
				printf("%d\n", n);
			} else {
				puts("-1");
			}
			continue;
		}
		if(!(n & 1) && m == n) {
			puts("-1");
			continue;
		}
		if((n & 1) && (m == n || m == n - 1)) {
			puts("-1");
			continue;
		}
		if(m < (1 << LOG[n])) {
			node t = solve(n, m);
			for(int i = 0; i < m; i++) {
				printf("%d ", t.pre[i]);
			}
		} else {
			int p = 0, cnt = 0, lim = (1 << LOG[n]) - 1;
			for(int i = 1; i <= lim; i++) {//1 到 lim 都选上 
				p ^= i;
				cnt++;                     
			}
			for(int i = lim + 1; i <= n; i++) {
				if((m & 1) && cnt == m + 1) break;
				if(!(m & 1) && cnt == m + 2) break;
				p ^= i;
				cnt++; 
			}
			int flg = lim - (p & (lim));
			if(flg == 0) {
				if(!(m & 1)) {
					for(int i = 1; i <= n - 4; i++) printf("%d ", i);
					printf("%d", n);
				} else {
					for(int i = 1; i < lim; i++) printf("%d ", i);
					for(int i = lim + 2; i <= n; i++) printf("%d ", i);
				}	
			} else if(m & 1) {
				for(int i = 1; i <= cnt; i++) {
					if(i == flg) continue;
					printf("%d ", i);
				}		
			} else {
				int flg1 = lim, flg2 = abs(flg - flg1);
				for(int i = 1; i <= cnt; i++) {
					if(i == flg1 || i == flg2) continue;
					printf("%d ", i);
				}
			}
		}
		puts("");
	}
	return 0;
}
```
