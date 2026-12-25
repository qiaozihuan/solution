# P10634 BZOJ2372 music

提供一种不使用 hash 的做法。

## 题目大意

**定义**两个长度相等的数组**等价**当且仅当每个元素的**相对位置**相同
，形式化的说：$\forall i,j\in[1,l], a_{i} < a_{j}\wedge b_{i}< b_{j}$ 或 $ a_{i} = a_{j}\wedge b_{i}= b_{j}$ 或 $a_{i} > a_{j}\wedge b_{i}> b_{j}$ 。

给两个数组 $A,B$，问 $A$ 的**子串**中与 $B$ **等价**的有多少个，并给出起始位置。

## 题目分析

直接暴力地进行判断是 $O(n^{3})$，显然无法通过。

仔细观察题目不难发现一个性质：如果一个数组中有一些数字相同，那么在和它等价的数组中，**这些位置也一定是相同的**，并且由于 $s\le 26$，所以可以记录在 $B$ 中有哪些位置相同，并枚举左端点
，判断这些位置是否在 $A$ 中是否相同，之后问题就转化为了**对最多 26 个数字的判断 (只要判断第一次出现时)**，从小到大处理即可。但这样做最坏情况是 $O(n^{2})$ 的，虽然很难卡掉，但还是会 TLE 一个点。

思考刚才的操作，我们先保证在 $B$ 中相同的位置在 $A$ 中也相同，再判断每个数字第一次出现时的位置（这已经保证了之后都满足条件），显然可以发现，第一个步骤会**重复处理很多位置**，可以尝试优化，不难发现第一步很像是一种特殊的匹配，只是匹配方式不是直接相等，而是**上一个与当前位置的数一样的数的位置相同**（~~有点绕~~），这就可以尝试字符串匹配算法，也就是 KMP（严谨点应该叫广义 KMP，但实际上差不多）来解决。

我们只需要修改 KMP 判断两个字符相同的代码，就可以实现我们需要的效果，只要在最大公共前后缀为 $m$ 时，像原来一样判断每个数第一次出现的位置即可，复杂度为 $O(ns)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int n, m, nxt[N][27], s, nxt2[N][27], km[N], km2[N], x[27], a[N], b[N];
vector<int> ans;
int read()
{
    char ch = getchar();
    int f = 0;
    while (!isdigit(ch))
        ch = getchar();
    while (isdigit(ch))
        f = f * 10 + ch - '0', ch = getchar();
    return f;
}
void write(int p)
{
    if (p > 9)
        write(p / 10);
    putchar(p % 10 + '0');
}
void cl()
{
    n = read();
    m = read();
    s = read();
    for (int i = 1; i <= n; i++)
        a[i] = read();
    for (int i = 1; i <= m; i++)
        b[i] = read();
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= s; j++) {
            nxt[i][j] = x[j];
        }
        x[a[i]] = i;
    }
    memset(x, 0, sizeof(x));
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= s; j++) {
            nxt2[i][j] = x[j];
        }
        x[b[i]] = i;
    }
    for (int i = 2; i <= m; i++) { // 这里直接把两个数组分开跑KMP
        int nw = km[i - 1];
        while (nw && (nxt2[i][b[i]] >= i - (nw + 1) + 1 ? nxt2[i][b[i]] - (i - (nw + 1)) : 0) != nxt2[nw + 1][b[nw + 1]])
            nw = km[nw]; // 这里的代码比较绕，可以结合KMP的普通代码以及样例来理解，简而言之其实就是判断上一个为该数字的位置是否相同
        if ((nxt2[i][b[i]] >= i - (nw + 1) + 1 ? nxt2[i][b[i]] - (i - (nw + 1)) : 0) == nxt2[nw + 1][b[nw + 1]])
            nw++;
        km[i] = nw;
    }
    for (int i = 1; i <= n; i++) {
        int nw = km2[i - 1];
        while (nw == m || (nw && ((nxt[i][a[i]] >= i - (nw + 1) + 1 ? nxt[i][a[i]] - (i - (nw + 1)) : 0) != nxt2[nw + 1][b[nw + 1]])))
            nw = km[nw];
        if ((nxt[i][a[i]] >= i - (nw + 1) + 1 ? nxt[i][a[i]] - (i - (nw + 1)) : 0) == nxt2[nw + 1][b[nw + 1]])
            nw++;
        km2[i] = nw;
        if (nw == m) { // 判断每个数第一次出现的位置
            int k = 1, lst = 0;
            for (int j = 1; j <= s; j++) {
                if (!x[j])
                    continue;
                if (lst && a[x[lst] + i - m] >= a[x[j] + i - m]) {
                    k = 0;
                    break;
                }
                lst = j;
            }
            if (k) {
                ans.push_back(i - m + 1);
            }
        }
    }
}
int main()
{
    cl();
    write(ans.size());
    putchar('\n');
    for (auto i : ans)
        write(i), putchar('\n');
    return 0;
}
```
