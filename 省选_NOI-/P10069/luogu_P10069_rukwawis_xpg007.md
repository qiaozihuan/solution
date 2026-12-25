## 题目概括：

[P10069 [CCO 2023] Flip it and Stick it](https://www.luogu.com.cn/problem/P10069)

给定两个 $01$ 串 $S$ 和 $T$，每次操作可以从 $S$ 中任选一串连续的字串并进行反转，输出最少需要多少次操作可以使 $T$ 不存在于 $S$ 中。

## 思路分析：

1. 考虑到 $|T|\le 3$，所以我们选择分类讨论。

2. 考虑 $|T|=1$ 时，若初始状态下 $S$ 包含 $T$ 那么无论如何反转都不能消除 $T$ 因为反转只会改变顺序而不会改变字符，因此输出 $-1$，否则输出 $0$，即开始时没有 $T$。

3. 考虑 $|T|=2$ 时，显然注意到分为 $T1=T2$ 和 $T1\ne T2$ 两种情况。

   - 对于 $T1=T2$ 显然只包含 $00$ 和 $11$ 两种串，那么如何卡掉它们呢？显然我们可以构造出类似 $01010101$ 这种串来卡，以 $00$ 举例主要是通过 $1$ 来分割 $0$，考虑无解的情况就是 $1$ 所能分割的 $0$ 数量小于 $0$ 的数量，因此为 $cnt1 + 1 < cnt0$ 其中 $cnt0$ 与 $cnt1$ 分别为 $0$ 与 $1$ 出现的次数，考虑对于每个 $00$ 都可以使用一次反转使其与 $1$ 交换从而破坏掉，所以最终若有解，那么操作次数一定是 $T$ 在 $S$ 中出现的次数。

   - 对于 $T1\ne T2$ 显然只包括 $01$ 和 $10$ 两个串，对于这两个串我们考虑构造类似 $0000011111$ 这种串来卡，每次反转都能销毁一个 $T$ 那么显然答案为 $T$ 在 $S$ 中出现的次数而且一定有解。

4. 考虑 $|T|=3$ 时，分类成两位相邻的相同或者两位不邻的相同和全部相同这三种情况。

   - 考虑两位相邻相同，包含情况 $001$，$011$，$110$，$100$，类似的，我们也通过构造 $0000011111$ 这种串来卡它们，思路类比 $01$ 和 $10$ 的方法，所以他们的解也是 $T$ 在 $S$ 中出现的次数而且一定有解。

   - 考虑两位不邻相同，包含情况 $101$ 和 $010$，注意到直接反转并不能破坏他们的结构，所以我们要配对销毁，以 $101$ 举例，比如这里有个串 $101...101$，我们可以通过反转加粗部分来破坏他们的结构，如此 $10$**1...10**$1$，而如果最后剩下了孤立的 $101$ 则可以反转后两位来破坏。因此解为 $T$ 在 $S$ 中出现的次数除以二向上取整。

   - 考虑都相同，包含情况 $000$ 和 $111$，以 $000$ 举例，我们类比 $00$ 和 $11$ 的解决方法很自然想到用 $1$ 来分割 $0$，如果 $1$ 能分割的数量小于 $0$ 的数量就无解，具体的，若 $2\cdot cnt1 + 2 < cnt0$ 则无解，否则我们考虑这个串中有多少个连续的 $0$ 段，每个 $0$ 段的长度是多少，通过观察我们可以发现每次反转都可以从一个 $0$ 段匀一些 $0$ 到另一个 $0$ 段，考虑到使操作最优，我们肯定先要向长度为 $0$ 的 $0$ 段（我们将 $11$ 中间，$1...$ 前面，$...1$ 后面，视作是如上的段）中塞，这里不要漏掉开头和结尾的段。

具体实现流程：

1. 由于大量用到 $T$ 在 $S$ 中出现次数和 $0$，$1$ 出现的次数，所以我单独分装了这两个函数。
```cpp
int find(){
	int cnt = 0;
	for (int i = 1; i <= n - m + 1; i++)
		if (" " + s.substr(i, m) == t)
			cnt++;
	return cnt;
}
pair<int, int> got_01(){
	int c0 = 0, c1 = 0;
	for (int i = 1; i <= n; i++)
		if (s[i] == '0')
			c0++;
		else
			c1++;
	return make_pair(c0, c1);
}
```
2. 输入处理，转换成 $1$ 至 $size$ 的下标方便计算。
```cpp
cin >> s >> t;
n = s.size();
m = t.size();
s = " " + s;
t = " " + t;
```
3. $|T|=1$ 的情况。
```cpp
if (m == 1){
	if (find() > 0)
		cout << -1;
	else
		cout << 0;
} 
```

4. $|T|=2$ 的两种情况。
```cpp
 else if (m == 2){
		if (t == " 11"){
			if (got_01().first + 1 < got_01().second)
				cout << -1;
			else
				cout << find();
		} else if (t == " 00"){
			if (got_01().second + 1 < got_01().first)
				cout << -1;
			else
				cout << find();
		} else
			cout << find();
	} 
```
5. $|T|=3$ 的前两种简单情况。
```cpp
 else {
		if (t == " 011" || t == " 001" || t == " 100" || t == " 110")
			cout << find();
		else if (t == " 010" || t == " 101")
			cout << (find() + 1) / 2;

```
6. $|T|=3$ 的全相同情况。
```cpp
else {
			pair<int, int> g01 = got_01();
			if (t == " 000" && g01.first > g01.second * 2 + 2 || t == " 111" && g01.second > g01.first * 2 + 2)
				cout << -1;
			else {
				vector<int> v;
				int cnt = 0, ans = 0, cnt0 = 0, cnt1 = 0;
				for (int i = 1; i <= n; i++)
					if (s[i] == t[1])
						cnt++;
					else {
						v.push_back(cnt);
						cnt = 0;
					}
				v.push_back(cnt);
				for (int i = 0; i < v.size(); i++){
					if (v[i] == 0)
						cnt0++;
					if (v[i] == 1)
						cnt1++;
				}
				for (int i = 0; i < v.size(); i++){
					if (v[i] <= 2)
						continue;
					int need = v[i] - 2;
					int n0 = need / 2, n1 = need % 2;
					if (n0 <= cnt0){
						ans += n0;
						cnt0 -= n0;
					} else {
						ans += cnt0;
     			 	    int lose = n0 - cnt0;
    	    			n1 += lose * 2;
   					    cnt0 = 0;
    	    			n0 = 0;
					}
					ans += n1;
					cnt1 -= n1;
				}
				cout << ans;
			}
		}
```
## 完整代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
string s, t;
int n, m;
int find(){
	int cnt = 0;
	for (int i = 1; i <= n - m + 1; i++)
		if (" " + s.substr(i, m) == t)
			cnt++;
	return cnt;
}
pair<int, int> got_01(){
	int c0 = 0, c1 = 0;
	for (int i = 1; i <= n; i++)
		if (s[i] == '0')
			c0++;
		else
			c1++;
	return make_pair(c0, c1);
}
int main(){
	cin >> s >> t;
	n = s.size();
	m = t.size();
	s = " " + s;
	t = " " + t;
	if (m == 1){
		if (find() > 0)
			cout << -1;
		else
			cout << 0;
	} else if (m == 2){
		if (t == " 11"){
			if (got_01().first + 1 < got_01().second)
				cout << -1;
			else
				cout << find();
		} else if (t == " 00"){
			if (got_01().second + 1 < got_01().first)
				cout << -1;
			else
				cout << find();
		} else
			cout << find();
	} else {
		if (t == " 011" || t == " 001" || t == " 100" || t == " 110")
			cout << find();
		else if (t == " 010" || t == " 101")
			cout << (find() + 1) / 2;
		else {
			pair<int, int> g01 = got_01();
			if (t == " 000" && g01.first > g01.second * 2 + 2 || t == " 111" && g01.second > g01.first * 2 + 2)
				cout << -1;
			else {
				vector<int> v;
				int cnt = 0, ans = 0, cnt0 = 0, cnt1 = 0;
				for (int i = 1; i <= n; i++)
					if (s[i] == t[1])
						cnt++;
					else {
						v.push_back(cnt);
						cnt = 0;
					}
				v.push_back(cnt);
				for (int i = 0; i < v.size(); i++){
					if (v[i] == 0)
						cnt0++;
					if (v[i] == 1)
						cnt1++;
				}
				for (int i = 0; i < v.size(); i++){
					if (v[i] <= 2)
						continue;
					int need = v[i] - 2;
					int n0 = need / 2, n1 = need % 2;
					if (n0 <= cnt0){
						ans += n0;
						cnt0 -= n0;
					} else {
						ans += cnt0;
     			 	    int lose = n0 - cnt0;
    	    			n1 += lose * 2;
   					    cnt0 = 0;
    	    			n0 = 0;
					}
					ans += n1;
					cnt1 -= n1;
				}
				cout << ans;
			}
		}
	}
	return 0;
}
```
