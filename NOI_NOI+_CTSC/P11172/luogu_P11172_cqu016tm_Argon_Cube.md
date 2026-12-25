Official Solution.

一个巨大找规律做法。如果你不知道结论怎么来的就是找规律找出来的，如果你发现哪种情况没讨论应该是没有这种情况。

发现 $n\leq 3000$ 与 $c\leq 2\times 10^9$ 的数量级差别很大，先考虑能不能构造出超过 $c_{\max}$ 的答案。

考虑如下构造，将 $0$ 放在中间，奇数放在一边，偶数放在另一边，形成一个单谷的数组：$\cdots,7,5,3,1,0,2,4,6,\cdots$

容易发现这样做，若取前 $n$ 个数可以得到的答案是 $f(n)=\begin{cases}\frac 23n^3+\frac 32n^2+\frac 56n&2|n\\\frac 23n^3+\frac 12n^2-\frac 16n&\text{otherwise}\end{cases}$，当 $n=3000$ 时 $c\approx 2.2\times 10^9$，当 $c\leq2\times 10^9$ 时 $n\leq 2883$。

为了方便下文讨论，我们认为一开始未经调整的数列 $a$ 第一个数是 $n-1$，如果不满足该条件将数列翻转即可。

我们考虑找到 $f(n)\geq c$ 的最小的 $n$，并通过交换 $a$ 中数的顺序使得当前的答案 $c_0$ 减小到 $c$。可以找规律发现，每次交换 $n-1$ 与它右边的数，答案减少的量会形成一个以 $3$ 为首项，$2$ 为公差的等差序列。于是我们让 $n-1$ 在不越过 $0$ 且 $c_0\geq c$ 的前提下尽可能移动。

同时也可以发现，此时我们交换 $a_i,a_{i+1}$（要求 $a_{i+1}$ 在 $n-1$ 前面）会使答案减少 $2i+3$。于是我们**在大部分情况下**成功构造出了 $c_0-c<5$ 的序列：除了 $3\leq c_0-c\leq 4$，我们都可以找到一个 $i$ 使得 $0\leq c_0-c-(2i+3)\leq 1$。

进入第一个讨论，我们在刚刚的那一步中可能无法找到合法的 $i$（按刚才的方法算会发现 $a_{i+1}=n-1$），此时若 $c_0-c\leq 4$ 我们就以后处理，否则令 $a_m=n-1$，交换 $a_{m-1},a_{m-2}$ 即可化为 $c_0-c=2$ 的情况处理。

接下来就是对 $c_0-c$ 的 $5$ 种情况讨论：

* $c_0-c=0$，我们找到了一组合法解！

* $c_0-c=1$，我们将 $n-1$ 替换为 $n$ 即可。

* $c_0-c=2$，$a_n\gets a_n-(2-[a_1=n-1])$。

* $c_0-c=3$，
	* 若 $n$ 为奇数：交换 $0$ 和 $1$ 的位置，并将 $a$ 的最后一个数加 $1$。
   * 若 $n$ 为偶数：将 $n-1$ 替换为 $n$，并将 $a$ 的第一个数减 $1$，最后一个数减 $2$。

* $c_0-c=4$，将 $a$ 的最后两个数交换，若 $a_2\neq n-1$ 则需要将 $n-1$ 替换为 $n$。

至于怎么找到这些方案的？想要可控一些的微调只可能是对很大（$n-1,n$）或很小（$0,1,2$）的数进行修改，人工枚举每一种可能的修改方式就找出来了。

我的程序需要特判 $c\in\{0,4,8,14,28,35\}$ 的情况。容易构造这些情况的合法解。

比出题人构造出来的解优一点（最终解的长度更短）。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

using namespace std;

vector<int> vals;

long long maxsum_mex(long long n)
{
    bool flag=!(n&1);
    return ++n>>=1,(flag?(4*n+9)*n+5:(4*n+3)*n-1)*n/6;
}

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int testcnt;
    cin>>testcnt;
    while(testcnt--)
    {
        int targ,cpytarg;
        cin>>targ;
        cpytarg=targ;
        if(!targ)
            vals={1};
        else if(targ==4)
            vals={1,3,0};
        else if(targ==8)
            vals={1,4,0,4};
        else if(targ==14)
            vals={2,5,0,3,1};
        else if(targ==28)
            vals={0,1,2,3,4,5,6};
        else if(targ==35)
            vals={4,2,7,0,3,1,5};
        else
        {
            int cnt=0;
            while(maxsum_mex(++cnt)<targ);
            targ=maxsum_mex(cnt)-targ;
            vals.clear();
            for(int i=0;i<cnt;i++)
                vals.push_back(i<cnt/2?cnt-2+!(cnt&1)-i*2:i-cnt/2<<1);
            if(cnt&1)
                reverse(vals.begin(),vals.end());
            for(int i=1;i<cnt&&vals[i]&&targ>=(i<<1|1);i++)
                swap(vals[i],vals[i-1]),targ-=i<<1|1;
            if(targ>4)
                if(vals[targ-3>>1]==cnt-1)
                    targ-=2,swap(vals[targ-5>>1],vals[targ-3>>1]),targ=2;
                else
                    swap(vals[targ-5>>1],vals[targ-3>>1]),targ=!(targ&1);
            if(targ==1)
                ++*find(vals.begin(),vals.end(),cnt-1);
            else if(targ==2)
                *find(vals.begin(),vals.end(),cnt-2)-=1+(vals[0]!=cnt-1);
            else if(targ==4)
                *find(vals.begin(),vals.end(),cnt-1)+=vals[1]!=cnt-1,swap(vals.back(),vals[vals.size()-2]);
            else if(targ==3)
            {
                auto pos0=find(vals.begin(),vals.end(),0);
                if(cnt&1)
                     ++vals.back(),swap(*pos0,*(pos0+1));
                else
                    ++*find(vals.begin(),vals.end(),cnt-1),--vals[0],vals.back()-=2;
            }
        }
        cout<<vals.size()<<'\n';
        for(int i:vals)
            cout<<i<<' ';
        cout<<'\n';
    }
    return 0;
}
```
