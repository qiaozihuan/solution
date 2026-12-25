## [题目传送门](https://www.luogu.com.cn/problem/P3763)

## 题意

> 给定两个字符串 $S_0$ 和 $S$，求在 $S_0$ 中有多少个与 $S$ 等长的子串，可以通过修改不超过三个字符变为 $S$。

ps：注意有多组数据。

## 分析：

 - 可以马上想到暴力枚举 $S_0$ 的子串并判断其是否符合条件。其中题目规定每个子串的长度都是 $\lvert S \rvert$，枚举子串的时间为 $\mathcal{O}(n)$。

 - 接下来是重点：如何判断一个 $S_0$ 的子串是否能通过修改不超过三个字符变为 $S$。我们先设当前 $S_0$ 的子串为 $x$，其实修改的那三个字符将 $x$ 截成了四段，这四段都与 $S$ 对应的位置相同，如下是一个例子：

$$
S : \texttt{aaabbbccc}
$$

$$
\;x : \texttt{aa\textcolor{red}{e}bb\textcolor{red}{e}c\textcolor{red}{e}c}
$$

如果去掉不同的字符：

$$
S : \texttt{aa bb c c}
$$

$$
\;x : \texttt{aa bb c c}
$$

拿上面的例子，发现可以对 $S$ 和 $x$ 求**最长公共前缀的长度** $z$，并从头开始删除 $z + 1$ 个位置，即跳过最长公共前缀这一段相同的字符和后面那一个不同的字符，这样重复三次。最后再判断一下末尾的第四段是否相等，一共四个相同段和三个不同的位置。其中求最长公共前缀可以用哈希 + 二分达到 $\mathcal{O}(\log len)$ 的时间复杂度，总时间复杂度为：$\mathcal{O}(\lvert S_0 \rvert \log \lvert S \rvert)$。具体实现看代码。

## 代码：

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;

const int N = 1e5 + 5, base = 13331;
int ans, lens, lens0;
string s0, s;
ull pw[N], hs_s0[N], hs_s[N];

ull get_hs(ull hs[], int l, int r)
{
	return hs[r] - hs[l - 1] * pw[r - l + 1];
}

int get(int s0_s, int s_s, int len)
// 求 [s0 从 s0_s 开始 len个字符] 和 [s 从 s_s 开始 len个字符] 的最长公共前缀 
{
	int lt = -1, rt = len + 1;
	while(lt + 1 < rt)
	{
		int mid = (lt + rt) / 2;
		if(get_hs(hs_s0, s0_s, s0_s + mid - 1) == get_hs(hs_s, s_s, s_s + mid - 1))
			lt = mid;
		else
			rt = mid;
	}
	return lt;
}

bool check(int st)
{
	int len = 0;
	// 当前已经匹配的长度，已经匹配的部分可以不用管了
	for(int i = 1; i <= 3; i++)
	{
		int z = get(st + len, len + 1, lens - (len + 1) + 1);
		// 后面还没匹配部分的最长公共前缀 
		len += z; // 跳过 后面还没匹配部分的最长公共前缀
		if(len == lens) return true; // 匹配完了 
		len++; // 跳过最长公共前缀后面那个字符 
	}
	if(len == lens) return true;
	int z = get(st + len, len + 1, lens - (len + 1) + 1); // 第四段 
	return len + z == lens;
}

void solve()
{
	ans = 0;
	cin >> s0 >> s;
	s0 = "#" + s0;
	s = "#" + s;
	lens0 = s0.size() - 1, lens = s.size() - 1;
	// 预处理 Hash 
	pw[0] = 1;
	for(int i = 1; i <= lens0; i++)
		hs_s0[i] = hs_s0[i - 1] * base + s0[i];
	for(int i = 1; i <= lens; i++)
	{
		hs_s[i] = hs_s[i - 1] * base + s[i];
		pw[i] = pw[i - 1] * base;
	}
	for(int i = 1; i + lens - 1 <= lens0; i++)
	{
		if(check(i))
			ans++;
	}
	cout << ans << "\n";
}

int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T;
	cin >> T;
	while(T--) solve();
	return 0;
}
```
