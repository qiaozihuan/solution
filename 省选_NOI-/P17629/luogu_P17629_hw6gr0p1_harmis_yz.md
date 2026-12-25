来做 P14203。

## 分析

做了两个题属于是。

#### $T  = 1$

不妨设选择异或的下标构成集合为 $S$，其余下标构成集合为 $T$。

对每个二进制位分类讨论：

1. $s_i = 0$。当 $[l,r]$ 中所有数二进制第 $i$ 位均为 $1$ 时贡献 $2^i$；否则贡献 $0$。
2. $s_i = 1$。当 $S$ 中对应数二进制第 $i$ 位均为 $0$ 且 $T$ 中对应数二进制第 $i$ 位均为 $1$ 时贡献 $2^i$；否则贡献 $0$。

据此，一个简单的贪心是将区间 $[l,r]$ 中满足在 $\text{highbit}(s)$ 这一位是 $0$ 的数划分进 $S$，其余划分进 $T$。因为将 $S$ 中任意一个下标加入 $T$ 或将 $T$ 中任意一个下标加入 $S$ 都会失去 $2^{\text{highbit}(s)}$ 的贡献。

从高到低枚举每一位，对每个询问维护 $S,T$ 即可。判断当前是否 $S$ 中对应数二进制第 $i$ 位均为 $0$ 就是一个判定集合相等的问题，哈希即可。

时间复杂度 $O(n\log V)$，空间复杂度 $O(n)$。



#### $T=2$

还是这么讨论：

1. $s_i = 0$。当 $[l,r]$ 中所有数二进制第 $i$ 位均为 $0$ 时贡献 $0$；否则贡献 $2^{i}$。
2. $s_i = 1$。当 $S$ 中对应数二进制第 $i$ 位均为 $1$ 且 $T$ 中对应数二进制第 $i$ 位均为 $0$ 时贡献 $0$；否则贡献 $2^i$。

不难发现，跟 $s$ 有关且可能对贡献产生影响的 $(S,T)$ 只有 $O(\log V)$ 对，因为每个二进制位只会有一对 $(S,T)$ 满足 $s_i=1$ 且贡献 $0$ 的情况。

而 $S$ 有 $2^{r-l+1}$ 个，所以当 $2^{r-l+1}>\log V$ 时一定存在至少一个集合 $S$ 满足所有 $s_i=1$ 的二进制为均贡献 $2^i$。此时答案等于 $a_l \text{ or } a_{l+1}\text{ or }a_{l+2}\text{ or }\dots \text{ or } a_r \text{ or } s$。

否则 $2^{r-l+1}\le \log V$。枚举所有 $S$ 取最大值即可。

时间复杂度 $O(n\log V\log\log V)$，空间复杂度 $O(n)$。

## 代码

```cpp
const int N = 5e5 + 10;
int n, q;
int a[N];
int Hs[N];
int sum[2][N];
struct node{
	int l, r, s;
	bool flg;
	int ans;
	int hs0, hs1;
	int id;
} Q[N];
int delta[1 << 7];

il void solve1(){
	n = rd, q = rd;
	U(i, 1, n) a[i] = rd, Hs[i] = rnd() % (1000000007);
	U(i, 1, n) Hs[i] ^= Hs[i - 1];
	U(i, 1, q) Q[i] = {rd, rd, rd, 0, 0, 0, 0, i};
	D(x, 31, 0){
		U(i, 1, n){
			sum[0][i] = sum[0][i - 1];
			sum[1][i] = sum[1][i - 1];
			if((a[i] >> x) & 1) sum[1][i] ^= (Hs[i] ^ Hs[i - 1]);
			else sum[0][i] ^= (Hs[i] ^ Hs[i - 1]);
		}
		U(i, 1, q){
			if((Q[i].s >> x) & 1){
				if(!Q[i].flg){
					Q[i].flg =  1;
					int Hs0 = (sum[0][Q[i].r] ^ sum[0][Q[i].l - 1]);
					int Hs1 = (sum[1][Q[i].r] ^ sum[1][Q[i].l - 1]);
					Q[i].hs0 = Hs0;
					Q[i].hs1 = Hs1;
					Q[i].ans += (1ll << x);
				}
				else{
					int Hs0 = (sum[0][Q[i].r] ^ sum[0][Q[i].l - 1]);
					int Hs1 = (sum[1][Q[i].r] ^ sum[1][Q[i].l - 1]);
					if(Hs0 == Q[i].hs0 && Hs1 == Q[i].hs1) Q[i].ans += (1ll << x);					
				}
			}
			else{
				int Hs1 = (Hs[Q[i].r] ^ Hs[Q[i].l - 1]);
				int Hs2 = (sum[1][Q[i].r] ^ sum[1][Q[i].l - 1]);
				if(Hs1 == Hs2) Q[i].ans += (1ll << x);
			}
		}
	}
	unsigned long long ans = 0;
	U(i, 1, q){
		ans += 1ull * i * Q[i].ans;
	}
	cout << ans << "\n";
	return ;
}
il void solve2(){
	n = rd, q = rd;
	U(i, 1, n) a[i] = rd, Hs[i] = rnd() % (1000000007);
	U(i, 1, n) Hs[i] ^= Hs[i - 1];
	unsigned long long ans = 0;
	int len = 0;
	U(i, 1, q){
		int l = rd, r = rd, s = rd;
		if(r - l + 1 >= 6) Q[++ len] = {l, r, s, 0, 0, 0, 0, i};
		else{
			int Max = 0;
			int len = r - l + 1;
			UU(S, 0, (1 << len)){
				int Or = 0;
				U(p, l, r){
					if((S >> (p - l)) & 1) Or |= (a[p] ^ s);
					else Or |= a[p];
				}
				Max = max(Max, Or);
			}
			ans += 1ull * i * Max;
		}
	}
	D(x, 31, 0){
		U(i, 1, n){
			sum[0][i] = sum[0][i - 1];
			sum[1][i] = sum[1][i - 1];
			if((a[i] >> x) & 1) sum[1][i] ++;
			else sum[0][i] ++;
		}
		U(i, 1, len){
			if((Q[i].s >> x) & 1){
				Q[i].ans += (1ll << x);
			}
			else{
				if(sum[1][Q[i].r] - sum[1][Q[i].l - 1]){
					Q[i].ans += (1ll << x);
				}
			}
		}
	}
	U(i, 1, len){
		ans += 1ull * Q[i].id * Q[i].ans;
	}
	cout << ans << "\n";
	return ;
}
```
