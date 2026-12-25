##### 贪心 + 后缀数组上的二分

#### 题目大意：

给定两个字符串：$s$，$t$，问每次从 $s$ 中截下来一字串然后将所有截下来的子串拼接起来得到 $t$，最少要截几段。

#### 思路：

我是一个还没学后缀自动机的蒟蒻，但我刷到了这道题，所以提供一种用后缀数组上的二分实现的贪心做法。

首先，贪心地想，我们从 $t$ 的前面开始截，在最优情况下，一次截下来的子串需要尽可能长。这很好理解，剩下一段不截一定比全截不优。

那么我们不停截，每次截的长度越长越好，那就转化为了这么一个问题（以下下标均从 $1$ 开始）：

已处理好了前 $i$ 项，这时要求出满足是 $s$ 子串的 $t$ 从 $i + 1$ 开始的后缀的最长前缀。

而我们可以在有序的后缀数组里二分，求出第一个字典序大于等于 $t$ 从 $i + 1$ 开始的后缀的 $s$ 前缀。

由于解释时间复杂度需要结合代码，所以我先展示代码。

#### Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define repb(i, a, b) for(int i = (a); i >= (b); --i)
#define double long double

typedef long long ll;
const int MN = 5e4 + 5;

int N, M;
string s1, s2;
char c;
string s;
int n;

int sa[MN], nsa[MN], rk[MN << 1], nrk[MN << 1];
int cnt[MN];
int p = 0;
void build_sa(){
	memset(cnt, 0, 151 * sizeof(int));
	memset(rk, 0, (n + n + 1) * sizeof(int));
	memset(nrk, 0, (n + n + 1) * sizeof(int));
	rep(i, 1, n) sa[i] = i, rk[i] = s[i];
	rep(i, 1, n) cnt[rk[i]] ++;
	rep(i, 1, 150) cnt[i] += cnt[i - 1];
	repb(i, n, 1) sa[cnt[rk[i]]--] = i;
	p = 0;
	rep(i, 2, n){
		if(rk[sa[i]] == rk[sa[i - 1]]) nrk[sa[i]] = p;
		else nrk[sa[i]] = ++p;
	}
	memcpy(rk, nrk, (n + n + 1) * sizeof(int));
	for(int w = 1; w < n; w <<= 1){
		memset(cnt, 0, (p + 1) * sizeof(int));
		rep(i, 1, n) cnt[rk[sa[i] + w]]++;
		rep(i, 1, p) cnt[i] += cnt[i - 1];
		repb(i, n, 1) nsa[cnt[rk[sa[i] + w]]--] = sa[i];
		memcpy(sa, nsa, (n + 1) * sizeof(int));
		memset(cnt, 0, (p + 1) * sizeof(int));
		rep(i, 1, n) cnt[rk[sa[i]]]++;
		rep(i, 1, p) cnt[i] += cnt[i - 1];
		repb(i, n, 1) nsa[cnt[rk[sa[i]]]--] = sa[i];
		memcpy(sa, nsa, (n + 1) * sizeof(int));
		p = 0;
		rep(i, 2, n){
			if(rk[sa[i]] == rk[sa[i - 1]] && rk[sa[i] + w] == rk[sa[i - 1] + w]) nrk[sa[i]] = p;
			else nrk[sa[i]] = ++p;
		}
		memcpy(rk, nrk, (n + n + 1) * sizeof(int));
		if(p == n) break;
	}
}

void FD(string t){
	n = t.size();
	s = ' ' + t;
	build_sa();
}
bool cmp(int i, int j){
	while(i < N && j < M && s1[i] == s2[j]){
		i ++, j ++;
	}
	if(j == M) return 0;
	if(i == N) return 1;
	return s1[i] < s2[j];
}

int lcp(int i, int j){
	int k = 0;
	while(i < N && j < M && s1[i] == s2[j]){
		i ++, j ++;
		k ++;
	}
	return k;
}

int main(){
	
	cin >> N >> M;
	while(s1.size() < N){
		c = getchar();
		if(c >= 'A' && c <= 'Z') s1 += c;
	}
	while(s2.size() < M){
		c = getchar();
		if(c >= 'A' && c <= 'Z') s2 += c;
	}
	
	FD(s1);//建立后缀数组 
	
	int i = 0;
	int ans = 0;
	while(i < M){
		++ans;
		int l = 1, r = N, pos = N + 1;//二分 
		while(l <= r){
			int mid = l + r >> 1;
			if(cmp(sa[mid] - 1, i)){
				l = mid + 1;
			}
			else{
				r = mid - 1;
				pos = mid;
			}
		}
		int mx = 0;
		if(pos <= N) mx = max(mx, lcp(sa[pos] - 1, i));
		if(pos > 1) mx = max(mx, lcp(sa[pos - 1] - 1, i));
		i += mx;//拼接 
	}
	
	cout << ans << '\n';
	
	return 0;
}
```

空间复杂度显然 $O(N)$。

时间复杂度较为复杂：假设截 $ans$ 次，第 $i$ 次截取长度为 $L_i$，那么比较和求最长公共前缀的时间都不会超过 $O(L_i)$，由于 $\sum_{i = 1}^{ans} L_i = M$，所以截取的总时间复杂度不超过 $O(M \log N)$，算上求后缀数组，总时间复杂度 $O((N + M) \log N)$。
