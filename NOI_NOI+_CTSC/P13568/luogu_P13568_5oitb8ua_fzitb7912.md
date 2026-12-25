## 分析

记 $\omega(x)$ 为 $x$ 的质因子集合。

$\varphi(\prod\limits_{i\in S}^{}a_i) = \prod\limits_{i\in S}^{}a_i\cdot \prod\limits_{x\in \bigcup\limits_{i\in S}^{}\omega(a_i)}^{}\frac{x-1}{x}$。

把质数分成两类，一类是小于等于 $\lfloor\sqrt{3000}\rfloor$ 的，一类是大于 $\lfloor\sqrt{3000}\rfloor$ 的。那么一个数 $a_i$ 最多包含一个第二类质因子。

维护 $f_i(s)$ 表示考虑完包含前 $i$ 小的第二类质因子的数，$\bigcup\limits_{i\in S}^{}\omega(a_i)$ 中第一类质数集合为 $s$ 时，$\prod\limits_{i\in S}^{}a_i \cdot \prod\limits_{x\in \bigcup\limits_{i\in S}^{}\omega(a_i) \land x > \lfloor\sqrt{3000}\rfloor}^{}\frac{x-1}{x}$ 之和。特别的，$i=0$ 表示不含有第二类质因子的数。

这样先对包含第 $i$ 小的第二类质因子的数维护一下 $g_i(s)$，定义同 $f$。在 $s\ne \emptyset$ 的时候额外给 $g_i(s)$ 乘一个 $\frac{x_i-1}{x_i}$。那么 $f_i(s) = \sum\limits_{a\cup b = s}^{}f_{i-1}(a)\cdot g_i(b)$。高维前缀和即可。

最后答案为 $\sum\limits_{s}^{}(\prod\limits_{x\in s}^{}\frac{x-1}{x})\cdot f(s)$。时间复杂度 $O(cs2^s)$。其中 $c$ 为 $[\lfloor\sqrt{3000}\rfloor + 1, 3000]$ 中质数数量，$s$ 为 $[1,\lfloor\sqrt{3000}\rfloor]$ 中质数数量。有 $c = 414,s = 16$。

当然直接一个一个数加进去，额外维护个 $0/1$ 表示是否加入了至少一个包含第 $i$ 小的第二类质因子的数，这样复杂度是 $O(n2^s + s2^s)$ 的。



## 代码

```cpp
const int N = 3005, mod = 998244353;
int n, a[N];
vector<pii> vec[N];
int f[1 << 16], g[1 << 16][2];
int typ[N], id[N], bel[N], cnt;
int inv[N];

il void add(int &x, int y){ x = (x + y) % mod; }
il bool chk(int x){
	if(x == 1) return false;
	UU(i, 2, x) if(x % i == 0) return false;
	return true;
}

il void solve(){
	{
		U(i, 1, N - 1) if(chk(i)){
			if(i <= 54){
				bel[cnt] = i;
				id[i] = cnt;
				++ cnt;
			}
			else typ[i] = 2;
		}
		UU(i, 1, N) inv[i] = qmi(i, mod - 2, mod);
	}
	n = rd;
	U(i, 1, n){
		a[i] = rd;
		int s = 0, x = 0, v = a[i];
		for(re int j = 2; j <= 54; ++ j){
			if(a[i] % j == 0){
				while(a[i] % j == 0) a[i] /= j;
				s |= (1 << id[j]);
			}
		}
		if(a[i] > 1) x = a[i];
		vec[x].emplace_back(s, v);
	}
	f[0] = 1;
	UU(i, 0, N){
		if(vec[i].empty()) continue;
		UU(s, 0, (1 << cnt)){
			g[s][0] = f[s];
			g[s][1] = 0;
		}
		for(auto [x, v]: vec[i]) D(s, (1 << cnt) - 1, 0){
			add(g[s | x][1], g[s][1] * v);
			add(g[s | x][1], g[s][0] * v);
		}
		UU(s, 0, (1 << cnt)){
			f[s] = g[s][0];
			if(!i) add(f[s], g[s][1]);
			else add(f[s], g[s][1] * (i - 1) % mod * inv[i] % mod);
		}
	}
	int res = 0;
	UU(s, 0, (1 << cnt)){
		int prd = 1;
		UU(i, 0, cnt) if((s >> i) & 1){
			prd = prd * (bel[i] - 1) % mod * inv[bel[i]] % mod;
		}
		add(res, prd * f[s]);
	}
	cout << res << "\n";
	return ;
}
```
