这道题算是我做过的比较神的 DP 题目了。

### 题目传送门

[P4078 [SDOI2016] 探险路线](https://www.luogu.com.cn/problem/P4078)

### 题目思路

首先我们注意到这个题目中描述的限制比较特殊，需要先在一个方向走了任意步，然后在另一方向（也可以是原方向）一直走到矩阵的某个边界，类似于一种折线的走法，我们接下来就考虑如何用 DP 数组来表示目前局面的状态，由于这个题目里，需要转移的状态比较多，就直接给大家把每一个需要转移的数组列出来了，以便于大家在看后面思路的时候不会觉得太乱。

- `a[i][j]`：原来矩阵的初始权值。
- `col[i][j]`：列前缀和。
- `row[i][j]`：行前缀和。
- `f[i][j][0/1]`：描述当前的左上角的状态已经扩展到了第 `i` 行，第 `j` 列的时候，后面的第三维表示当我们扩展到这个边界后，最后停在矩阵的左边界上还是上边界上。
- `val`：预处理出来的一条折线的总权值和，可以用前缀和来表示出来，在这里就不展开了。
- `up[i][0]`：从起点一直处理到第 `i` 行时，并且停留在左边界的最大收益。
- `up[i][1]`：从起点一直处理到第 `i` 行时，并且停留在右边界的最大收益。
- `trs[j]`：转移需要的辅助数组，也是一个随着行的不断向下延伸，不断更新当前最优决策的最优权值，表示当前延伸到第 `j` 列，从 `j+1` 列的某个位置开始，从下面经过若干天的合法操作，最终绕到了最右列的某个点的最大收益，并且需要配合 `f[i][j][0/1]` 进行转移。
- `l`：维护的是左边界不含当前这一列上权值的状态下的悬挂原始的最大收益。
- `r`：维护的是右边界不含当前这一列上权值的状态下的悬挂原始的最大收益。
- `b[i][j]`：对于 `a[i][j]` 原始数组进行旋转后的数组，也是沿着矩阵的中心主对角线进行对称操作（矩阵转置）之后的数组。
- `down[i][j]`：在原矩阵旋转后得到的数组进行状态转移后之后形成的，和 `up[i][j]` 数组的含义一样，可以理解为是对原矩阵进行了一次反向操作。
- `ans`：对于整个矩阵以中间某行为分割线，进行了上下两部分的拼接之后的最优收益。
- `ans1`：对于原矩阵进行状态转移之后的结果。
- `ans2`：对于原矩阵先进行了矩阵转置，之后进行状态转移之后的结果。
- `ANS`：综合了两种可能的转移情况之后的最优答案。

我们注意到我们其实需要考虑这个转移在发生时，是左右横跳还是上下横跳，是从下往上扩展，还是从上往下扩展。根据以上思考，我们可以将对于最终答案产生贡献的有效转移分为三种：

- 以矩阵的左上角为基础，不断向下向四周扩展后的状态转移。
- 在矩阵的偏中间位置，不断左右横跳或者上下横跳所产生的状态转移。
- 以矩阵的右下角为基础，不断向上进行四周扩展后产生的状态转移。

基于以上的转移，我们可以考虑到，如果选择中间一行，作为分割线的话，那么把三个状态合并到到一起就可以实现了。

由于我们可以发现，我们可以将矩阵进行矩阵转置，那么左上角和右下角就可以共同用一个函数进行转移，类似地，将矩阵进行旋转，左右横跳和上下横跳就可以归并到一个函数里了，大大减少了代码的难度。

由于合并的过程太过复杂，就直接代码来讲解具体是怎么转移的了（在充分理解并看懂了所有参与转移的数组的含义以后再来看代码）。

```cpp
#include <bits/stdc++.h>
#include <string_view>
#include <ranges>
using std :: cin; using std :: cout;
using std :: min; using std :: max;

#define LL long long
#define inst static inline
#define PLL std :: pair< LL, LL >

[[gnu :: always_inline]] [[nodiscard]] inst LL read() {
	LL f = 1, x = 0;
	char c = getchar();
	while (c < '0' || c > '9') {
		if (c == '-')  [[unlikely]] f = -1;
		c = getchar();
	}
	while (c <= '9' && c >= '0') {
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return f * x;
}

[[gnu :: always_inline]] inst void write(LL x) {
	if (x < 0) { putchar('-'); x = -x; }
	if (x == 0) { putchar('0'); return ; }
	int sta[50], top = 0;
	while (x) sta[top++] = x % 10, x /= 10;
	while (top) putchar('0' + sta[--top]);
	return ;
}

constexpr int N = 800 + 10;
constexpr LL INF = 1e18;

// f[i][j][0/1]：左上角轮廓 DP 的状态
//   0 = 当前"最后一段轮廓"以横向收尾
//   1 = 当前"最后一段轮廓"以竖向收尾
// 注意第三维是"轮廓方向"，不是"终点在左右"（up 数组的 0/1 才是左右）
LL f[N][N][2];

[[gnu :: always_inline]] inst std :: vector< std :: array< LL, 2 > >
calc(int n, int m, const std :: vector< std :: vector< LL > >& a, bool h) {

	// col[i][j] = a[1][j] + a[2][j] + ... + a[i][j]（第 j 列的列前缀和）
	// row[i][j] = a[i][1] + a[i][2] + ... + a[i][j]（第 i 行的行前缀和）
	// 用来在 O(1) 时间内取一整行或一整列的权值和
	std :: vector< std :: vector< LL > > col (n + 1, std ::vector< LL >(m + 1, 0));
	std :: vector< std :: vector< LL > > row (n + 1, std ::vector< LL >(m + 1, 0));
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j) {
			col[i][j] = col[i - 1][j] + a[i][j];
			row[i][j] = row[i][j - 1] + a[i][j];
		}
	}
	// 先把 f 全部置为 -INF，表示不可达（用 memset 的 -0x3f 得到一个非常小的负数）
	std :: memset(f, -0x3f, sizeof(f));

	// 情况 A：只沿第 1 列往下走到 (i,1)，值 = col[i][1]，状态为"竖向收尾"
	for (int i = 1; i <= n; ++ i) {
		f[i][1][1] = col[i][1];
		// 退化：贴第 1 列但只保留起点 (1,1)
		f[i][1][0] = a[1][1];
	}
	// 情况 B：只沿第 1 行往右走到 (1,j)，值 = row[1][j]，状态为"横向收尾"
	for (int j = 1; j <= m; ++ j) {
		f[1][j][1] = a[1][1];
		f[1][j][0] = row[1][j];
	}

	// 思路：轮廓在 (i,j) 处，可以从三个方向"继承"：
	//   - 从上格 (i-1,j) 往下扩展（同方向继承）
	//   - 从左格 (i,j-1) 往右扩展（同方向继承，并补上新增的行/列端点）
	//   - 从对角 (i-1,j-1) 换个方向重新接一段 L 形（方向翻转）
	for (int i = 2; i <= n; ++ i) {
		for (int j = 2; j <= m; ++ j) {
			// val = 左上角 L 形：第 j 列前 i 行 + 第 i 行前 j 列，交点 (i,j) 只算一次
			LL val = col[i][j] + row[i][j] - a[i][j];
			// 目标状态 0（横向收尾）：三种来源
			f[i][j][0] = max({
				f[i - 1][j][0],                    // (a) 从上格下来，横向状态不变
				f[i][j - 1][0] + a[1][j],          // (b) 横向扩展一列，需补上新列最上端 (1,j)
				f[i - 1][j - 1][1] + val           // (c) 从竖向接一段 L 形，方向翻转成横向
			});
			// 目标状态 1（竖向收尾）：与上面完全对称
			f[i][j][1] = max({
				f[i][j - 1][1],                    // (a') 从左格过来，竖向状态不变
				f[i - 1][j][1] + a[i][1],          // (b') 竖向扩展一行，需补上新行最左端 (i,1)
				f[i - 1][j - 1][0] + val           // (c') 从横向接一段 L 形，方向翻转成竖向
			});
		}
	}

	// up[i][0]：从 (1,1) 出发处理到第 i 行，最终停在第 i 行"左边界"的最大收益
	// up[i][1]：同上，最终停在第 i 行"右边界"
	std :: vector< std :: array< LL, 2 > > up (n + 1, std :: array< LL, 2 >{ -INF, -INF });

	// trs[j]：当前行 i 上，从第 j 列右侧"补到右边界"的尾巴最大收益
	// 它是要和 f[i][j][0]（横向收尾）拼在一起用的辅助量
	std :: vector< LL > trs (m + 1, -INF);

	// 初始时只有第 1 行：尾巴就是第 1 行 j+1 ~ m 的横向段
	for (int j = 1; j < m; ++ j) trs[j] = row[1][m] - row[1][j];

	for (int i = 1; i <= n; ++ i) {
		if (i > 1) {
			for (int j = 1; j < m; ++ j) {
				// 更新 trs[j] 两条路：
				//   (a) 之前尾巴已沿最右列伸到 i-1 行，再往下一格 (i,m)
				//   (b) 重新形成 L 形：第 j+1 列整列往下一段 + 第 i 行从 j+1 向右走到 m
				trs[j] = max({ trs[j] + a[i][m], col[i][j + 1] + row[i][m] - row[i][j + 1] });
			}
		}
		// 汇总 up[i][0]（停左边界）：用 f 的竖向收尾状态
		for (int j = 1; j <= m; ++ j) {
			up[i][0] = max(up[i][0], f[i][j][1]);
		}
		// 汇总 up[i][1]（停右边界）：f 的横向收尾状态 + 右侧尾巴 trs[j] 拼起来
		for (int j = 1; j < m; ++ j) {
			up[i][1] = max(up[i][1], f[i][j][0] + trs[j]);
		}
	}

	// 这一块是"轮廓从边界出发绕过外圈"的补充，只在 h=true（原图正向）时启用
	if (h) {
		// l：左侧悬挂值（不含第 1 列第 i 行以下部分）
		// r：右侧悬挂值，初值 row[1][m-1] 表示第 1 行前 m-1 列
		// 注意 r 不含 a[1][m]，因为后面会加 col[i][m] 把它整列一次性加上，避免重复
		LL l = 0, r = row[1][m - 1];
		for (int i = 2; i <= n; ++ i) {
			// 从左侧边界下来 → 沿第 1 列直下到 (i,1)，收于左边界
			up[i][0] = max({ up[i][0], l + col[i][1] });
			// 从右侧边界（第 1 行前 m-1 列）→ 沿第 m 列直下到 (i,m)，收于右边界
			up[i][1] = max({ up[i][1], r + col[i][m] });
			// 从右侧下来到 (i,m)，再在第 i 行从右往左横扫到左边界 (i,1)
			//   col[i][m] 已含 (i,m)；row[i][m]-a[i][m] 是第 i 行前 m-1 列，正好补全整行
			up[i][0] = max({ up[i][0], r + col[i][m] + row[i][m] - a[i][m] });
			// 对称：从左侧到 (i,1)，再在第 i 行从左往右横扫到右边界 (i,m)
			up[i][1] = max({ up[i][1], l + col[i][1] + row[i][m] - a[i][1] });
			// 把当前行的最优值"折算"成悬挂值，供后续行继续沿边界继承：
			//   up[i][0] - col[i][1] 相当于"到 (i,1) 为止、扣除第 1 列已计部分"
			//   up[i][1] - col[i][m] 同理（第 m 列已计部分扣除）
			l = max(l, up[i][0] - col[i][1]);
			r = max(r, up[i][1] - col[i][m]);
		}
	}

	return up;
}

[[gnu :: always_inline]] inst LL solve(int n, int m, const std :: vector< std :: vector< LL > >& a) {

	// up[i][0/1]：正向（从 (1,1) 出发）处理到第 i 行，停左/右边界的最优值
	auto up = calc(n, m, a, true);

	// b = 把原矩阵 a 旋转 180°（不是转置！）
	// 效果：(n,m) 变成 (1,1)；(i,j) 在新图中是 (n-i+1, m-j+1)
	// 这样"从原图终点反向出发"就等价于"从 b 的 (1,1) 正向出发"
	std :: vector< std :: vector< LL > > b(n + 1, std :: vector< LL >(m + 1, 0));
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j) {
			b[i][j] = a[n - i + 1][m - j + 1];
		}
	}

	// down 含义：在旋转图里处理到第 k 行，停左/右边界的最优值
	// 因为旋转 180° 会交换左右，所以：
	//   down[k][0] = 原图里停"右边界"
	//   down[k][1] = 原图里停"左边界"
	// 并且 k 对应原图的第 (n-k+1) 行（即从底部往上数第 k 行）
	auto down = calc(n, m, b, false);

	LL ans = -INF;
	for (int i = 1; i < n; ++ i) {
		// 水平分界：上半部分处理到第 i 行，下半部分从第 i+1 行开始
		// 拼接一：上半停左边界 + 下半停左边界
		//   up[i][0]（停第 i 行左侧）+ down[n-i][1]（旋转图右侧 = 原图左侧）
		// 拼接二：上半停右边界 + 下半停右边界
		//   up[i][1]（停第 i 行右侧）+ down[n-i][0]（旋转图左侧 = 原图右侧）
		ans = max({ ans, up[i][0] + down[n - i][1], up[i][1] + down[n - i][0] });
	}

	// 不分界的情况：正向一次走到底 / 反向一次走到底
	ans = max({ ans, up[n][1], down[n][1] });

	return ans;
}

int main() {

	int n = read(); int m = read();
	std :: vector< std :: vector< LL > > a(n + 1, std :: vector< LL >(m + 1, 0));
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j) {
			a[i][j] = read();
		}
	}

	// ans1 覆盖"按水平线切分"的情况
	LL ans1 = solve(n, m, a);

	// 把矩阵转置：b[i][j] = a[j][i]
	// 转置之后，原来的"竖直分界"在新图里变成"水平分界"，
	// 所以再把 solve 跑一遍就能覆盖竖直切分的情况
	std :: vector< std :: vector< LL > > b(m + 1, std :: vector< LL >(n + 1, 0));
	for (int i = 1; i <= m; ++ i) {
		for (int j = 1; j <= n; ++ j) {
			b[i][j] = a[j][i];
		}
	}
	LL ans2 = solve(m, n, b);

	LL ANS = max(ans1, ans2);
	write(ANS); putchar('\n');

	return 0;
}
```
