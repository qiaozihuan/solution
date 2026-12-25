## Solution P10217 [省选联考 2024] 季风
这是一篇非三分时间复杂度 $O(n)$ 的题解。

在考场上 1h 写出了代码，但是调了 3h 还没调出来，警钟长鸣。

### 题目描述
[题目传送门](https://www.luogu.com.cn/problem/P10217)

这里解释一下形式化题目，你可以理解为小 X 的移动力是 $k$，同时会有周期性的季风对移动进行修正。

### 做法
发现直接求回合数 $m$ 较为困难。

我们想到对于每一个回合 $i$ 分别求出一个 $c$，表示走到这一步时之前经过了多少个周期，那么显然 $m=\min\{n\cdot c_i+i\}$。

对题目给出的 $x_i,y_i$ 进行**前缀和**，记为 $dx_i,dy_i$，意义就是 $i$ 回合的位置。

我们记每一个周期后**总共移动**的值为 $mx,my$，那么可以简单写出回合 $i$ 周期 $c$ 的坐标：

$$(dx_i+c\cdot mx,dy_i+c\cdot my)$$

那么显然我们要求这个满足以下式子的 $c$ 的最小值：

$$\lvert dx_i+c\cdot mx-x\rvert+\lvert dy_i+c\cdot my-y\rvert\le k(c\cdot n+i)$$

绝对值很不美观，我们考虑把它去掉。

记：

$$cx=\lceil\frac{x-dx_i}{mx}\rceil,cy=\lceil\frac{y-dy_i}{my}\rceil$$

当 $c\ge cx$ 时，$\lvert dx_i+c\cdot mx-x\rvert=dx_i+c\cdot mx-x$，反之则 $\lvert dx_i+c\cdot mx-x\rvert=-dx_i-c\cdot mx+x$。

$cy$ 同理，那么我们将题目分成了四种情况。

当 $c\ge cx,c\ge cy$ 时：

$$dx_i+c\cdot mx-x+dy_i+c\cdot my-y\le k(c\cdot n+i)$$

即：

$$c(mx+my-n\cdot k)\le i\cdot k-dx_i-dy_i+x+y$$

记 $a=(mx+my-n\cdot k),b=i\cdot k-dx_i-dy_i+x+y$，条件即为 $c\cdot a\le b$。

当 $a\ge0$ 时，为了防止漏判，直接对 $0,cx,cy$ 三者分别判断。

当 $a<0$ 时，$c$ 的值可能是 $\lceil\frac{b}{a}\rceil,0,cx,cy$，分别判断即可。

其他三种情况同理。

### 代码实现
需要注意的是，由于某些整数除法的特殊性质，$\lceil\frac{b}{a}\rceil$ 需要这么计算：
```cpp
inline int dceil(int a, int b) {
	if (a > 0) return (a - 1) / b + 1;
	else {
		int c = -a;
		return -(c / b);
	}
}
```

注意需要写 `int c = -a;` 考试就是因为这一点挂了，具体原因我也不知道（知道可以私信我）。

丑陋的完整代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || '9' < ch) {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while ('0' <= ch && ch <= '9') {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}

const int N = 1000005;

int n, k, x, y;
int posx[N], posy[N];
int dx[N], dy[N], d[N];
int ans;

inline void updans(int v) {
    if (ans == -1 || ans > v) ans = v;
}

inline int dceil(int a, int b) {
	if (a > 0) return (a - 1) / b + 1;
	else {
		int c = -a;
		return -(c / b);
	}
}

inline int dfloor(int a, int b) {
	if (a >= 0) return a / b;
	else return (a + 1) / b - 1;
}

int tcnt = 0, tid = 104;

inline void work() {
	tcnt++;
    n = read();
    k = read();
    x = read();
    y = read();
    posx[0] = posy[0] = dx[0] = dy[0] = 0;
    for (int i = 1; i <= n; i++) {
        posx[i] = read();
        posy[i] = read();
        dx[i] = dx[i - 1] + posx[i];
        dy[i] = dy[i - 1] + posy[i];
    }
    if (x == 0 && y == 0) {
        puts("0");
        return;
    }
    int mx = dx[n], my = dy[n];
    if (mx < 0) {
        x = -x, mx = -mx;
        for (int i = 1; i <= n; i++) {
            posx[i] = -posx[i];
            dx[i] = -dx[i];
        }
    }
    if (my < 0) {
        y = -y, my = -my;
        for (int i = 1; i <= n; i++) {
            posy[i] = -posy[i];
            dy[i] = -dy[i];
        }
    }

    int res, cx, cy, a, b, c;
    ans = -1;
    int cxtag, cytag;
    for (int i = 1; i <= n; i++) {
    	if (mx == 0) {
    		if (dx[i] - x >= 0) cxtag = 1;
    		else cxtag = -1;
    		cx = 0;
		} else {
			cxtag = 0;
			cx = dceil(x - dx[i], mx);
		}
    	if (my == 0) {
    		if (dy[i] - y >= 0) cytag = 1;
    		else cytag = -1;
    		cy = 0;
		} else {
			cytag = 0;
			cy = dceil(y - dy[i], my);
		}

		// ++
		if (cxtag >= 0 && cytag >= 0) {
			a = mx + my - n * k;
			b = i * k - dx[i] - dy[i] + x + y;
			if (a >= 0) {
				c = 0;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cx;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cy;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
			} else {
				a = -a, b = -b;
				c = dceil(b, a);
				if ((cxtag || c >= cx) && (cytag || c >= cy) && c >= 0) updans(c * n + i);
				c = 0;
				if ((cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cx;
				if ((cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cy;
				if ((cxtag || c >= cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
			}
		}

		// +-
		if (cxtag >= 0 && cytag <= 0) {
			a = mx - my - n * k;
			b = i * k - dx[i] + dy[i] + x - y;
			if (a >= 0) {
				c = 0;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cx;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cy - 1;
				if (b >= 0 && (cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
			} else {
				a = -a, b = -b;
				c = dceil(b, a);
				if ((cxtag || c >= cx) && (cytag || c < cy) && c >= 0) updans(c * n + i);
				c = 0;
				if ((cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cx;
				if ((cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cy - 1;
				if ((cxtag || c >= cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
			}
		}

		// -+
		if (cxtag <= 0 && cytag >= 0) {
			a = -mx + my - n * k;
			b = i * k + dx[i] - dy[i] - x + y;
			if (a >= 0) {
				c = 0;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cx - 1;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cy;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a <= b) updans(c * n + i);
			} else {
				a = -a, b = -b;
				c = dceil(b, a);
				if ((cxtag || c < cx) && (cytag || c >= cy) && c >= 0) updans(c * n + i);
				c = 0;
				if ((cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cx - 1;
				if ((cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cy;
				if ((cxtag || c < cx) && (cytag || c >= cy) && c >= 0 && c * a >= b) updans(c * n + i);
			}
		}

		// --
		if (cxtag <= 0 && cytag <= 0) {
			a = -mx - my - n * k;
			b = i * k + dx[i] + dy[i] - x - y;
			if (a >= 0) {
				c = 0;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cx - 1;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
				c = cy - 1;
				if (b >= 0 && (cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a <= b) updans(c * n + i);
			} else {
				a = -a, b = -b;
				c = dceil(b, a);
				if ((cxtag || c < cx) && (cytag || c < cy) && c >= 0) updans(c * n + i);
				c = 0;
				if ((cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cx - 1;
				if ((cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
				c = cy - 1;
				if ((cxtag || c < cx) && (cytag || c < cy) && c >= 0 && c * a >= b) updans(c * n + i);
			}
		}
    }
	printf("%lld\n", ans);
}

signed main() {
    int T = read();
    while (T--) work();
    return 0;
}
```
