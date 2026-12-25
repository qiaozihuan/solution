相当于要找到同时满足 $\sum\limits_{i=1}^{n}(b_1^{n-i}\bmod p_1)a_i=0$ 和 $\sum\limits_{i=1}^{n}(b_2^{n-i}\bmod p_2)a_i=0$ 的序列 $a$。使用 CRT，问题转化为求解 $\sum\limits_{i=1}^{n}(b'_{n-i}\bmod p_1p_2)a_i=0$，其中 $b'_i\equiv b_1^i\pmod{p_1}$，$b'_i\equiv b_2^i\pmod{p_2}$，用 Hash Killer Extra 的做法即可。

但让 $p_1=p_2$ 且 $b_1\not=b_2$ 不就炸了吗。

换一种方式，先求出 $(b_1,p_1)$ 的一组碰撞 $s_1,s_2$，设其长度为 $l$，则以字符集为 $\{s_1,s_2\}$，求出 $(b_2^l\bmod p_2,p_2)$ 的一组碰撞即可。

这样长度为平方级别的，然后就爆炸了。

细究其原因，是因为之前的构造方法只用到了 $\{\texttt{a},\texttt{b},\texttt{c}\}$ 这三个字母，如果能把字符集扩得更大就好了。

其实可以直接随机 $\mathcal O(\sqrt p)$ 个字符串，根据生日悖论，这样有冲突的概率很大。当然不需要真的随机 $\mathcal O(\sqrt p)$ 个，随机一个长度为 $\mathcal O(n+\sqrt p)$ 的字符串，把每个长度为 $n$ 的子串拿出来即可。

第一次随机，字符集大小为 $26$，长度开到 $16$ 就够了，而第二次大小为 $2$，长度需要开得更大，开到 $256$ 就行。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 3e5 + 5, l1 = 16, l2 = 256;
int b1, p1, b2, p2, pw[N], h[N], B = 1, H[2];
char str[N], s[2][20], S[260];
unordered_map<int, int> mp;
int Hash(int l, int r, int p) { return (h[r] - (ll)h[l - 1] * pw[r - l + 1] % p + p) % p; }
bool chk(int x, int y, int l) {
	bool flg = 0;
	for (int i = 0; i < l; i++) if (s[x - i] != s[y - i]) { flg = 1; break; }
	return flg;
}
void hack1() {
	for (int i = 1; i < N; i++) str[i] = 'a' + rand() % 26;
	pw[0] = 1;
	for (int i = 1; i < N; i++) pw[i] = (ll)pw[i - 1] * b1 % p1, h[i] = ((ll)h[i - 1] * b1 + str[i] - 'a' + 1) % p1;
	for (int i = l1; i < N; i++) {
		int h = Hash(i - l1 + 1, i, p1), x = mp[h];
		if (!x) mp[h] = i;
		else if (chk(x, i, l1)) {
			for (int j = 1; j <= l1; j++) s[0][j] = str[x - l1 + j], s[1][j] = str[i - l1 + j];
			return;
		}
	}
}
void hack2() {
	for (int i = 1; i <= l1; i++) B = (ll)B * b2 % p2, H[0] = ((ll)H[0] * b2 + s[0][i] - 'a' + 1) % p2, H[1] = ((ll)H[1] * b2 + s[1][i] - 'a' + 1) % p2;
	for (int i = 1; i < N; i++) str[i] = rand() & 1;
	pw[0] = 1;
	for (int i = 1; i < N; i++) pw[i] = (ll)pw[i - 1] * B % p2, h[i] = ((ll)h[i - 1] * B + H[str[i]]) % p2;
	mp.clear();
	for (int i = l2; i < N; i++) {
		int h = Hash(i - l2 + 1, i, p2), x = mp[h];
		if (!x) mp[h] = i;
		else if (chk(x, i, l2)) {
			for (int j = x - l2 + 1; j <= x; j++) printf("%s", s[str[j]] + 1);
			puts("");
			for (int j = i - l2 + 1; j <= i; j++) printf("%s", s[str[j]] + 1);
			return;
		}
	}
}
int main() {
	srand(time(0));
	scanf("%d%d%d%d", &b1, &p1, &b2, &p2);
	hack1(), hack2();
}
```
