## 前言

一道思维题。[题目传送门](https://www.luogu.com.cn/problem/P11089)。

## 做法

难点在于找出题目的性质。

发现对于 $(x,x+1)$，删除 $x+1$ 后，$x+2$ 也可能被接着删除。因此删除 $x$ 只会对后面的数造成影响。

不妨考虑一个问题，求出原字符串通过删除能得到的最短字符串。

一定要从后往前考虑，根据上面的性质，可以理解为无后效性。如果当前字符 $x$ 无法通过 $x+1$ 删除，则压入栈内，遍历到每一个位置时，不断考察栈顶是否能被删除。简要思考一下发现这样的贪心是对的。

于是 DP 也从后往前考虑，令 $f_i$ 表示后 $i$ 个位置，字典序最小的字符串。同时像上面维护一个栈。

考虑到 $i-1$ 的变化，$i-1$ 这个字符肯定作为首位，此时栈顶有若干个 $x$ 可以被删除，依次考虑。

为了删除 $x$，$i\sim x$ 都必须被删除，因此新字符串的第二个字符是 $f_x$ 的第二个字符。判断它与当前字符串的字典序大小，如果修改更优，则替换为新字符串。

需要注意，无论如何 $x$ 一定要弹出栈，因为它要么更劣，要么被 $f_i$ 代表。对于 $1\sim i-1$，绝对不可能从 $x$ 转移，从 $i-1$ 转移比它更优。

现在只需要维护这些字符串以及比较字典序。

发现只需要维护 $f_i$ 代表的最优字符串 $S$ 即可，因为栈内的 $x$ 肯定在 $f_i$ 里面，它无法被删除。所以比较字典序就是比较 $S$ 与它的一段后缀。

可以先 Hash，然后二分出第一个不同的位置，比较大小即可。如果还是不懂，可以参考代码，时间复杂度 $\mathcal O(n\log n)$。

:::info[code]
```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
typedef unsigned long long ULL;
const int N=5e5+10;
const int T=26;
const int Base=131;

int mp[T][T];
char s[N];
int a[N],k[N],top,idx;
ULL h[N],pw[N];

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

bool check(int x,int y)
{
    int l=1,r=min(x,y),mid;
    if(h[x]-h[x-r]*pw[r]==h[y]-h[y-r]*pw[r]) return x<y;
    while(l<r)
    {
        mid=(l+r)>>1;
        if(h[x]-h[x-mid]*pw[mid]==h[y]-h[y-mid]*pw[mid]) l=mid+1;
        else r=mid;
    }
    l--;
    return a[x-l]<a[y-l];
}

int main()
{
    int n,m;
    read(m,n);  pw[0]=1;
    for(int i=0;i<m;i++)
    {
        scanf("%s",s);
        for(int j=0;j<m;j++) mp[i][j]=s[j]-'0';
    }
    scanf("%s",s+1);
    for(int i=1;i<=n;i++) s[i]-='a';
    for(int i=1;i<=n;i++) pw[i]=pw[i-1]*Base;
    for(int i=n;i>=1;i--)
    {
        while(top&&mp[s[i]][a[k[top]]])
        {
            if(check(k[top]-1,idx)) idx=k[top]-1;
            top--;
        }
        a[++idx]=s[i];
        h[idx]=h[idx-1]*Base+s[i]+'a';
        k[++top]=idx;
    }
    for(int i=idx;i>=1;i--) putchar(a[i]+'a');
    return 0;
}
```
:::

## 后记

参考资料：[题解：P11089 [ROI 2021] 手机游戏 (Day 1)](https://www.luogu.com.cn/article/mfzitr08)。
