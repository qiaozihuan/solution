## 分析

感觉这个题很久以前做过类似的，但是我不知道题是啥。

最段路相关图计数尝试按距离分层。具体地，维护 $S_i$ 表示和 $1$ 最短距离为 $i$ 的点集。那么对于 $S_i$ 中所有点，需要满足对于 $S_i$ 中每个点 $u$：

1. 对于所有 $v \in S_j (0 \le j < i-1)$，不存在 $v \to u$ 的边。
2. 存在 $v \to u$ 的边，使得 $v \in S_{i-1}$。

因为我们在意的只有 $\bigcup\limits_{j=0}^{i-2} S_{j}$ 和 $S_{i-1}$，所以尝试对这俩状压。枚举 $s = \bigcup\limits_{j=0}^{i-2} S_{j},t = S_{i-1}$。定义 $f_{s,t}$ 为 $\bigcup\limits_{j=0}^{i-2} S_{j}=s, S_{i-1}=t$ 的方案数。定义 $g_{u}$ 表示如果 $u \in S_i$，可能保留边的概率。然后 $f_{s\cup t,c} \gets f_{s,t}\times \prod\limits_{u\in c}^{} g_u$。最后答案为 $\sum f_{U/s,s}$。

这样时间复杂度是 $O(n4^n)$ 的，因为每个点要么在 $s$，要么在 $t$，要么在 $c$，要么都不在。

## 代码

```cpp
const int N = 13, mod = 998244353;
int n, k;
int f[1 << N][1 << N], f_[1 << N][1 << N];
int st[N][N];
int fc[1 << N][N];
int g[N], Inv[1 << N];
int pq[1 << N];
int id[N], id2[1 << N], bel[1 << N];

il void solve(){
	n = rd, k = rd;
	U(i, 1, n * (n - 1)){
		int x = rd, y = rd, p = rd, q = rd;
		st[x][y] = 1 - p * qmi(q, mod - 2, mod) % mod + mod;
	}
	UU(s, 0, (1 << n)) U(i, 1, n){
		fc[s][i] = 1;
		U(x, 1, n) if((s >> (x - 1)) & 1){
			fc[s][i] = fc[s][i] * st[x][i] % mod;
		}
	}
	int res = 0;
	f[0][(1 << 0)] = 1;
	UU(s, 0, (1 << n)) res = (res + f[((1 << n) - 1) ^ s][s]) % mod;
	U(tim, 1, k){
		UU(s, 0, (1 << n)){
			int lm1 = (((1 << n) - 1) ^ s);
			for(re int t = lm1; ~t; t = ((t - 1) & lm1)){
				f_[s][t] = f[s][t];
				f[s][t] = 0;
				if(t == 0) break;
			}
		}
		UU(s, 0, (1 << n)){
			int lm1 = (((1 << n) - 1) ^ s);
			for(re int t = lm1; t; t = ((t - 1) & lm1)) if(f_[s][t]){
				int len = 0;
				U(i, 1, n) if(!((s >> (i - 1)) & 1)) if(!((t >> (i - 1)) & 1)){
					id[++ len] = i;
					id2[(1 << (len - 1))] = i;
				}
				U(i, 1, n){
					g[i] = fc[s][i] * (1 - fc[t][i] + mod) % mod;
				}	
				int lm2 = (((1 << n) - 1) ^ s ^ t);
				pq[0] = 1;
				bel[0] = 0;
				UU(ii, 1, (1 << len)) {
					int Min = (ii & (-ii));
					bel[ii] = bel[ii - Min] + (1 << (id2[Min] - 1));
					pq[bel[ii]] = pq[bel[ii - Min]] * g[id2[Min]] % mod;
				}
				for(re int c = lm2; c; c = ((c - 1) & lm2)){
					int Min = (c & (-c));
					f[s + t][c] = (f[s + t][c] + f_[s][t] * pq[c] % mod) % mod;
					if(c == 0) break;
				}
				if(t == 0) break;
			}
		}
		UU(s, 1, (1 << n)) res = (res + f[((1 << n) - 1) ^ s][s]) % mod;
	}
	cout << res << "\n";
	return ;
}
```
