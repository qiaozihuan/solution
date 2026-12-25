考察部分分 $q=0$，此时只需要给每个点找个后继即可，可以让 $u\to v$ 需要满足 $a_u[2,3n]=a_v[1,3n-1]$，进一步地，显然我们并不需要 $3n$ 的信息。因为总共只有 $n$ 个点，只需要长度为 $\ge n$ 的信息便可以判断后继关系，满足 $a_u[2,n+1]=a_v[1,n]$ 即可，直接字符串哈希可以做到 $O(n^2)$。

对于一般情况，我们先对有信息的点做上述过程，最后会剩下一些没给信息的点和一些确定不了出度的点。我们把后者塞进一个队列里面。每次取出队首，判断它能否接在一个已知点前面，如果可以那么确定完了，否则需要新建一个点，我们从没给信息的点里面拿一个出来作为后继，可以求出它的 $a$ 数组，然后需要确定它的出度，于是我们把它塞进队列里面。直到队列为空。最后可能还剩下一些没给信息，直接作为孤立点自环处理即可。然后做完了。问题变成已知 $a$ 数组前 $3n-1$ 个位置，求出最后一位，但其实不需要求出，因为只关心开头 $n$ 个，所以拿个指针往后偏移一位就好了。时间复杂度 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 2e3 + 10;
const ull MOD = 1e9 + 123;
const ull BASE = 113;
int n, nxt[N]; 
char S[N][N * 3], ch[N]; ull hsh[N][N * 3], pw[N], _hsh[N]; 
ull* pt[N]; char* spt[N];

ull get(ull* hsh, int l, int r) { 
    return (hsh[r] + MOD - hsh[l - 1] * pw[r - l + 1] % MOD) % MOD; 
}

bool emp[N]; stack<int> stk;

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n;
	pw[0] = 1; for (int i = 1; i <= n * 3; i ++) pw[i] = pw[i - 1] * BASE % MOD;
	for (int i = 1; i <= n; i ++) {
		cin >> (S[i] + 1); 
		if (S[i][1] == '?') { emp[i] = true; stk.push(i); continue; }
		ch[i] = S[i][1];
		for (int j = 1; j <= n * 3; j ++) 
            hsh[i][j] = (hsh[i][j - 1] * BASE + S[i][j] - 'a' + 1) % MOD;
		_hsh[i] = hsh[i][n]; pt[i] = hsh[i]; spt[i] = S[i];
	}
	for (int i = 1; i <= n; i ++) if (!emp[i]) {
		ull tar = get(pt[i], 2, n + 1);
		for (int j = 1; j <= n; j ++) 
			if (!emp[i] && !emp[j] && tar == _hsh[j]) { nxt[i] = j; break; }
	}
	queue<int> q;
	for (int i = 1; i <= n; i ++) if (!emp[i] && !nxt[i]) q.push(i);
	while (!q.empty()) {
		int u = q.front(); q.pop(); ull tar = get(pt[u], 2, n + 1);
		for (int v = 1; v <= n; v ++) if (!emp[v] && tar == _hsh[v]) { nxt[u] = v; break; }
		if (nxt[u]) continue;
		int v = stk.top(); stk.pop();
		pt[v] = pt[u] + 1; spt[v] = spt[u] + 1;
		nxt[u] = v; emp[v] = false; _hsh[v] = get(pt[v], 1, n); ch[v] = spt[v][1];
		q.push(v);
	}
	while (!stk.empty()) {
		int u = stk.top(); ch[u] = 'a'; nxt[u] = u; stk.pop();
	}
	cout << (ch + 1) << "\n";
	for (int i = 1; i <= n; i ++) cout << nxt[i] << " \n"[i == n];
	return 0;
}
```
