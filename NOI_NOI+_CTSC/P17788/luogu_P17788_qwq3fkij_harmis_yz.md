## 小故事

主播出了两道题，一道和 CF2255F 编辑距离等于 $1$，一道和 CF2267G 重了。怎么办呢。

## 分析

不知道多项式有没有被卡掉。

> 对于一个正整数 $v$，将表示成 $a_{1\sim c}$，有 $v = \sum\limits_{i=1}^{c}2^{a_i}$。

这样 $v \text{ AND } x = v$ 等价于 $\forall i\in [1,c],2^{a_i}\text{ AND } x = 2^{a_i}$。

把 $\prod\limits_{i=0}^{|A|}(A_i + A_{(i+1)\bmod |A|})$ 拆开，变成对每一对 $(i,(i+1)\bmod |A|)$，选择 $A_i$ 或 $A_{(i+1)\bmod |A|}$ 再选其某个二进制位后乘积之和。

对原问题 DP。

定义状态函数 $f_{s,i,j,1/0,1/0,1/0}$ 为当前总和为 $s$，最后一个数的下标 $pos$ 对 $k$ 取模的值为 $i$，最后一个数表示成 $\sum\limits_{i=1}^{c}2^{a_i}$ 后 $a_c = j$，$(pos-1,pos)$ 这一对是否选择了数，$(pos,pos+1)$ 这一对是否选择了数，$(|A|-1,0)$ 这一对是否选择了数的价值和。定义函数 $w(a,b,c)=1+ (c-1)[b>a]$。

分情况转移：

1. 最后一个数再加上 $2^j$。首先要满足 $2^j \text{ AND } x_{i} = 2^{j}$。有：$f_{s,i,j,a,b,c}\gets f_{s-2^j,i,j',a',b',c}w(a',a,2^j)w(b',b,2^j)[j' <j]$。
2. 新开一个数。首先要满足 $2^j \text{ AND } x_{i} = 2^{j}$。有：$f_{s,i,j,a,b,c}\gets f_{s-2^j,(i-1)\bmod k,j',1,a',c}w(a',a,2^j)w(0,b,2^j)$。

特别的，对于第一个数，可以用来初始化。枚举 $A_0 = v$，记 $h(v,a,b)=w(0,a,v)w(0,b,v)$。再对于第二个数的第一项，枚举这个 $j$，那么：$f_{v + 2^j,1,j,a,b,c}\gets h(v,c,a')w(a',a,2^j)w(0,b,2^j)$。

对于答案，当 $|A|\ge 2$ 时为 $\sum\limits_{}^{}f_{n,i,j,1,a,b}[a+b=1]$；当 $|A|=1$ 时简单计算即可。

前缀和优化可以做到 $O(nk\log n)$。

## 代码

卡了下常可能。

```cpp
namespace Fast_Mod{
	ll m, p;
	inline void init(ll pp) { m = ((__int128)1 << 64) / pp; p = pp; }
	inline ll R(ll x){
		ll a = x - ((__int128(x) * m) >> 64) * p;
		return (a >= p ? a - p : a);
	}
}
using namespace Fast_Mod;

const uint N = 5e4 + 2, M = 10, K = 16, mod = 1e9 + 7;
uint n, k, a[M];
uint f[N][M][K][8];

il uint w(uint a, uint b, uint c){
	if(c == 1) return 1;
	return (b > a) ? c : 1;
}
il uint h(uint v, uint a, uint b){
	uint w1 = (a == 0) ? 1 : v;
	uint w2 = (b == 0) ? 1 : v;
	return R(w1 * w2);
}

il void solve(){
	n = rd, k = rd;
	UU(i, 0, k) a[i] = rd;
	uint i0 = 1 % k;
	U(s, 0, n) memset(f[s], 0, k * K * 8 * sizeof(uint));
	U(v, 1, n){
		if((v & a[0]) != v) continue;
		UU(j, 0, K){
			uint P = 1 << j;
			uint to = v + P;
			if(to > n) continue;
			if(!((a[i0] >> j) & 1)) continue;
			U(c, 0, 1){
				uint base_c = c ? v : 1;
				uint idx00 = c;
				uint idx01 = 2 + c;
				uint idx10 = 4 + c;
				uint idx11 = 6 + c;

				f[to][i0][j][idx00] = R(1ull * f[to][i0][j][idx00] + base_c);
				f[to][i0][j][idx01] = R(1ull * f[to][i0][j][idx01] + base_c * P);
				ll val_a1 = R(base_c * (1ull * P + v));
				f[to][i0][j][idx10] = R(1ull * f[to][i0][j][idx10] + val_a1);
				f[to][i0][j][idx11] = R(1ull * f[to][i0][j][idx11] + val_a1 * P);
			}
		}
	}
	U(s, 1, n){
		UU(i, 0, k){
			uint i_ = (i - 1 + k) % k;
			UU(j, 0, K){
				uint P = 1 << j;
				uint base = s - P;
				if (s < P || !((a[i] >> j) & 1)) continue;

				uint *prev = (j >= 1) ? f[base][i][j - 1] : nullptr;
				uint *prevK = f[base][i_][K - 1];
				uint *cur = f[s][i][j];

				U(c, 0, 1){
					ll v00, v01, v10, v11;
					if(j >= 1){
						ll p00 = prev[0 | 0 | c];
						ll p01 = prev[0 | 2 | c];
						ll p10 = prev[4 | 0 | c];
						ll p11 = prev[4 | 2 | c];

						v00 = p00;
						v01 = R(p00 * P + p01);
						v10 = R(p00 * P + p10);
						v11 = R(R(p00 * P) * P + p01 * P + p10 * P + p11);
					}
                    else v00 = v01 = v10 = v11 = 0;

					ll pk0 = prevK[4 | (0 << 1) | c];
					ll pk1 = prevK[4 | (1 << 1) | c];

					ll w00 = pk0;
					ll w01 = R(pk0 * P);
					ll w10 = R(pk0 * P + pk1);
					ll w11 = R(R(pk0 * P + pk1) * P);

					cur[0 | 0 | c] = R(cur[0 | 0 | c] + v00 + w00);
					cur[0 | 2 | c] = R(cur[0 | 2 | c] + v01 + w01);
					cur[4 | 0 | c] = R(cur[4 | 0 | c] + v10 + w10);
					cur[4 | 2 | c] = R(cur[4 | 2 | c] + v11 + w11);
				}
			}
			UU(j, 1, K) UU(idx, 0, 8){
				f[s][i][j][idx] = R(1ull * f[s][i][j][idx] + f[s][i][j - 1][idx]);
			}
		}
	}
	uint res = 0;
	UU(i, 0, k){
		res = R(res + f[n][i][K - 1][5]);
		res = R(res + f[n][i][K - 1][6]);
	}
	if((n & a[0]) == n){
		res = R(1ull * res + 2 * n);
	}
	printf("%d\n", res);
}
```
