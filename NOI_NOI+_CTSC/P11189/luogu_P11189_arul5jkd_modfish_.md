## 思路
让我们思考：如果只有操作二，什么样的树才是合法的？

容易发现，由于叶子结点的权值只能通过操作它自己来改变，所以我们必定会对每个叶子 $v$ 操作 $a_v$ 次（当然如果 $a_v<0$ 就无解了）。那么，结点 $x$ 被减 $1$ 的次数就是 $\sum_{v\in sub(x)}a_v$，其中 $sub(x)$ 表示 $x$ 子树内所有点的集合，$v$ 是叶子结点。

不难发现，这等价于 $a_x=\sum_{j\in son(x)}a_j$，其中 $son(x)$ 是结点 $x$ 的儿子集合。

所以，问题转化成了：进行若干次子树加 $1$ 操作，能否使得这棵树的点权满足：每个点的点权等于其所有儿子点权之和。

这个问题听上去很简洁，但判断起来似乎又没那么简单。

首先，我们很容易能想出一种无解的情况：如果 $a_x<\sum_{j\in son(x)}a_j$，那么一定无解。因为此时，如果对儿子进行操作，只会使 $\sum_{j\in son(x)}a_j$ 变得更大；如果对 $x$ 进行操作，因为 $\lvert son(x)\rvert\ge 1$，所以不等号右边的增量不会比左边小，所以永远不可能满足条件。

然而，这并不能帮到我们太多。但这启示我们：对儿子的操作会影响父亲，所以，直接判断对某个点的操作次数是不现实的。

不妨记 $l_x,r_x$ 表示如果要使 $x$ 的子树满足条件，对 $x$ 结点**及其祖先**（因为对祖先操作也会使 $x$ 的子树加 $1$）进行操作次数的上界和下界。对于叶子结点，显然有 $l_v=\max(-a_v,0),r_v=+\infty$。

然后考虑转移。若已知 $x$ 的每个儿子 $j$ 的 $l_j,r_j$，如何求出 $l_x,r_x$ 呢？

当 $\lvert son(x)\rvert=1$ 时，显然，必须对儿子操作 $a_x-a_j$ 次（前文已提及，$a_x<a_j$ 是无解的）。那么，应有 $l_x=\max(l_j-(a_x-a_j),0),r_x=r_j-(a_x-a_j)$（因为已经用掉了 $a_x-a_j$ 次操作）。此时，若 $r_x<0$，说明能用的操作已经用尽了，此时 $j$ 的子树内已不合法了，所以无解。

当 $\lvert son(x)\rvert>1$ 时，假设对 $x$ 及其祖先进行 $y$ 次操作，则显然有 $y\le\min_{j\in son(x)}r_j$。此外，应满足：

- 如果对每个 $j$ 都对其祖先操作 $\max(l_j,y)$ 次，那么应满足 $a_x\ge\sum_{j\in son(x)}a_j$。

- 如果对每个 $j$ 都对其祖先操作 $r_j$ 次，那么应满足 $a_x\le\sum_{j\in son(x)}a_j$。

这是因为 $y$ 固定时，$a_x$ 时固定的。对 $j$ 操作得越多，不等号右边就越大。所以，当对 $j$ 的操作次数达到下界时，结果不应比 $a_x$ 大；同理，对 $j$ 的操作次数达到上界时，结果不应比 $a_x$ 小。

于是，列出不等式：

$$\sum_{j\in son(x)}(a_j+\max(l_j,y))\le a_x+y$$

$$\sum_{j\in son(x)}(a_j+r_j)\ge a_x+y$$

对于下面的式子，容易得出 $y\le\sum_{j\in son(x)}(a_j+r_j)-a_x$，这是 $r_x$ 的一个可能值。

而上面的式子就不好处理了。怎么办？

令 $f(y)=\sum_{j\in son(x)}(a_j+\max(l_j,y))-y$。不难发现，$f(y)$ 是一个分了若干段的一次函数。其中，当且仅当 $y<\min_{j\in son(x)}l_j$ 时，$f(y)$ 是递减的（因为 $y>\min_{j\in son(x)}l_j$ 时，左边的求和式中能拆出至少一个 $y$，此时函数的斜率非负）。所以，对左右两部分分别二分出临界点的 $y$ 即可。此时，记左临界点为 $L$，右临界点为 $R$，则：

$$l_x=\max(L,0)$$

$$r_x=\min(\min_{j\in son(x)}r_j,\sum_{j\in son(x)}(a_j+r_j)-a_x,R)$$

于是我们完成了 $l_x,r_x$ 的转移。如果存在某个点使得 $l_x>r_x$，说明无解。

时间复杂度 $O(n\log V)$，其中 $V$ 为值域。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 2e5 + 5;

int head[maxn], nxt[maxn], to[maxn], cnt = 0;
ll a[maxn], l[maxn], r[maxn];

inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(!isdigit(c)){
		if(c == '-') f = -1;
		c = getchar();
	}
	while(isdigit(c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
	return x * f;
}
void match(int u, int v){
	nxt[++ cnt] = head[u], to[cnt] = v, head[u] = cnt;
}
bool check(int x, ll y){
	ll ans = 0;
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		ans += max(l[j], y) + a[j];
	}
	return ans - y <= a[x];
}
bool dfs(int x){
	ll s = 0, sa = 0, ml = (ll)1e17, sl = 0, mr = (ll)1e17, sr = 0;
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		if(!dfs(j)) return false;
		sa += a[j], ml = min(ml, l[j]), sl += l[j], mr = min(mr, r[j]), sr += r[j];
		sr = min(sr, (ll)1e17);
		s ++;
	}
	if(!s){
		l[x] = max(-a[x], 0ll), r[x] = (ll)1e17;
		return true;
	}
	if(s == 1){
		if(a[x] < sa) return false;
		int j = to[head[x]];
		l[x] = max(l[j] - (a[x] - a[j]), 0ll), r[x] = r[j] - (a[x] - a[j]);
		if(r[x] < l[x]) return false;
		return true;
	}
	if(a[x] < sa) return false;
	r[x] = min(min(mr, sa + sr - a[x]), (ll)1e17);
	ll l1 = 0, r1 = ml, res = (ll)1e18 + 114514;
	while(l1 <= r1){
		ll mid = l1 + r1 >> 1;
		if(check(x, mid)) r1 = mid - 1, res = mid;
		else l1 = mid + 1;
	}
	l[x] = res; 
	l1 = ml, r1 = (ll)1e17, res = -1;
	while(l1 <= r1){
		ll mid = l1 + r1 >> 1;
		if(check(x, mid)) l1 = mid + 1, res = mid;
		else r1 = mid - 1;
	}
	r[x] = min(r[x], res);
	if(r[x] < l[x]) return false;
	return true;
}

int main(){
	int cid = read(), T = read();
	while(T --){
		int n = read();
		for(int i = 2; i <= n; i ++){
			int f = read();
			match(f, i);
		}
		for(int i = 1; i <= n; i ++) a[i] = read();
		if(dfs(1)) printf("Huoyu\n");
		else printf("Shuiniao\n");
		for(int i = 1; i <= n; i ++) head[i] = 0;
		for(int i = 1; i <= cnt; i ++) nxt[i] = to[i] = 0;
		cnt = 0;
	}
	return 0;
}
```
请注意正无穷的值不要取太小，并且在对 $r_j$ 求和时，时刻对正无穷取最小值，否则会超出 $64$ 位整数的存储范围。
