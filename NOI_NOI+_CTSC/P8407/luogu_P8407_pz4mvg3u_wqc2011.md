[传送门](https://www.luogu.com.cn/problem/P8407)
### 背景
这一个星期不是打比赛就是讲题，整天面对着题海，每天很累但充实，还是决定坚持写一写题解。

附言：题解可能过长，见谅！
### Subtask 0
考虑暴力 $2^n$ 枚举每个选 $a$ 还是选 $b$，再暴力检查，时间复杂度 $O(2^n \times n)$，期望得分：9 分。

这里详细讲一下如何判断一个括号序列合不合法，知道的可以省略。

我们知道，一个括号序列如果合法，即它的左右括号都可以两两配对，总结来说就两点：
1. 左右括号数量相等；
2. 对于每个 $i$，在前 $1$ 至 $i$ 的所有括号中，左括号的个数一定大于等于右括号的个数。

于是我们令左括号等于 $1$，右括号等于 $-1$，再对整个序列做一个前缀和 $sum$，满足 $sum_n = 0$ 且所有的 $sum_i$ 均大于等于 $0$，这样整个序列就是合法的。
### Subtask 1
这里可以贪心地选，因为我们知道如何判断合法序列，所以左括号肯定越左越好，右括号肯定越右越好，所以：
1. 如果 $ch_{l_i}$ 和 $ch_{r_i}$ 都是左括号，我们就选 $l_i$；
2. 如果 $ch_{l_i}$ 和 $ch_{r_i}$ 都是右括号，我们就选 $r_i$。

期望得分：9 分。
### Subtask 2，3
注意到我们可以分两类讨论：
1. $ch_{l_i} = ch_{r_i}$ 这里其实和 Subtask 1 的做法一样；
2. $ch_{l_i} \ne ch_{r_i}$ 你会发现：若我们先选右括号，再改为左括号，会使得 $sum_{l_i}$ 至 $sum_n$ 都加上 $1$，$sum_{r_i}$ 至 $sum_n$ 也都加上 $1$。

这等价于我们在做一个反悔贪心，即我们可以先全部选右括号，当当前的 $sum_i < 0$ 时，我们考虑反悔几个前面的操作，它们满足 $l_x \le i$，并且右端点越靠前越好，因为它越靠前产生的贡献越大。

那若何判不合法的情况呢？注意到当无论怎么反悔都无法使得 $sum_i \ge 0$ 时，或 $sum_{len} \ne 0$ 时输出 $-1$ 即可。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 100010;
const int inf = 1e9;
const int hs = 131;// 鎴?1331
//unsigned long long 
//cout << fixed << setprecision(3)
//cout << setw(5) << 
//continue
char ch[maxn * 2];
int a[maxn], b[maxn], n, sum[maxn * 2], ans[maxn];
struct S{
	int l, r, id;
}c[maxn];
struct S1{
	int id, w;
	bool operator < (const S1 & a) const{
		return w > a.w;
	}
};
priority_queue<S1> q;
bool cmp(S a, S b){
	return a.l < b.l;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin >> t;
    while(t--){
    	cin >> n;
    	for(int i = 1;i <= n * 2;i++) cin >> ch[i];
    	int cnt = 0;
    	for(int i = 1;i <= n;i++){
    		cin >> a[i] >> b[i];
    		if(ch[a[i]] == ch[b[i]]){
    			if(ch[a[i]] == '(') sum[a[i]]++, ans[i] = 0;
    			else sum[b[i]]--, ans[i] = 1;
    		}else{
    			c[++cnt].l = a[i];
    			c[cnt].r = b[i];
    			c[cnt].id = i;
    			if(ch[a[i]] == ')') sum[a[i]]--, ans[i] = 0;
    			else sum[b[i]]--, ans[i] = 1;
    		}
    	}
    	sort(c + 1, c + 1 + cnt, cmp);
		int st = 1, p = 0;
    	for(int i = 1;i <= n * 2;i++){
    		sum[i] += sum[i - 1];
    		// cout << i << ' ' << sum[i] << endl;
    		while(st <= cnt && c[st].l <= i) q.push({st, c[st].r}), st++;
			while(!q.empty() && sum[i] < 0){
				int y = q.top().id;
				q.pop();
				sum[i]++, sum[c[y].r]++;
				if(c[y].r < i) sum[i]++;
				ans[c[y].id] = !ans[c[y].id];
				// st++;
			}
			if(sum[i] < 0) p = 1;
    	}
    	while(!q.empty()) q.pop();
    	if(p || sum[n * 2] > 0) cout << -1;
    	else for(int i = 1;i <= n;i++) cout << ans[i] << ' ';
    	for(int i = 1;i <= n;i++) ans[i] = 0;
    	for(int i = 1;i <= n * 2;i++) sum[i] = 0;
    	cout << "\n";
    }
    return 0;
}
```
感谢阅读！
