## 思路

定义状态函数 $f(i)$ 为钦定前 $i$ 个质数在 $P$ 中的方案数，设 $p_i$ 为第 $i$ 个质数。那么答案等于 $\sum\limits_{i}^{}(f(i - 1)-f(i))\cdot p_i$。

对质数分类，设阈值为 $B$。

对于 $p_i \le B$ 的质数，从 $1$ 到 $n$ 加入每个数。维护 $f_i(S)$ 表示考虑完 $[1,i]$，当前 $\{p_i\in P \land p_i \le B\} = S$ 的方案数。记 $cnt$ 为 $\le B$ 的质数数量，那么复杂度为 $O(n2^{cnt})$。这里 $B$ 取到 $50$ 以内都是可以的，注意到 $50 > \sqrt{n}$，那么不妨就让阈值等于 $\sqrt{n}$。

对于 $p_i > B$ 的质数，只有 $O(\frac{n}{B})$ 个整数包含它。因为 $B = \sqrt{n}$，所以对于每个 $x$ 只会包含一个这样的 $p_i$。对每个 $p_i$ 预处理 $g_i(S)$ 表示只考虑包含 $p_i$ 这个质因子的数时，$\{p_i\in P\land p_i \le B\}=S$ 的方案数。

那么 $f(i)$ 就相当于若干 $g$ 的或卷积了。做若干次高维前缀和即可。

时间复杂度 $O(n2^{\pi(\sqrt{n})} + \pi(n)\pi(\sqrt{n})2^{\pi(\sqrt{n})})$。其中 $c(x)$ 为 $[1,x]$ 中质数数量。


## 代码

可能比较丑。

```cpp
const int N = 5e4 + 10, mod = 998244353;
int n;
bool vis[N];
int pri[N], id[N], cnt;
int F[N], S[N];
vector<int> vec[N];
int f[N], g[N], f_[N];
int h[N], G[305][N];

il void add(int &x, int y){ x = (x + y % mod) % mod; }
il void del(int &x, int y){ x = (x - y % mod + mod) % mod; }

il void solve(){ 
	n = rd;
	int res = 0;
	int B = sqrt(n) + 1, c = 0;
	{
		U(i, 2, n * 10){
			if(!vis[i]){
				if(i > n){
					pri[cnt + 1] = i;
					break;
				}
				pri[++ cnt] = i;
				id[i] = cnt;
				c += (i <= B);
			}
			for(re int j = 1; j <= cnt && pri[j] * i <= n * 10; ++ j){
				vis[pri[j] * i] = 1;
				if(i % pri[j] == 0) break;
			}
		}
		U(i, 1, n){
			int x = i;
			for(re int j = 1; pri[j] <= x && pri[j] <= B && j <= cnt; ++ j){
				if(x % pri[j] == 0){
					S[i] += (1 << (j - 1));
					while(x % pri[j] == 0) x /= pri[j];
				}
			}
			if(x > 1) vec[id[x]].push_back(i);
			else vec[0].push_back(i);
		}
	}
	{
		f[0] = 1;
		U(i, 1, n){
			U(s, 0, (1 << c) - 1) g[s] = f[s];
			U(s, 0, (1 << c) - 1) add(f[s | S[i]], g[s]);
		}
		U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
			if((s >> i) & 1) add(f[s - (1 << i)], f[s]);
		}
		U(i, 0, c) F[i] = f[(1 << i) - 1];
	}
	{
		memset(f, 0, sizeof(f));
		f[0] = 1;
		for(auto i: vec[0]){
			U(s, 0, (1 << c) - 1) g[s] = f[s];
			U(s, 0, (1 << c) - 1) add(f[s | S[i]], g[s]);			
		}
		G[cnt + 1][0] = 1;
		D(x, cnt, c + 1){
			U(s, 0, (1 << c) - 1) f_[s] = 0;
			f_[0] = 1;
			for(auto i: vec[x]){
				U(s, 0, (1 << c) - 1) g[s] = f_[s];
				U(s, 0, (1 << c) - 1) add(f_[s | S[i]], g[s]);					
			}
			
			U(s, 0, (1 << c) - 1) G[x][s] = G[x + 1][s];
			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1){
					add(G[x][s], G[x][s - (1 << i)]);
					add(f_[s], f_[s - (1 << i)]);
				}
			}
			U(s, 0, (1 << c) - 1) g[s] = f_[s] * G[x][s] % mod;
			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1) del(g[s], g[s - (1 << i)]);
			}
			U(s, 0, (1 << c) - 1) G[x][s] = g[s];
		}
		U(x, c + 1, cnt){

			U(s, 0, (1 << c) - 1) f_[s] = 0;
			f_[0] = 1;
			for(auto i: vec[x]){
				U(s, 0, (1 << c) - 1) g[s] = f_[s];
				U(s, 0, (1 << c) - 1) add(f_[s | S[i]], g[s]);					
			}
			del(f_[0], 1);

			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1){
					add(f[s], f[s - (1 << i)]);
					add(f_[s], f_[s - (1 << i)]);
				}
			}
			U(s, 0, (1 << c) - 1) g[s] = f[s] * f_[s] % mod;
			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1) del(g[s], g[s - (1 << i)]);
			}
			U(s, 0, (1 << c) - 1) f[s] = g[s];

			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1){
					add(f[s], f[s - (1 << i)]);
					add(G[x + 1][s], G[x + 1][s - (1 << i)]);
				}
			}
			U(s, 0, (1 << c) - 1) h[s] = f[s] * G[x + 1][s] % mod;
			U(i, 0, c - 1) U(s, 0, (1 << c) - 1){
				if((s >> i) & 1) del(h[s], h[s - (1 << i)]);
			}
			F[x] = h[(1 << c) - 1];
			U(s, 0, (1 << c) - 1) f[s] = g[s];
		}
	}
	U(i, 1, cnt + 1) add(res, pri[i] * (F[i - 1] - F[i] + mod) % mod);
	cout << res << "\n";
	return ;
}
```
