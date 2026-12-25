$\Large\text{Solution}$

既然是大模拟，那就随便写了。为了简洁方便以及便于调试，一般这种题我们习惯把抽牌和对 $p$ 进行各种运算的操作放到单独的函数里。

看完策略后决定把未被 $\tt{DOUBLE}$ 和被 $\tt{DOUBLE}$ 的情况分为两个函数，但是会出现互相调用的情况，所以我们这么写：

```cpp
void udbd(int pnow, int round, bool start, int ne);//undoubled
void dbd(int pnow, int round, int ne);//doubled
```

然后在下面再写这两个函数，`pnow` 记录当前是谁，`round` 记录当前是第几轮，`start` 表示一轮的开始，`ne` 表示顺逆时针。其实都可以放外面当全局变量。

剩下的就是模拟了。

$\Large\text{Code}$

有点长，折叠一下。

::::success[Code]
```cpp line-numbers
#include <bits/stdc++.h>
//#define int long long
#define x first
#define y second
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair <int, int> pii;
typedef pair <int, pii> piii;
const double PI = acos (-1);
const double eps = 1e-10;
const int N = 3e5 + 10, M = 2e5 + 10;
//const int mod = 1e9 + 7;
//const int mod = 998244353;
int n, m, k, p;
string nm[35];
string ck[35][3];
int num[35][3];
string stk[N];
string s[3] = {"PASS", "TURN", "DOUBLE"};
string s2[5] = {"C", "A", "B", "D", "E"};
string s3[5] = {"D", "B", "A", "C", "E"};//不同情况的优先级
int stn[N], cur;
void udbd(int pnow, int round, bool start, int ne);
void dbd(int pnow, int round, int ne);
int get(int now, string op, int num)
{
    if (op.size () > 1) return -1e9;
    if (op == "A") return now + num;
    if (op == "B") return now - num;
    if (op == "C") return now << 1;
    if (op == "D") return now >> 1;
    if (op == "E") return num;
}//计算用数字卡片后的结果
void change(int pnow, int x)
{
    cur++;
    ck[pnow][x] = stk[cur];
    num[pnow][x] = stn[cur];
}//抽牌
signed main()
{
    cin.tie (0), cout.tie (0);
    ios :: sync_with_stdio (false);
    cin >> n >> m >> k;
    for (int i = 1; i <= n; i++)
    {
        cin >> nm[i];
        for (int j = 0; j < 3; j++)
        {
            string x; cin >> x;
            if (x == "PASS" || x == "TURN" || x == "DOUBLE")
                ck[i][j] = x, num[i][j] = 0;
            else ck[i][j] = x[0], num[i][j] = stoll (x.substr (1));
        }
    }
    for (int i = 1; i <= k; i++)
    {
        string x; cin >> x;
        if (x == "PASS" || x == "TURN" || x == "DOUBLE")
            stk[i] = x, stn[i] = 0;
        else stk[i] = x[0], stn[i] = stoll (x.substr (1));
    }
    udbd (1, 1, 1, 1);//开始
    return 0;
}//Ciallo~(∠·ω<)⌒☆
void udbd(int pnow, int round, bool start, int ne)
{
    if (pnow > n) pnow = 1;
    if (!pnow) pnow = n;//绕了一圈要处理
    if (round > m) exit (0);//结束
    else if (start) p = 0, cout << "Round " << round << ":\n";
    int maxn = -1e9;
    for (int i = 0; i < 3; i++)
    {
        int x = get (p, ck[pnow][i], num[pnow][i]);
        if (x <= 99) maxn = max (maxn, x);
    }
    if (maxn == -1e9)
    {
        int opt = -1;
        for (int i = 0; i < 3; i++)
        {
            bool flag = false;
            for (int j = 0; j < 3; j++)
                if (ck[pnow][j] == s[i])
                    {flag = true, opt = j; break;}
            if (flag) break;
        }
        if (opt == -1)
        {
            cout << nm[pnow] << " lost the game.\n";
            change (pnow, 0);
            change (pnow, 1);
            change (pnow, 2);
            udbd (pnow, round + 1, 1, 1);
        }
        if (ck[pnow][opt] == "PASS")
        {
            cout << nm[pnow] << " used PASS,now p=" << p << ".\n";
            change (pnow, opt);
            udbd (pnow + ne, round, 0, ne);
        }
        else if (ck[pnow][opt] == "TURN")
        {
            cout << nm[pnow] << " used TURN,now p=" << p << ".\n";
            change (pnow, opt);
            udbd (pnow - ne, round, 0, -ne);
        }
        else
        {
            cout << nm[pnow] << " used DOUBLE,now p=" << p << ".\n";
            change (pnow, opt);
            dbd (pnow + ne, round, ne);
        }
    }
    else
    {
        int opt;
        // cout << maxn << "\n";
        // for (int i = 0; i < 3; i++)
        //     cout << ck[pnow][i] << num[pnow][i] << " ";
        // cout << "\n";
        for (int i = 0; i < 5; i++)
        {
            bool flag = false;
            for (int j = 0; j < 3; j++)
                if (ck[pnow][j] == s2[i] && get (p, ck[pnow][j], num[pnow][j]) == maxn)
                    {flag = true, opt = j; break;}
            if (flag) break;
        }
        cout << nm[pnow] << " used " << ck[pnow][opt] << num[pnow][opt] << ",now p=" << (p = maxn) << ".\n";
        change (pnow, opt);
        udbd (pnow + ne, round, 0, ne);
    }
}
void dbd(int pnow, int round, int ne)
{
    if (pnow > n) pnow = 1;
    if (!pnow) pnow = n;
    int opt = -1;
    for (int i = 0; i < 3; i++)
    {
        bool flag = false;
        for (int j = 0; j < 3; j++)
            if (ck[pnow][j] == s[i])
                {flag = true, opt = j; break;}
        if (flag) break;
    }
    if (opt != -1)
    {
        if (ck[pnow][opt] == "PASS")
        {
            cout << nm[pnow] << " used PASS,now p=" << p << ".\n";
            change (pnow, opt);
            dbd (pnow + ne, round, ne);
        }
        else if (ck[pnow][opt] == "TURN")
        {
            cout << nm[pnow] << " used TURN,now p=" << p << ".\n";
            change (pnow, opt);
            dbd (pnow - ne, round, -ne);
        }
        else
        {
            cout << nm[pnow] << " used DOUBLE,now p=" << p << ".\n";
            change (pnow, opt);
            dbd (pnow + ne, round, ne);
        }
    }
    else
    {
        int minn = 1e9;
        for (int i = 0; i < 3; i++)
            minn = min (minn, get (p, ck[pnow][i], num[pnow][i]));
        if (minn > 99)
        {
            cout << nm[pnow] << " lost the game.\n";
            change (pnow, 0);
            change (pnow, 1);
            change (pnow, 2);
            udbd (pnow, round + 1, 1, 1);
        }
        else
        {
            int op;
            for (int i = 0; i < 5; i++)
            {
                bool flag = false;
                for (int j = 0; j < 3; j++)
                    if (ck[pnow][j] == s3[i] && get (p, ck[pnow][j], num[pnow][j]) == minn)
                        {flag = true, op = j; break;}
                if (flag) break;
            }
            cout << nm[pnow] << " used " << ck[pnow][op] << num[pnow][op] << ",now p=" << (p = minn) << ".\n";
            change (pnow, op);
            udbd (pnow, round, 0, ne);
        }
    }
}
```
::::
