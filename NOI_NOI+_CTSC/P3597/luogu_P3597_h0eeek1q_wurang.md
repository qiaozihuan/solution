首先观察数据范围，注意到 $k \le 10^{18}$，需要 $\log$ 级别的算法。不难想到这是一道矩阵快速幂的题目。

边权有 $1$，$2$，$3$ 三种，先考虑边权只为 $1$ 的情况。

通过倍增的思想，考虑转移 $2^x$ 次后，会有多少种路径，记为 $S$。出现 $k \le S$ 时，绝对有解。在 $x$ 过大时，如 $x \ge 65$ 时，即可判定为无解。

然后考虑如何处理边权为 $2$，$3$ 的边，这里可以参考[这道题](https://www.luogu.com.cn/problem/P4159)，的 trick，将一条边拆成几条边权为 $1$ 的边即可，注意此时建立的虚点不能参与路径数量的计算。

此处有一个实现上的细节，由于此题有重边，所以对于一些能够过掉[这道题](https://www.luogu.com.cn/problem/P4159)的建边方法，过不掉这题，我在这里卡了几个小时。

:::success[我在[这道题](https://www.luogu.com.cn/problem/P4159)题中的建边方法在这题中过不了]
```cpp
 for(int i = 1; i <= n; i++)
        for(int j = 1; j <= n; j++)
        {
            cin >> c;
            if(c == '0') continue;
            for(int k = 1; k < c - '0'; k++)
                base.a[i+(k-1)*10][i+k*10] = 1;
            base.a[i+(c-'0'-1)*10][j] = 1;
        }
```
:::


:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

inline int read(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}

const int sz = 130;

struct Matrix
{
    int x, y;
    unsigned int a[sz][sz];
    Matrix(){memset(a, 0, sizeof(a));}

    Matrix operator*(const Matrix &T) const
    {
        Matrix res; 
        res.x = x, res.y = T.y;
        int r;
        for (int i = 0; i <= x; ++i)
            for (int k = 0; k <= T.y; ++k)
            {
                r = a[i][k];
                for (int j = 0; j <= y; ++j)
                    res.a[i][j] = (res.a[i][j] + T.a[k][j] * r);
            }
        return res;
    }

    Matrix operator^(int x) const
    {
        Matrix res, bas;
        for (int i = 0; i < sz; ++i)
            res.a[i][i] = 1;
        for (int i = 0; i < sz; ++i)
            for (int j = 0; j < sz; ++j)
                bas.a[i][j] = a[i][j];
        while (x)
        {
            if (x & 1)
                res = res * bas;
            bas = bas * bas;
            x >>= 1;
        }
        return res;
    }
}mat, base[70];

int ans;
int n, m, k, u, v, w;

signed main()
{
    n = read(), m = read(), k = read();
    mat.x = 1, mat.y = 129;
    base[0].x = 129, base[0].y = 129;
	for(int i=1;i<=n;i++)
		mat.a[0][3*i-2] = base[0].a[3*i-2][0] = base[0].a[3*i-1][3*i-2] = base[0].a[3*i][3*i-1]=1; // 拆边
    base[0].a[0][0] = 1; // 长度小于等于的路径都要计入

    while(m--)
    {
        u = read(), v = read(), w = read();
        base[0].a[3*u-2][3*(v-1)+w] ++; // 拆边
    }

    int i = 1;
    for(; ; i++) 
    {
        base[i] = base[i-1] * base[i-1]; // 倍增
        if((mat * base[i]).a[0][0] - n >= k) break; // 这里要减去n的原因是开始的矩阵可以当作是到每个点时边权为0时的贡献，但不应该被计入答案
        if(i == 64)
        {
            cout << -1;
            return 0;
        }
    }
    for(; i >= 0; i--)
    {
        Matrix tmp = mat * base[i];
        if(tmp.a[0][0] - n < k) mat = tmp, ans += (1ll << i); // 同上
    }
    cout << ans;
    return 0;
}
```
:::
