# 题目大意

给你 $n$ 组向量，在每一组向量中选取一个，让后求加起来后最大的长度。

# 思路

**关键结论**：能够成为答案的点一定在凸包上。

具体的，对于每一组向量，我们用 `Andrew` 算法建一个凸包，不会 `Andrew` 的详见 [这里](https://www.cnblogs.com/RioTian/p/13714244.html)。

然后，我们在建完每一组凸包之后，用一个数组将每两个点之间的位移量存下来，对这个数组 [极角排序]([计算几何——极角排序-CSDN博客](https://blog.csdn.net/qq_44691917/article/details/105264091))。然后再求一个闵可夫斯基和即可，实际上就是，在求完每一个凸包之后，用一个向量 $fr$，再按每个凸包的第一个点的横纵坐标位移，之后再统计答案。其他的详见代码。
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;

const int MAXN = 2e05 + 7;

#define gc getchar //卡常用

#define int long long

int n, g;

struct Node {
    int x, y;
    friend Node operator-(Node a, Node b)
    {
        return Node{a.x - b.x, a.y - b.y};
    }
    friend Node operator+(Node a, Node b)
    {
        return Node{a.x + b.x, a.y + b.y};
    }
} Num[MAXN];

int stck[MAXN];

Node fr = {0, 0};

int ans;

int st;

bool bz[MAXN];

Node mv[MAXN];

int cnt;

template <class T> int mymax(T x, T y)
{
    return x > y ? x : y;
}

int cross(Node a, Node b) //叉积
{
    return a.x * b.y - a.y * b.x;
}

int dis(Node x)
{
    return x.x * x.x + x.y * x.y;
}

bool cmp_a(Node a, Node b)
{
    return a.x == b.x ? a.y < b.y : a.x < b.x;
}

template <class T> void read(T &x)
{
    x = 0;
    T f = 1;
    char ch = gc();
    while(!(ch >= '0' and ch <= '9'))
    {
        if(ch == '-')
            f = -f;
        ch = gc();
    }
    while(ch >= '0' and ch <= '9')
    {
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = gc();
    }
    return (void) (x = x * f);
}

template <class T> void write(T x)
{
    if(x < 0)
        x = -x, putchar('-');
    if(x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
    return ;
}

bool pd(Node a)
{
    if(a.x > 0)
        return true;
    else if(a.x == 0 and a.y > 0)
        return true;
    return false;
}

bool cmp(Node a, Node b)
{
    if(pd(a) == pd(b))
        return cross(a, b) > 0;
    return pd(a) == 1;
}

void Andrew()
{
    sort(Num + 1, Num + g + 1, cmp_a);
    st = 0;
    stck[++st] = 1;
    for(int i = 1; i <= g; i++)
        bz[i] = false;
    for(int i = 2; i <= g; i++) //down
    {
        while(st >= 2 and cross(Num[stck[st]] - Num[stck[st - 1]], Num[i] - Num[stck[st]]) <= 0)
        {
            bz[stck[st--]] = false;
        }
        stck[++st] = i;
        bz[i] = true;
    }
    int down = st;
    for(int i = g - 1; i >= 1; i--) //up
    {
        if(!bz[i])
        {
            while(st > down and cross(Num[stck[st]] - Num[stck[st - 1]], Num[i] - Num[stck[st]]) <= 0)
            {
                bz[stck[st--]] = false;
            }
            stck[++st] = i;
            bz[i] = true;
        }
    }
    for(int i = 1; i <= st; i++)
    {
        if(i == 1)
            fr = fr + Num[stck[i]];
        else
            mv[++cnt] = Num[stck[i]] - Num[stck[i - 1]];
    }
    return ;
}

signed main()
{
	// //freopen("multiple.in", "r", stdin);
	// //freopen("multiple.out", "w", stdout);
    read(n);

    for(int i = 1; i <= n; i++)
    {
        read(g);
        for(int j = 1; j <= g; j++)
        {
            read(Num[j].x), read(Num[j].y);
        }
        Andrew();
    }

    sort(mv + 1, mv + cnt + 1, cmp);

    for(int i = 1; i <= cnt; i++)
    {
        ans = mymax(ans, dis(fr));
        fr = fr + mv[i];
    }

    printf("%lld", ans);

    return 0;
}
/*
1
10
1 2
2 4
2 6
3 5
5 2
1 3
7 4
6 5
10 9
8 4

*/
```
