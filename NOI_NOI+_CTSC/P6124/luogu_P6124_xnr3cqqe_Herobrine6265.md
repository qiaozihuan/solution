[题目传送门](https://www.luogu.com.cn/problem/P6124)

# 思路

非常好 bfs，使我被紫题吊打

### 为什么是 bfs？
1. 显然如果数字 $k$ 满足题目的要求，那么 $k$ 的后缀一定也满足题目要求；
2. $10^k$ 一定是一个满足条件的数，因为 $10^k=5^k \times 2^k$，所以 $10^k$ 的二进制末尾 $k$ 位一定为 $0$ 且右起第 $k+1$ 位一定是 $1$。

综上所述，我们只需要从已经确定满足题意的数字开始向前面添加 $0/1$ 即可，为了保证数字之间的大小顺序，这里采用 bfs。

不过如果把对同一个数添加 $0$ 和 $1$ 的情况连续的放入搜索队列依然会引起错乱（例如 $00 \rightarrow 000,100$ 时中间的 $001$,$010$,$011$ 三种可能就略过了），解决方法有两种：将添加 $0$ 和 $1$ 的情况分两个队列处理或记录一下操作数，在开始处理加 $0$ 的部分时将加 $1$ 的部分入队，作者在这里采用了第二种方案。

到此为止我们就可以写出一个比较暴力的版本，不过毫无悬念的 TLE 了，因此我们考虑优化。

### 优化

1. 把这个数高精度运算转化为二进制是一个必要步骤，在这块可以考虑专门写一个除 $2$ 的函数来减少运算量；
2. 分析易知若对于满足条件的 $l$ 位数字 $k$ 前想添加 $1\underbrace{000\cdots}_{\text{m 个 0}}$ 后仍然满足题意，则 $k$ 的二进制中右起第 $l+1$ 位到第 $l+1+m+1$ 位均为 $0$，因此可以用一个变量 $cnt$ 来记录当前串前面可以加 $0$ 的数量，其中 $cnt$ 为 $k$ 的二进制串中右起第 $l$ 位前连续的 $0$ 的个数 $-1$，操作时若 $cnt \leqslant 0$ 则不能添加 $0$，若 $cnt<0$ 则不能添加 $1$；当向串前加 $0$ 时 $cnt-1$，加 $1$ 时则重置 $cnt$。

# AC Code
```cpp
#include <cstring>
#include <iostream>
#include <queue>

using namespace std;

const int MAXLEN = 250;

struct BigInt
{
    BigInt(string s = "0") { this->num = s; }

    bool operator!=(BigInt b) { return this->num != b.num; }

    BigInt operator*(BigInt b)
    {
        BigInt a(this->num), ans("");
        if (a.num == "0" || b.num == "0")
            return BigInt("0");
        bool neg = ((a.num[0] == '-') ^ (b.num[0] == '-'));
        if (a.num[0] == '-')
            a.num.erase(0, 1);
        if (b.num[0] == '-')
            b.num.erase(0, 1);
        int len1 = a.num.length(), len2 = b.num.length();
        int c[2 * MAXLEN + 5];
        memset(c, 0, sizeof(c));
        for (int j = 0; j < len2; j++)
        {
            for (int i = 0; i < len1; i++)
            {
                c[i + j] += (a.num[len1 - 1 - i] - '0') * (b.num[len2 - 1 - j] - '0');
                c[i + j + 1] += c[i + j] / 10;
                c[i + j] %= 10;
            }
        }
        for (int i = len1 + len2 + 1; i >= 0; i--)
            ans.num.push_back(c[i] + '0');
        while (ans.num[0] == '0' && ans.num != "0")
            ans.num.erase(0, 1);
        if (neg)
            ans.num = '-' + ans.num;
        return ans;
    }

    string num;
};

BigInt pow2[MAXLEN + 5];
int cnt = 1;

inline BigInt div2(BigInt num)
{
    BigInt ans("");
    int c[MAXLEN + 5];
    memset(c, 0, sizeof(c));
    int len = num.num.length();
    for (int i = 0; i < len; i++)
    {
        if ((num.num[i] - '0') % 2)
            c[i + 1] = 5;
        c[i] += (num.num[i] - '0') / 2;
    }
    if (c[0])
        ans.num = char(c[0] + '0');
    for (int i = 1; i < len; i++)
        ans.num.push_back(char(c[i] + '0'));
    if (ans.num == "")
        ans.num = "0";
    return ans;
}

inline int calc(string dec_str)
{
    int l1 = dec_str.length();
    BigInt dec(dec_str);
    for (int i = 1; i < l1; i++)
        dec = div2(dec);
    if ((dec.num.back() - '0') % 2)
    {
        dec = div2(dec);
        for (int i = 1; true; i++)
        {
            if ((dec.num.back() - '0') % 2)
                return i - 2;
            dec = div2(dec);
        }
    }
    return -114;
}

struct QueueData
{
    string num;
    int cnt;
};

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int n;
    cin >> n;
    queue<QueueData> q, used;
    q.push(QueueData{"0", MAXLEN});
    q.push(QueueData{"1", MAXLEN});
    pow2[cnt] = BigInt("1");
    while (!q.empty())
    {
        QueueData front = q.front();
        q.pop();
        if (cnt == front.num.length())
        {
            cnt++;
            pow2[cnt] = pow2[cnt - 1] * BigInt("2");
            while (!used.empty())
            {
                if (used.front().cnt != -1)
                {
                    QueueData temp = QueueData{'1' + used.front().num, calc('1' + used.front().num)};
                    if (temp.cnt != -114)
                        q.push(temp);
                }
                used.pop();
            }
        }
        if (front.num[0] != '0')
            n--;
        if (!n)
        {
            cout << front.num << endl;
            return 0;
        }
        if (front.cnt > 0)
            q.push(QueueData{'0' + front.num, front.cnt - 1});
        used.push(front);
    }
    return 0;
}
/*
200
1011011011000000

500
11101010111011011000000

1000
11110100000000000000000000000000000000
*/
```
