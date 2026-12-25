一个显然的转化：本题只需保证入栈次数最小。设入栈次数为 $c$，字符串长度为 $n$，答案即为 $2c+n$。同时我们只需要将每步操作后的栈顶元素按顺序遍历一遍字符串中的每个字符即可。

注意到，一定存在一个栈操作数最少的方案使得每次操作栈内元素顺序形如 ```ABCABCABC...```，有长度为 $3$ 的循环节。因为，假设我们下一个需要打印的字符是栈中栈顶元素下面的元素（例如，现在栈中元素是 ```...CABCABCA```，我们要打印的下一个字符是 ```C```），这时候弹栈操作严格不劣于入栈操作（仍沿用前文的例子，假设我们的操作是将一个新的 ```C```  入栈，那么从这步开始到这个 ```C```  被弹出来的过程中，最优操作序列均与一开始就把 ```A``` 弹出来的情况相同，唯一的区别在于弹 ```C``` 时暴露在栈顶的元素是先前选择未弹出的 ```A``` 还是弹出后在前一个循环节里的 ```B```，如果把 ```B``` 暴露在栈顶更优，那么弹栈操作就更优，如果栈顶是 ```...CA``` 的情况更优，那么对于一开始把 ```A``` 弹出来的情况，这步就不要把 ```C``` 弹出来而是把 ```A``` 重新压进去，这时的入栈操作数与栈内元素情况均和一开始就入栈新的 ```C``` 的情况相同，一定不劣），且由于下一个需要打印的元素是栈顶元素时我们不用进行任何操作，因此，当我们进行入栈操作时，新入栈的元素一定与栈顶的两个元素均不同，构成循环节。

有了这个结论，就有一个显然的 DP 思路，设 $dp_{i, j, 0/1/2}$ 为打印完字符串的前 $i$ 个位置，栈内有 $j$ 个元素，**栈顶元素下面的元素**是字符 ```A``` 或者字符 ```B``` 或者字符 ```C``` 时所需入栈次数的最小值，由于一次需要入栈或弹栈的元素个数至多为 $2$，单次转移就是 $O(1)$ 的，单组数据时间复杂度 $O(n^2)$。注意 $j = 1$ 时需要特判。

```cpp
#include <iostream>
#include <cstring>

using namespace std;

int dp[2][7001][3];

void chkmin(int &a, int b){a = min(a, b);}

void solve(int testcase){
	string s;
	cin >> s;
	int n = s.length();
	s = " " + s;
	memset(dp, 0x3f, sizeof(dp));
	dp[1][1][0] = 1;
	for(int i = 1; i < n; i++){
		int cur = i & 1, nxt = cur ^ 1;
		memset(dp[nxt], 0x3f, sizeof(dp[nxt]));
		for(int j = 1; j <= i; j++){
			for(int k = 0; k < 3; k++){
				if(dp[cur][j][k] == 0x3f3f3f3f)
					continue;
				int x = dp[cur][j][k];
				if(s[i + 1] == s[i])
					chkmin(dp[nxt][j][k], x);
				if(j != 1 && s[i + 1] - 'A' == k)
					chkmin(dp[nxt][j - 1][3 - k - (s[i] - 'A')], x);
				if(j + 2 <= n && s[i + 1] - 'A' == k)
					chkmin(dp[nxt][j + 2][3 - k - (s[i] - 'A')], 2 + x);
				if(s[i + 1] - 'A' != k && s[i + 1] != s[i]){
					if(j > 2) chkmin(dp[nxt][j - 2][s[i] - 'A'], x);
					if(j + 1 <= n) chkmin(dp[nxt][j + 1][s[i] - 'A'], x + 1);
				}
				if(j <= 2) chkmin(dp[nxt][1][0], x + 1);
				if(j == 1) chkmin(dp[nxt][2][s[i] - 'A'], x + 1);
			}
		}
	}
	int ans = 1e9;
	for(int i = 1; i <= n; i++)
		for(int j = 0; j < 3; j++)
			ans = min(ans, dp[n & 1][i][j]);
	cout << "Case #" << testcase << ": ";
	cout << ans * 2 + n << '\n';
}

int main(){
	int T;
	cin >> T;
	for(int i = 1; i <= T; i++)
		solve(i);
	return 0;
}
```
