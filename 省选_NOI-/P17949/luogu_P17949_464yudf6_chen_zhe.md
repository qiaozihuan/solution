该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

机器人在无限网格上移动。若它迈入有滑板车的格子，就把从这一格开始、沿移动方向连续的一排车整体推动一格。每辆车抵达存放处后立即消失。给出一种不超过 $10^5$ 步的方案，送回全部 $n\le 50$ 辆车。

# 思路

把存放处平移到 $(0,0)$。如果外侧某一列的车已经在 $y=0$ 这一行，机器人就可以从这辆车背离原点的一侧出发，沿着这一行把车推向原点。要反复使用这个做法，需要有一条能绕到最外列背后、又不碰到其他车的路。先在车群外围留出一圈空格，再清空存放处所在的纵列，就能得到这条路。

设 $B=30$，平移后的初始坐标都在 $[-B,B]$ 内。机器人先沿当前这一列向上走到 $y=B+1$。这段路可能推车，但只会影响机器人所在的一列，其他列的车都在 $y\le B$。因此，接着沿 $y=B+1$ 向左走到 $x=-B-1$ 时不会再推车。刚才被推得最高的车至多领先机器人 $n$ 格，所以取 $H=B+n+2$ 后，矩形 $[-B-1,B+1]\times[-B-1,H]$ 的四条边都没有车。沿这些空格绕到 $(0,H)$，向下走到原点，就能把这列上方的车全部送进存放处。再从外围绕到 $(0,-B-1)$，向上走回原点，处理下方的车。此后 $x=0$ 是一条从存放处直达顶边的通道。

假设还有车在左半边，取仍有车的最左列 $x=c$。由于 $x<c$ 的列没有车，可以从顶边走到 $x=c-1$，利用这条空列到达最左列的任意高度。如果 $(c,0)$ 已有车，就直接走到 $(c-1,0)$。否则，先在 $x=c$ 上选有车的一侧，从该侧的边界朝 $y=0$ 走，等到第一辆车被推入 $(c,0)$ 就停下。机器人此时可以向左退进空列，沿空列走到 $(c-1,0)$。这个过程只需让一辆车就位，沿列推动时遇到其他车连在一起也照样处理。

从 $(c-1,0)$ 向右一直走到原点。机器人走到 $(c,0)$ 的那一步会开始推车，此后只要前面有车，就会继续把车往原点送。因为存放处始终是空格，车到这里就被移除，车队不会被推出原点。机器人走完这一行时至少送回了一辆车。右半边取最右列，从右往左对称地处理。竖直推动在目标行处立即停止，水平推动以存放处为终点，因此没有车进入外围或重新占据 $x=0$。每轮结束时机器人回到原点，可以继续借助同一条通道绕路。

模拟时，若前方是一段连续的车，只要清掉机器人刚进入的格子，再给车队末尾后的第一个空格放一辆车。中间的占用情况没有变化，空格恰好是存放处时也无须放车。

# 复杂度分析

以 $B=30$ 和 $H=B+n+2$ 表示网格的尺度。每轮扫描 $O(BH)$ 个格子找最外列，走 $O(H)$ 步，每步最多检查 $n$ 辆连续的车。至多有 $n$ 轮，总时间复杂度为 $O(nH(B+n))$，空间复杂度为 $O(BH)$。

准备空通道时，横向共走至多 $5B+4$ 步，纵向共走至多 $4H+3B+2$ 步。每轮最远要从原点上到顶边、下到最外列旁的底边，再沿该列回到目标行。算上左右各至多 $B+1$ 步的路和进出车列的两步，每轮至多走 $2H+4(B+1)+2$ 步。准备和每一轮都少于 $6(H+B+1)$ 步，因此总步数至多为 $6(n+1)(H+B+1)\le 34578$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    constexpr int B = 30;
    constexpr int low = -B - 1;
    int n, x, y, tx, ty;
    cin >> n >> x >> y >> tx >> ty;
    x -= tx;
    y -= ty;
    const int high = B + n + 2;
    vector<vector<char>> board(2 * B + 3, vector<char>(high - low + 1));
    auto car = [&](int a, int b) -> char& {
        return board[a - low][b - low];
    };
    for (int i = 0; i < n; ++i) {
        int a, b;
        cin >> a >> b;
        car(a - tx, b - ty) = 1;
    }

    auto step = [&](int dx, int dy) {
        x += dx;
        y += dy;
        if (car(x, y)) {
            int a = x, b = y;
            // 中间的格子推过后仍有车，只更新连续段的两端。
            while (car(a, b)) {
                a += dx;
                b += dy;
            }
            car(x, y) = 0;
            if (a != 0 || b != 0) car(a, b) = 1;
        }
        if (dx > 0) cout << "right\n";
        else if (dx < 0) cout << "left\n";
        else if (dy > 0) cout << "up\n";
        else cout << "down\n";
    };
    // 各次调用只沿一个坐标轴移动。
    auto walk = [&](int a, int b) {
        while (x != a) step(x < a ? 1 : -1, 0);
        while (y != b) step(0, y < b ? 1 : -1);
    };

    walk(x, B + 1);
    walk(low, y);
    walk(x, high);
    walk(0, y);
    walk(x, 0);
    walk(x, high);
    walk(low, y);
    walk(x, low);
    walk(0, y);
    walk(x, 0);

    while (true) {
        int left = 0, right = 0;
        for (int a = -B; a <= B; ++a) {
            for (int b = low + 1; b < high; ++b) {
                if (car(a, b)) {
                    left = min(left, a);
                    right = max(right, a);
                    break;
                }
            }
        }
        if (left == 0 && right == 0) break;
        int c = left ? left : right;
        int side = c < 0 ? -1 : 1;
        int outer = c + side;
        walk(0, high);
        walk(outer, high);
        if (!car(c, 0)) {
            bool above = false;
            for (int b = 1; b < high; ++b) {
                if (car(c, b)) above = true;
            }
            if (!above) walk(outer, low);
            walk(c, y);
            while (!car(c, 0)) step(0, above ? -1 : 1);
            walk(outer, y);
        }
        walk(outer, 0);
        walk(0, 0);
    }
}
```
