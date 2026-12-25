Tags: 状态压缩，记忆化搜索 dp，思维，trick。7.5。

十分深刻的题目。比较显然的一步是拆掉贡献，即求每种匹配出现概率之和。

如果只有 $t=0$ 显然可以状压 dp：$f_{S,T}$ 表示左边匹配了 $S$，右边匹配了 $T$ 的所有完美匹配概率之和。转移枚举一条边，为了防止同匹配异顺序算重，钦定选中的边左端点必须是 $S$ 的最低位。

$$f_{S,T}=\sum_{e\in E_0}[u_e=\operatorname{lowbit}(S)]\dfrac12 f_{S/\{u_e\},T/\{v_e\}}$$

考虑加上 $t=1$，此时等价于，**原图** 中两条边必须同时出现或者同时不出现；注意，这不等价于 **匹配** 中也是同时不出现的。

考虑某条限制 $(u_1,v_1,u_2,v_2)$，若某个匹配钦定了 $(u_1,v_1)$ 出现，概率是 $\dfrac 12$，恰好等于这条边出现概率本身；$(u_2,v_2)$ 同理；若钦定两者一起出现，概率是 $\dfrac 12$，但是如果算两条边相乘会算成 $\dfrac 14$，那么我们再加一种边“捆绑边”，出现概率是 $\dfrac 14$，就把这部分缺的营养给它补上了。

对于 $t=2$ 的边同理，做一个出现概率是 $-\dfrac 14$ 的“捆绑边”一起 dp 即可。看上去概率是 $-\dfrac{1}4$ 很扯淡，但是我们抛弃感性思考，拥抱理性愉悦，发现这是完全正确的。

同时对于边有交的 $t\neq 0$ 类限制就不用增加“捆绑边”了，因为 $t=1$ 不可能同时出现在匹配里，$t=2$ 同理。

跑一个记忆化搜索即可。复杂度是 $\Theta\left(\dbinom{2n}n n^2\right)$，实际上跑不到 6s。

```cpp
int dfs(int s, int t) {
	if (!s || !t) return 1;
	if (f[s].count(t)) return f[s][t];
	int low = s & -s, ans = 0;
	rep(i, 1, cnt) {
		int u = e[i].u, v = e[i].v, p = e[i].p;
		if ((u & s) == u && (v & t) == v && (u & low)) (ans += dfs(s ^ u, t ^ v) * p % mod) %= mod;
	}
	return f[s][t] = ans;
}

signed main() {
	n = read(), m = read();
	rep(i, 1, m) {
		int op = read();
		if (op == 0) {
			int u = read() - 1, v = read() - 1;
			e[++cnt] = {1 << u, 1 << v, inv2};
		} else if (op == 1) {
			int u1 = read() - 1, v1 = read() - 1;
			int u2 = read() - 1, v2 = read() - 1;
			e[++cnt] = {1 << u1, 1 << v1, inv2};
			e[++cnt] = {1 << u2, 1 << v2, inv2};
			if (u1 != u2 && v1 != v2) e[++cnt] = {(1 << u1) | (1 << u2), (1 << v1) | (1 << v2), inv4};
		} else {
			int u1 = read() - 1, v1 = read() - 1;
			int u2 = read() - 1, v2 = read() - 1;
			e[++cnt] = {1 << u1, 1 << v1, inv2};
			e[++cnt] = {1 << u2, 1 << v2, inv2};
			if (u1 != u2 && v1 != v2) e[++cnt] = {(1 << u1) | (1 << u2), (1 << v1) | (1 << v2), mod - inv4};
		}
	}
	write(dfs((1 << n) - 1, (1 << n) - 1) * (1 << n) % mod), pc('\n');
    return 0;
}
```
