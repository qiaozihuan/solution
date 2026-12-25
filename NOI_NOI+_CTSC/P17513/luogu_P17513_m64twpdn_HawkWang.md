看到题目一眼 AC 自动机，看到数据范围一眼矩阵加速。

先建自动机，然后把在 fail 树上祖先有禁止串的地方全部标记不合法，然后在合法位置上直接动态规划。

容易发现，对于任意字符的转移，可以写成矩阵形式，而限定字符的转移次数很少，于是可以预处理出转移矩阵的 $2$ 的整数幂次幂，对于中间的任意字符部分直接矩阵加速即可，然后限定的暴力模拟即可。令 $\sum s_i = S$，复杂度 $O(SK+S^3\log L + S^2K\log L)$。

```cpp
const int N = 101, K = 64, mod = 998244353;
int n, L, k, col[N], ans[N];
string s;
void add(int& a, const int& b){
	a += (a + b >= mod ? b - mod : b);
}
template <int N, int M>
struct Matrix{
  int dat[N][M];
  inline Matrix (const int& state = 0){
    memset(dat, 0, sizeof(dat));
    if (state)for (int i = 0; i < N; i ++) dat[i][i] = 1;
  }
  template <int K>
  inline Matrix operator * (const Matrix<M, K>& b)const {
    Matrix <N, K> ret;
    for (int i = 0; i < N; i ++)
      for (int k = 0; k < M; k ++)
        for (int j = 0; j < K; j ++)
          ret.dat[i][j] = (ret.dat[i][j] + 1ll * dat[i][k] * b.dat[k][j]) % mod;
    return ret;
  }
  inline Matrix operator + (const Matrix<N, M>& b)const {
    Matrix <N, M> ret;
    for (int i = 0; i < N; i ++)
      for (int j = 0; j < M; j ++)
        (ret.dat[i][j] = (dat[i][j] + b.dat[i][j])) >= mod ? ret.dat[i][j] -= mod : 0;
    return ret;
  }
  inline Matrix operator ^ (int p) const{
    Matrix <N, M> ret(1), a = *this;
    while (p){
      if (p & 1) ret = ret * a;
      a = a * a, p >>= 1;
    }
    return ret;
  }
};
Matrix <N, N> base[70];
struct AC{
	int son[N][26], fail[N], vis[N], C = 1;
	vector <int> efail[N];
	void insert(const string& s, int id = 1){
		int p = 0;
		for (auto c : s){
			c -= 'a';
			if (!son[p][(int)c]) son[p][(int)c] = C ++;
			p = son[p][(int)c]; 
		}
		vis[p] = 1;
	}
	void col(int p){
		vis[p] = 1;
		for (auto to : efail[p]) if (!vis[to]) col(to);
	}
	void build(){
		queue <int> q;
		for (int i = 0; i < 26; i ++) if (son[0][i]) q.push(son[0][i]), efail[0].pb(son[0][i]);
		while (!q.empty()){
			int p = q.front(); q.pop();
			for (int i = 0; i < 26; i ++)
				if (son[p][i])
					fail[son[p][i]] = son[fail[p]][i], 
					q.push(son[p][i]), 
					efail[fail[son[p][i]]].pb(son[p][i]);
				else son[p][i] = son[fail[p]][i];
		}
		for (int i = 0; i < C; i ++) if (vis[i]) col(i);
	}
  void solve(){
    for (int i = 0; i < C; i ++) if (!vis[i])
      for (int j = 0; j < 26; j ++) if (!vis[son[i][j]])
        add(base[0].dat[i][son[i][j]], 1);
  }
}ac;
Matrix <1, N> a;
void solve(){
  cin >> L >> k >> n;
  vector <pair <int, int>> vec;
  while (k --){
    int p; string s; cin >> p >> s;
    vec.pb(p, s[0] - 'a');
  }
  sort(vec.begin(), vec.end());
  vec.pb(L + 1, 114);
  for (int i = 1; i <= n; i ++) cin >> s, ac.insert(s);
  ac.build();
  ac.solve();
  for (int k = 1; k < K; k ++) base[k] = base[k - 1] * base[k - 1];
  a.dat[0][0] = 1;
  for (uint i = vec.size() - 1; i; i --) vec[i].first = vec[i].first - vec[i - 1].first - 1;
  vec[0].first --;
  int ans = 0;
  for (auto [d, c] : vec){
    // cerr << d << ' ' << c << endl;
    for (int k = 0; k < K; k ++) if (d & (1ull << k)) a = a * base[k];
    if (c == 114){
      for (int i = 0; i < ac.C; i ++) add(ans, a.dat[0][i]);
      break;
    }
    Matrix <1, N> b;
    for (int i = 0; i < ac.C; i ++) if (!ac.vis[i] && !ac.vis[ac.son[i][c]]) add(b.dat[0][ac.son[i][c]], a.dat[0][i]);
    a = b;
  }
  cout << ans << '\n';
}
```
