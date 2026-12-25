:::info[题意]
给定 $q$ 个字符串 $s_i$，求有多少个长度为 $n$ 的字符串 $t$ 满足 $\forall1\le l\le r\le n,i\in[1,q],t_{l\sim r}\ne s_i$。

$1\le n\le 10^9,\sum|s_i|,q\le 100$，字符集为小写字母。
:::

多模式串匹配计数问题考虑 AC 自动机上 DP。设 $f_{i,u}$ 表示目前 $|t|=i$，并且在自动机的点 $u$ 上。可以得到普通转移方程：

$$
f_{i+1,to_{u,c}}=\sum f_{i,u}
$$

在指向空点的时候下一个状态设为 $0$（因为没有任何状态可以匹配，因此直接可以重新匹配）。

另外，以任意非法串为后缀的点是不能选的，处理方法也很简单，可以跳失配链。根据失配数组的定义，它记录的是某个点能够对应的最长后缀所对应的点，那么若 $fail_u$ 是非法状态，那么 $u$ 也一定是非法的。对于非法点，有：

$$
f_{i,u}=0
$$

设 $S=\sum|s_i|$，那么这样就有了时间复杂度 $O(nS)$ 的做法。

考虑使用矩阵优化，由于 $to_{u,c}$ 和非法点是不变的，那么对应的转移方式也是不变的，于是可以使用矩阵记录转移点，然后矩阵快速幂即可。具体的，矩阵的 $(i,j)$ 位对应的值为 $to_{i,k}=j$ 的数量，若 $i,j$ 有其一是非法状态则为 $0$。

时间复杂度 $O(S^3\log n)$。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105 , mod = 1e9 + 7;

int n , l , nod , a[N] , tr[N][26] , fail[N];
bool S[N];
void ins (string s)
{
	int p = 0;
	for (char c : s)
	{
		if (!tr[p][c - 'a']) tr[p][c - 'a'] = ++ nod;
		p = tr[p][c - 'a'];
	}
	S[p] = 1;
}
bool vis[N];
void dfs (int u)
{
	if (vis[u]) return ;
	vis[u] = 1;
	dfs (fail[u]);
	S[u] = S[u] || S[fail[u]];
}
void build ()
{
	queue <int> q;
	for (int i = 0;i < 26;i ++) if (tr[0][i])
		fail[tr[0][i]] = 0 , q.push (tr[0][i]);
	while (!q.empty ())
	{
		int u = q.front ();
		q.pop ();
		for (int i = 0;i < 26;i ++)
		{
			if (tr[u][i]) fail[tr[u][i]] = tr[fail[u]][i] , q.push (tr[u][i]);
			else tr[u][i] = tr[fail[u]][i];
		}
	}
	for (int i = 1;i <= nod;i ++) dfs (i);
}
struct Mat
{
	int mat[N][N] , sz;
	void init (int l)
	{
		sz = l;
		memset (mat , 0 , sizeof mat);
	}
	void init1 (int l)
	{
		init (l);
		for (int i = 0;i < l;i ++) mat[i][i] = 1;
	}
	Mat operator * (const Mat &A) const
	{
		Mat ans;
		ans.init (sz);
		for (int i = 0;i < sz;i ++)
			for (int j = 0;j < sz;j ++)
				for (int k = 0;k < sz;k ++)
					ans.mat[i][k] = (mat[i][j] * A.mat[j][k] + ans.mat[i][k]) % mod;
		return ans;
	}
	Mat operator ^ (int x) const
	{
		Mat ans;
		ans.init1 (sz);
		Mat A = *this;
		while (x)
		{
			if (x & 1) ans = ans * A;
			x >>= 1;
			A = A * A;
		}
		return ans;
	}
} A;
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> l >> n;
	for (int i = 1;i <= n;i ++)
	{
		int x;
		cin >> x;
		string s;
		cin >> s;
		ins (s);
	}
	build ();
	A.init (nod + 1);
	for (int i = 0;i <= nod;i ++) if (!S[i])
	{
		int cnt = 0;
		for (int j = 0;j < 26;j ++) if (!S[tr[i][j]])
			A.mat[i][tr[i][j]] ++;
	}
	A = A ^ l;
	int ans = 0;
	for (int i = 0;i <= nod;i ++) ans = (ans + A.mat[0][i]) % mod;
	cout << ans;
	return 0;
}
```
:::
