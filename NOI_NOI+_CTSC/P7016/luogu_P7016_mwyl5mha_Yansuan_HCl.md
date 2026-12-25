题目以 $p(n)=\sum a_iF_i^k$ 的形式给出 $p$，这是特征根方程的形式，$F_{1..k}$ 为数列 $p$ 的特征根。考虑根据递推式列出特征根方程的形式，特征根为该方程的根。于是 $\prod (X-F_i)$ 表示了这一方程，展开后将最高次项移项后可以还原出递推式的系数，从而可以递推。

```cpp
const int N = 4005;
int n; ll P; ll x[N];

struct Poly { vector<ll> v; };
Poly operator * (Poly l, Poly r) {
	Poly t; t.v.resize(l.v.size() + r.v.size());
	U (i, 0, l.v.size() - 1) U (j, 0, r.v.size() - 1)
		(t.v[i + j] += l.v[i] * r.v[j]) %= P;
	return t;
}

int main() {
	int T; rd(T);
	while (T--) {
		rd(n, P);
		x[1] = 1, x[2] = 2;
		U (i, 3, n)
			x[i] = (x[i - 1] + x[i - 2]) % P;
		Poly p; p.v.push_back(1);
		U (i, 1, n) {
			Poly q; q.v.push_back(P - x[i]); q.v.push_back(1);
			p = p * q;
		}
		ll g = 0;
		U (i, 1, n) {
			ll a; rd(a);
			(g += (P - p.v[i - 1]) * a) %= P;
		}
		cout << g << endl;
	}
}
```
