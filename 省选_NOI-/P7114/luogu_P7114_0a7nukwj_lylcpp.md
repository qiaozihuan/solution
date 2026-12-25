## 思路

我们先对每一个字符串进行哈希，接着处理每个字符串从前往后和从后往前出现奇数次字符的个数。

其中：$a$ 是从前往后，$b$ 是从后往前。

```cpp
a[0] = 0;
for (int i = 1; i <= n; i++) {
    cnt[s[i]]++;
  	if (cnt[s[i]] & 1) a[i] = a[i-1] + 1;
  	else a[i] = a[i-1] - 1;
} 
b[n+1] = 0;
memset(cnt, 0, sizeof(cnt));
for (int i = n; i >= 1; i--) {
    cnt[s[i]]++;
    if (cnt[s[i]] & 1) b[i] = b[i+1] + 1;
    else b[i] = b[i+1] - 1;
}
``````

接下来枚举 $AB$ 的长度，然后统计 $S$ 的前 $|AB|$ 位，看看当前这个位数有多少符合条件的字符串个数。

## 代码

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>

using namespace std;

#define ull unsigned long long
const int N = (1 << 20) + 9, B = 131;
int T, n, a[N], b[N], cnt[128];
long long ans = 0;
ull e[N] = {1}, h[N];
string s;

void solve() {
	cin >> s; n = s.size(); s = " " + s; ans = 0;
	for (int i = 1; i <= n; i++) h[i] = h[i-1] * B + s[i]; 
	memset(cnt, 0, sizeof(cnt));
	a[0] = 0;
	for (int i = 1; i <= n; i++) {
		cnt[s[i]]++;
		if (cnt[s[i]] & 1) a[i] = a[i-1] + 1;
		else a[i] = a[i-1] - 1;
	} 
	b[n+1] = 0;
	memset(cnt, 0, sizeof(cnt));
	for (int i = n; i >= 1; i--) {
		cnt[s[i]]++;
		if (cnt[s[i]] & 1) b[i] = b[i+1] + 1;
		else b[i] = b[i+1] - 1;
	}
	int w[128] = {};
	for (int i = 2; i <= n; i++) { // i = |AB|
		for (int j = a[i-1]; j <= 26; j++) w[j]++;
		int j = i;
		while (j < n && h[j] - h[j - i] * e[i] == h[i]) {
			ans += w[b[j + 1]];
			j += i;
		} 
	}
	printf("%lld\n", ans);
}

int main() {
	for (int i = 1; i <= (1 << 20); i++) 
		e[i] = e[i-1] * B;
	scanf("%d", &T);
	while (T--) solve();
	return 0;
}
``````
