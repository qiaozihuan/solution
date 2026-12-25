# problem
给定目标串 $t$ 和长度 $n$，求出所有长为 $n$ 的串 $s$ 中最高的得分。$s$ 的得分定义为 $s$ 的每个后缀与 $t$ 的最长公共前缀的长度之和。
# solution
设 $f_{i,j}$ 表示已经遍历完完子弹字符串的前 $i$ 个字符且子弹字符串与目标字符串的最长公共前后缀的长度为 $j$ 的答案。\
设目前呢我们得到的最长公共前后缀为 $s'$ ，则易发现如果我们往字符串后面添一个字符，此时答案的相较于添加之前，增加了 $border(s?)+1$ 。其中，$s?$ 就是在 $s$ 后面接上一个字符。
> 证明 $ans = ans' + border(s?)+1$\
> ∵ $s′$ 是由 $s$ 往后延一个新的字符产生\
> ∴ 新增加一个自己本身串的答案与 $border(s')$ 的答案\
> ∴ 得证
>
我们可以像上面这样一直 $border$ 下去，那么
$$w_i = w_{border_i} + 1$$
然后，我们记 $t$ 数组表示原本长度为 $i$ ，后缀是 $s$ 的前缀，填了第 $j$ 个字母后最长的这种后缀最长能够有多长。显然可以用一个 kmp 状物解决。\
最后就是如何状态转移的问题了。很显然，我们可以有
$$max(f_{i,j}+w_{t_{j,k}})→f_{i + 1,t_{j,k}}$$
# code
```#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2005;
string s;
int n,m;
int pi[N],v[N];
void KMP(string s) {
	v[1] = 1;
	for(int i = 2;i <= m;i ++) {
		int j = pi[i - 1];
		while(j && s[i] != s[j+1]) j = pi[j];
		if(s[i] == s[j+1]) pi[i] = j + 1;
		v[i] = v[pi[i]] + 1;
	}
	return;
}
int t[N][30],f[N][N];
signed main(){
	cin >> s;
	scanf("%lld",&n);
	m = s.size();
	s = ' ' + s;
	KMP(s);
	for(int i = 0;i <= m;i ++) {
		for(int j = 0;j < 26;j ++) {
			int k = i;
			while(k && s[k + 1] != (j + 'a')) k = pi[k];
			if(s[k + 1] != (j + 'a')) t[i][j] = 0;
			else t[i][j] = k + 1;
		}
	}
	memset(f,0xcf,sizeof f);
	f[0][0] = 0;
	for(int i = 0;i < n;i ++) {
		for(int j = 0;j <= min(i,m);j ++) {
			for(int k = 0;k < 26;k ++) {
				f[i + 1][t[j][k]] = max(f[i + 1][t[j][k]],f[i][j] + v[t[j][k]]);
			}
		}
	}
	int ans = 0;
	for(int i = 0;i <= n;i ++) ans = max(ans,f[n][i]);
	printf("%lld\n",ans);
	return 0;
}
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2005;
string s;
int n,m;
int pi[N],v[N];
void KMP(string s) {
	v[1] = 1;
	for(int i = 2;i <= m;i ++) {
		int j = pi[i - 1];
		while(j && s[i] != s[j+1]) j = pi[j];
		if(s[i] == s[j+1]) pi[i] = j + 1;
		v[i] = v[pi[i]] + 1;
	}
	return;
}
int t[N][30],f[N][N];
signed main(){
	cin >> s;
	scanf("%lld",&n);
	m = s.size();
	s = ' ' + s;
	KMP(s);
	for(int i = 0;i <= m;i ++) {
		for(int j = 0;j < 26;j ++) {
			int k = i;
			while(k && s[k + 1] != (j + 'a')) k = pi[k];
			if(s[k + 1] != (j + 'a')) t[i][j] = 0;
			else t[i][j] = k + 1;
		}
	}
	memset(f,0xcf,sizeof f);
	f[0][0] = 0;
	for(int i = 0;i < n;i ++) {
		for(int j = 0;j <= min(i,m);j ++) {
			for(int k = 0;k < 26;k ++) {
				f[i + 1][t[j][k]] = max(f[i + 1][t[j][k]],f[i][j] + v[t[j][k]]);
			}
		}
	}
	int ans = 0;
	for(int i = 0;i <= n;i ++) ans = max(ans,f[n][i]);
	printf("%lld\n",ans);
	return 0;
}
```
