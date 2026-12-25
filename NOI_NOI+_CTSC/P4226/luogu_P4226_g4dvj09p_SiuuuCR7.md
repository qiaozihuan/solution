### 题解：


------------
居然是个打表。

当然只有 $b \le 130$ 的时候需要打表，剩下的可以构造。

当 $b>130$ 时，实验证明都可以用三个相同的数字举出反例，令这相同的三个数字值为 $p_1p_2$（这是两个数的乘积），那么需要让他的贪心翻车，就要想方设法让贪心搞出 $4$ 位数来，即 $\overline{p_2 p_2 p_2 p^3_1}$ 这样的一个四位数。

那么只需要满足几个条件：

-  $p_1,p_2$ 都是素数
-  $p_1 p_2 < b$
-  $p^3_1<b$ 
-  $p^2_2 \ge b$ 
-  $p_1 p_2<p^3_1$ 

### 下面是打表代码：

------------
```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for(int i = (s); i <= (t); i++)
#define dwn(i, s, t) for(int i = (s); i >= (t); i--)
int read(){
	int x = 0, f = 1; char c = getchar();
	while(!isdigit(c)){ if(c == '-') f = -1; c = getchar(); }
	while(isdigit(c)){ x = x * 10 + c - '0'; c = getchar(); }
	return x * f;
}
#define maxn 100010
#define LL long long
int prime[maxn], cp;
bool vis[maxn];
void init() {
	rep(i, 2, maxn - 1) {
		if(!vis[i]) prime[++cp] = i;
		for(int j = 1; j <= cp && i * prime[j] < maxn; j++) {
			vis[i*prime[j]] = 1;
			if(i % prime[j] == 0) break;
		}
	}
	return ;
}
int ans, now[maxn], sol[maxn];
void dfs(int up, int x, int cur) {
	if(ans <= cur) return ;
	if(x == 1){ ans = cur; rep(i, 1, cur) sol[i] = now[i]; return ; }
	dwn(i, up, 2) if(x % i == 0) now[cur+1] = i, dfs(i, x / i, cur + 1);
	return ;
}
int main() {
	freopen("list.txt", "w", stdout);
	init();
	int reach = 140;
	printf("char Ans[%d][50] = {", reach);
	rep(b, 1, reach) {
		int x = 1; bool ok = 0;
		while(x <= 1000000) {
			int tmp = ++x;
			int cnt = 0;
			dwn(i, b - 1, 2) if(tmp % i == 0) tmp /= i, i++, cnt++;
			ans = cnt;
			dfs(b - 1, x, 0);
			if(ans < cnt) {
				sort(sol + 1, sol + ans + 1);
				printf("\"%d ", ans);
				rep(i, 1, ans) printf("%d%c", sol[i], i < ans ? ' ' : '\"');
				ok = 1;
				break;
			}
		}
		if(!ok) printf("\"-1\"");
		printf("%s", b < reach ? ", " : "};\n");
	}
	return 0;
}
```

**但这显然只能 TLE，下面给大家上正确代码。**

### AC 代码：

------------
```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for(int i = (s); i <= (t); i++)
#define dwn(i, s, t) for(int i = (s); i >= (t); i--)
int read() {
	int x = 0, f = 1; char c = getchar();
	while(!isdigit(c)){ if(c == '-') f = -1; c = getchar(); }
	while(isdigit(c)){ x = x * 10 + c - '0'; c = getchar(); }
	return x * f;
}
#define maxn 100010
#define LL long long
char Ans[140][50] = {"-1", "-1", "-1", "-1", "-1", "-1", "-1", "-1", "3 6 6 6", "-1", "-1", "-1", "3 9 10 10", "3 9 10 10", "3 9 10 10", "-1", "3 12 14 14", "3 12 14 14", "3 10 15 15", "3 10 15 15", "3 10 15 15", "3 10 15 15", "3 10 15 15", "3 10 15 15", "3 10 15 15", "3 15 18 18", "3 15 18 18", "3 14 20 21", "3 15 21 21", "3 15 21 21", "3 15 21 21", "3 15 21 21", "3 15 21 21", "3 15 21 21", "3 15 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 21 21 21", "3 22 33 35", "3 22 33 35", "3 22 33 35", "3 22 33 35", "3 22 33 35", "3 22 33 35", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 26 35 39", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 22 44 49", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 26 49 52", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 55 55", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65", "3 33 65 65"};
int prime[maxn], cp;
bool vis[maxn];
void init() {
	rep(i, 2, maxn - 1) {
		if(!vis[i]) prime[++cp] = i;
		for(int j = 1; j <= cp && i * prime[j] < maxn; j++) {
			vis[i*prime[j]] = 1;
			if(i % prime[j] == 0) break;
		}
	}
	return ;
}
int main() {
	init();
	int T = read();
	while(T--) {
		int b = read();
		if(b > 140) {
			bool ok = 0;
			for(int i = 1; i <= cp && prime[i] <= b; i++) {
				for(int j = 1; j <= cp && prime[j] <= b; j++) {
					int p1 = prime[i], p2 = prime[j];
					if((LL)p1 * p2 < b && (LL)p1 * p1 * p1 < b && (LL)p2 * p2 >= b && (LL)p1 * p1 > p2) {
						printf("3 %lld %lld %lld\n", (LL)p1 * p2, (LL)p1 * p2, (LL)p1 * p2);
						ok = 1; break;
					}
				}
				if(ok) break;
			}
			if(!ok) puts("-1");
		}
		else puts(Ans[b-1]);
	}
	return 0;
}
```


**完结撒花，谢谢观看！！！**
