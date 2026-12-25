
纪念一下第二道 THUPC 大模拟。

写了大概三个小时，调了一上午。

几个坑点：

- 注意连锁反应，所以你可能要写递归。

- 为了更方便，你可能要写 dfs 搜联通块。

- 牌型计分。我认为最大的坑点就是在这，不过也没什么技巧，五层循环就可以了。计分时建议先排序，这样更容易一些。

- 每一轮该清空时就清空。

- 输入的两个数组的操作都要同步进行，觉得不方便可以开一个结构体。

消除时的一个技巧就是新开一个数组先记录下来哪些要删除，然后再统一删除。

我的代码有大量的的注释，删除掉你就可以看到中间变量的输出，希望对你有所帮助。

码风优化，详细解释版本：
```
#include <iostream>
#include <algorithm>
using namespace std;

int n, m, k, q, sum = 0;
int a[55][55], e[55][55];
int mc[3][6] = {0};
int nowgo = 1;

void out() {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++)
            cout << a[i][j] << " ";
        cout << endl;
    }
    cout << endl;
}

int correctmove(int x, int y, int x2, int y2) {
    if (a[x][y] == 0 || a[x2][y2] == 0) return 0;
    if (x < 1 || x > n || x2 < 1 || x2 > n || y < 1 || y > m || y2 < 1 || y2 > m) return 0;
    if (!((x == x2 && abs(y - y2) == 1) || (y == y2 && abs(x - x2) == 1))) return 0;//不合法的全部直接return
    swap(a[x][y], a[x2][y2]);
    int fg = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (a[i][j] != 0 && a[i][j] == a[i + 1][j] && a[i][j] == a[i + 2][j]) {
                fg = 1;
            }
            if (a[i][j] != 0 && a[i][j] == a[i][j + 1] && a[i][j] == a[i][j + 2]) {
                fg = 1;
            }
        }
    }//以上为判断能否产生新的消除
    swap(a[x][y], a[x2][y2]);//刚才只是为了判断，判断完了换回去
    if (fg == 0) return 0;
    else return 1;
}

void falls() { //重力下落
    for (int j = 1; j <= m; j++) {
        for (int i = n - 1; i >= 1; i--) {
            int k = i;
            if (a[k + 1][j] == 0) {
                while (a[k + 1][j] == 0) {//直到下面不是空的才停止下落
                    if (k + 1 > n) break;
                    swap(a[k + 1][j], a[k][j]);
                    swap(e[k + 1][j], e[k][j]);
                    k++;
                }
            }
        }
    }
}

int endg[55][55] = {0}, vis[55][55] = {0};//endg是保存整个这一轮有哪些被消除。vis是防止重复递归连锁反应

void eff(int i, int j, int s) {//特殊效果
    int bj[55][55] = {0};//保存这次反应有哪些格子应该被删除
    int nn = e[i][j];
    if (nn == 1) {
        for (int jj = 1; jj <= m; jj++) bj[i][jj] = 1;
    }
    if (nn == 2) {
        for (int jj = 1; jj <= n; jj++) bj[jj][j] = 1;
    }
    if (nn == 3) {
        for (int jj = 1; jj <= m; jj++) bj[i][jj] = 1;
        for (int jj = 1; jj <= n; jj++) bj[jj][j] = 1;
    }
    if (nn == 4) {
        for (int ii = i - 1; ii <= i + 1; ii++) {
            for (int jj = j - 1; jj <= j + 1; jj++) {
                if (ii >= 1 && ii <= n && jj >= 1 && jj <= m) bj[ii][jj] = 1;
            }
        }
    }
    if (nn == 5) {
        for (int ii = i - 2; ii <= i + 2; ii++) {
            for (int jj = j - 2; jj <= j + 2; jj++) {
                if (ii >= 1 && ii <= n && jj >= 1 && jj <= m) bj[ii][jj] = 1;
            }
        }
    }
    if (nn == 6) {
        for (int ii = 1; ii <= n; ii++) {
            for (int jj = 1; jj <= m; jj++) {
                if (a[i][j] == a[ii][jj]) bj[ii][jj] = 1;
            }
        }
    }
    for (int ii = 1; ii <= n; ii++) {
        for (int jj = 1; jj <= m; jj++) {
            if (bj[ii][jj] == 1) endg[ii][jj] = 1;
        }
    }
    if (nn != 0) {
        for (int ii = 1; ii <= n; ii++) {
            for (int jj = 1; jj <= m; jj++) {
                if (e[ii][jj] != 0 && bj[ii][jj] == 1 && vis[ii][jj] == 0) {
                    vis[ii][jj] = 1;//下次不用递归了
                    eff(ii, jj, s);//接着连锁反应
                }
            }
        }
    } else return;
}

int vis2[55][55] = {0};//搜连通块用
int kll[55][55] = {0};//保存搜连通块时那些应该被搜

int dfs(int i, int j, int n, int m) {
    if (i <= 0 || i > n || j <= 0 || j > m || vis2[i][j] == 1) {
        return 0;
    }
    int area = 1;
    vis2[i][j] = 1;
    if (kll[i + 1][j] == 1 && a[i + 1][j] == a[i][j]) {
        area += dfs(i + 1, j, n, m);
    }
    if (kll[i - 1][j] == 1 && a[i - 1][j] == a[i][j]) {
        area += dfs(i - 1, j, n, m);
    }
    if (kll[i][j + 1] == 1 && a[i][j + 1] == a[i][j]) {
        area += dfs(i, j + 1, n, m);
    }
    if (kll[i][j - 1] == 1 && a[i][j - 1] == a[i][j]) {
        area += dfs(i, j - 1, n, m);
    }
    return area;
}

void play(int step) {
    int kl[55][55] = {0}, fg = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (a[i][j] != 0 && a[i][j] == a[i + 1][j] && a[i][j] == a[i + 2][j]) {
                kl[i][j] = 1, kl[i + 1][j] = 1, kl[i + 2][j] = 1;
                fg = 1;
            }
            if (a[i][j] != 0 && a[i][j] == a[i][j + 1] && a[i][j] == a[i][j + 2]) {
                kl[i][j] = 1, kl[i][j + 1] = 1, kl[i][j + 2] = 1;
                fg = 1;
            }
        }
    }//初步找出能直接被消除的
    for (int i = 0; i < 55; i++) {
        for (int j = 0; j < 55; j++) kll[i][j] = 0;
    }//每次要清空
    for (int i = 1; i <= 54; i++) {
        for (int j = 1; j <= 54; j++) kll[i][j] = kl[i][j];
    }//kl是内部的，kll是外部的（被联通块查找所用）
    for (int i = 0; i < 55; i++) for (int j = 0; j < 55; j++) vis2[i][j] = 0;
    for (int i = 0; i < 55; i++) for (int j = 0; j < 55; j++) endg[i][j] = 0, vis[i][j] = 0;//每轮都要先清空
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (kl[i][j]) {//如果这个能被消除
                eff(i, j, step);//那就去查一下他的特殊效果&连锁反应
                endg[i][j] = 1;//标记为最终可以消除的
            }
        }
    }
    int fff = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (kl[i][j] && vis2[i][j] == 0) {//如果可以被消除并且没访问过
                int gp = dfs(i, j, n, m);//搜到的联通块大小
                if (gp >= 3) {//大于等于3才是有意义的
                    if (fff && step == 1) mc[1][nowgo] = a[i][j], fff = 0;//mc数组存主颜色
                    else if (step == 1) mc[2][nowgo] = a[i][j];
                    sum += (50 * (gp - 3) * (gp - 3));
                }
            }
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (endg[i][j] == 1) {
                sum += (a[i][j] * step);
                a[i][j] = 0, e[i][j] = 0;
            }
        }
    }//最后总结，消除
    falls();//重力落下
    if (fg == 1) play(step + 1);//如果这次还能消除，那就递归下一次
    else {
        sum += ((step - 2) * (step - 2) * 80);//这里减2的原因是递归的时候判断这次不能消除了才会结束，所以真正不能消除了的是上次，额外减1
        return;
    }
}

int js(int aa, int bb, int cc, int dd, int ee) {//计算牌型分
    if (aa == 0 || bb == 0 || cc == 0 || dd == 0 || ee == 0) return 0;//少牌直接return
    int qk[10];
    qk[1] = aa, qk[2] = bb, qk[3] = cc, qk[4] = dd, qk[5] = ee;
    sort(qk + 1, qk + 6);//先排序，判断方便
    aa = qk[1], bb = qk[2], cc = qk[3], dd = qk[4], ee = qk[5];
    int llj = 1, lj = 1;
    for (int i = 2; i <= 5; i++) {
        if (qk[i] == qk[i - 1]) llj++;
        else lj = max(lj, llj), llj = 1;
    }
    lj = max(lj, llj);
    //lj存最大连续子段长
    if (lj == 5)
    {
        return 1000 + aa * 10;
    }
    if (lj == 1)
    {
        return 50 + ee;
    }
    if (lj == 2) {
        if (aa == bb && cc != dd && cc != ee && dd != ee) {
            return 100 + aa * 2;
        }
        if (cc == bb && aa != dd && aa != ee && dd != ee) {
            return 100 + bb * 2;
        }
        if (cc == dd && aa != bb && aa != ee && bb != ee) {
            return 100 + cc * 2;
        }
        if (ee == dd && aa != bb && aa != cc && bb != cc) {
            return 100 + dd * 2;
        }
        if (aa == bb && cc == dd) {
            return 200 + cc * 2 + aa;
        }
        if (aa == bb && dd == ee) {
            return 200 + dd * 2 + aa;
        }
        if (cc == bb && dd == ee) {
            return 200 + dd * 2 + cc;
        }
    }
    if (lj == 3) {
        if (aa == bb && aa == cc && dd != ee) {
            return 300 + cc * 3;
        }
        if (bb == cc && dd == cc && aa != ee) {
            return 300 + cc * 3;
        }
        if (cc == ee && dd == cc && aa != bb) {
            return 300 + cc * 3;
        }
        if (aa == bb && aa == cc && dd == ee) {
            return 500 + cc * 3 + ee;
        }
        if (bb == cc && dd == cc && aa == ee) {
            return 500 + cc * 3 + ee;
        }
        if (cc == ee && dd == cc && aa == bb) {
            return 500 + cc * 3 + aa;
        }
    }
    if (lj == 4) {
        if (aa == dd) {
            return 750 + cc * 5;
        }
        if (bb == ee) {
            return 750 + cc * 5;
        }
    }
    return 0;
    //以上均为常规计算，按规则来就行
}

int main() {
    int ep = 1, cm = 0;//ep存是否全是有效操作，cm存第几次操作
    cin >> n >> m >> k >> q;
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++) cin >> a[i][j];
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++) cin >> e[i][j];
    while (q--) {
        int x, x2, y, y2;
        cin >> x >> y >> x2 >> y2;
        if (correctmove(x, y, x2, y2)) {
            cm++;
            swap(a[x][y], a[x2][y2]);
            swap(e[x][y], e[x2][y2]);

            play(1);
            nowgo++;
            int maxx = 0;

            if (cm == 5) {
                for (int i2 = 1; i2 <= 2; i2++) {
                    for (int i3 = 1; i3 <= 2; i3++) {
                        for (int i4 = 1; i4 <= 2; i4++) {
                            for (int i5 = 1; i5 <= 2; i5++) {
                                for (int i6 = 1; i6 <= 2; i6++) {
                                    maxx = max(maxx, js(mc[i2][1], mc[i3][2], mc[i4][3], mc[i5][4], mc[i6][5]));
                                }
                            }
                        }
                    }
                }//五层循环算最大分
                sum += maxx;
                for (int i = 1; i <= 5; i++) mc[1][i] = 0;
                for (int i = 1; i <= 5; i++) mc[2][i] = 0;

                cm = 0;
                nowgo = 1;
                //每五个一循环，循环完了全部清空
            }
        } else ep = 0;//有不合法的那一千的加分就没有了
    }
    int ffg = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (a[i][j] != 0) ffg = 0;//有没清空的终局分就没了
        }
    }
    sum += (ep * 1000 + ffg * 10000);//加上终局分
    cout << sum;
    return 0;
}

```

加输出中间变量版：

[https://www.luogu.com.cn/paste/ba3boybm](https://www.luogu.com.cn/paste/ba3boybm)
