### 前言

钅市後入——没有 `setprecision(5)` 先后 WA 60、WA 72，提交 23 次，重构 268 行大份 1 次，耗时 2.5 小时。

希望能帮到各位，请多指教谢谢喵。

### 思路

NP-hard。

考虑怎么生成 $x$。我的想法是【基于集合中元素差值的约数】或者【直接覆盖一个元素】，检查当前 $x$ 的合法性并去重。

再考虑怎么高效验证答案的正确性。注意到 $K \le 50$，我们用二进制数的每一位分别表示 $x$ 所能覆盖的初始集合的数，那么使所有 $x$ 合法并按位或后每一位都是 $1$ 即可。

然后随机化。每次随机打乱【候选 $x$】的顺序，贪心选择【能覆盖最多未覆盖元素】的 $x$，选择后尝试移除已有的冗余 $x$。

### 代码

:::info[P7546.cpp]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int REC_EPS = 1e5;
const int MAXK = 50 + 5;
const int MAXCAND = 1e4 + 5;
const int MAXDIV = 1e3 + 5;
const int GRD = 2e4;

int k, a, b, s[MAXK];
int cand[MAXCAND], cov[MAXCAND], cd = 0;

void GetSet(int x, int* ret, int& ii)
{
    ii = 0;
    if (x == 0) return ;
    int ll = (a + x - 1) / x, rr = b / x;
    for (int k = ll; k <= rr; k++)
    {
        ret[ii++] = k * x;
    }
}

void GetDivisors(int x, int* ret, int& ii)
{
    ii = 0;
    if (x == 0) return ;
    for (int i = 1; i <= sqrt(x); i++)
    {
        if (x % i == 0)
        {
            ret[ii++] = i;
            if (x / i != i)
            {
                ret[ii++] = x / i;
            }
        }
    }
}

bool CheckLegiti(int x)
{
    if (x == 0) return false;
    int ll = (a + x - 1) / x, rr = b / x;
    if (rr - ll + 1 > k) return false;

    int t[MAXK], ii;
    GetSet(x, t, ii);
    for (int i = 0; i < ii; i++)
    {
        bool flag = false;
        for (int j = 0; j < k; j++)
        {
            if (s[j] == t[i])
            {
                flag = true;
                break;
            }
        }
        if (!flag) return false;
    }
    return true;
}

int GetCover(int x)
{
    int ret = 0;
    int t[MAXK], ii;
    GetSet(x, t, ii);
    for (int i = 0; i < ii; i++)
    {
        for (int j = 0; j < k; j++)
        {
            if (s[j] == t[i])
            {
                ret |= (1ll << j);
                break;
            }
        }
    }
    return ret;
}

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);

    srand(time(NULL));
    srand(rand() + 20090219);

    cin >> k;
    double A, B;
    cin >> A >> B;
    a = (int)round(A * REC_EPS), b = (int)round(B * REC_EPS);

    for (int i = 0; i < k; i++)
    {
        double V;
        cin >> V;
        s[i] = (int)round(V * REC_EPS);
    }

    for (int i = 0; i < k; i++)
    {
        if (s[i] * 2 > b)
        {
            if (CheckLegiti(s[i]))
            {
                cand[cd++] = s[i];
            }
        }
    }

    int divi[MAXDIV], dv;
    for (int i = 0; i < k; i++)
    {
        for (int j = i + 1; j < k; j++)
        {
            int dif = s[j] - s[i];
            if (dif == 0) continue;
            GetDivisors(dif, divi, dv);
            for (int _ = 0; _ < dv; _++)
            {
                int ii = divi[_];
                if (ii < 1 || ii > b) continue;
                if (CheckLegiti(ii))
                {
                    cand[cd++] = ii;
                }
            }
        }
    }

    bool leg[MAXCAND];
    for (int i = 0; i < cd; i++)
    {
        leg[i] = true;
    }
    for (int i = 0; i < cd; i++)
    {
        if (!leg[i]) continue;
        for (int j = i + 1; j < cd; j++)
        {
            if (cand[i] == cand[j]) leg[j] = false;
        }
    }

    int n_cd = 0;
    for (int i = 0; i < cd; i++)
    {
        if (leg[i])
        {
            cand[n_cd++] = cand[i];
        }
    }
    cd = n_cd;

    for (int i = 0; i < cd; i++)
    {
        cov[i] = GetCover(cand[i]);
    }

    n_cd = 0;
    for (int i = 0; i < cd; i++)
    {
        if (cov[i] != 0)
        {
            cand[n_cd] = cand[i];
            cov[n_cd++] = cov[i];
        }
    }
    cd = n_cd;

    int f_cov = (1ll << k) - 1;
    int b_amt = k + 1, b_sol[MAXK], b_sl = 0;
    for (int G = 1; G <= min(GRD, cd * 10); G++)
    {
        for (int i = cd - 1; i > 0; i--)
        {
            int _ = rand() % (i + 1);
            swap(cand[i], cand[_]);
            swap(cov[i], cov[_]);
        }
        int cur_cov = 0, cur_sol[MAXK], cur_sl = 0;
        bool vis[MAXCAND] = {false};
        while (cur_cov != f_cov)
        {
            int b_i = -1, b_n_cov = 0, b_n_amt = 0;
            for (int i = 0; i < cd; i++)
            {
                if (vis[i]) continue;
                int n_cov = cur_cov | cov[i];
                if (n_cov == cur_cov) continue;
                int cmp = __builtin_popcountll(n_cov & ~cur_cov);
                if (cmp > b_n_amt)
                {
                    b_n_amt = cmp;
                    b_n_cov = n_cov;
                    b_i = i;
                }
            }
            if (b_i == -1) break;

            vis[b_i] = true;
            cur_sol[cur_sl++] = cand[b_i];
            cur_cov = b_n_cov;

            for (int i = cur_sl - 1; i >= 0; i--)
            {
                int t_cov = 0;
                for (int j = 0; j < cur_sl; j++)
                {
                    if (j != i)
                    {
                        for (int _ = 0; _ < cd; _++)
                        {
                            if (cand[_] == cur_sol[j])
                            {
                                t_cov |= cov[_];
                                break;
                            }
                        }
                    }
                }

                if (t_cov == f_cov)
                {
                    for (int j = i; j < cur_sl - 1; j++)
                    {
                        cur_sol[j] = cur_sol[j + 1];
                    }
                    cur_sl--;
                }
            }
        }

        if (cur_cov == f_cov && cur_sl < b_amt)
        {
            b_amt = cur_sl;
            b_sl = cur_sl;
            for (int i = 0; i < cur_sl; i++)
            {
                b_sol[i] = cur_sol[i];
            }
        }

        if (b_amt == 1) break;
    }

    for (int i = 0; i < b_sl; i++)
    {
        double ii = b_sol[i] / (double)REC_EPS;
        cout << fixed << setprecision(5) << ii << '\n';
    }


    return 0;
}

```
:::
