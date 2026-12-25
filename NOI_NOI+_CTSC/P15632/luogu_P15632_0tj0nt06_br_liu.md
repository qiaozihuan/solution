## 思路

### 构造

~~注意到这道题还挺水的。~~

注意到题意挺好理解的，就是有四种操作：$a\gets 2a,a\gets a+b,b\gets 2b,b\gets a+b$。

注意到 $a,b$ 和 $k_a=k\times a,k_b=k\times b(k\in Z^+)$ 是等价的。因为这里的运算都是一次的，即不会出现 $a^n,b^n(r\ne 1)$ 或常数项。所以若以后每一次都对 $a,b$ 和 $k_a,k_b$ 进行同样的操作，一直都有 $k_a=k\times a,k_b=k\times b$。

注意到这四个操作都是使得数越来越大，但是有了这条规则就可以使得数的等效越来越小。

注意到 $a,b$ 和 $2a,2b$ 是等价的，所以 $a\gets 2a$ 在 $b$ 是偶数的时候与 $b\gets \frac{b}{2}$ 是等价的，$b\gets 2b$ 同理。而 $a\gets a+b$ 和 $b\gets a+b$ 可以保证在 $a,b$ 都是奇数时创造出偶数并保证使得 $a,b$ 变小，因为如此就可以使得 $a,b$ 中较大的那一个变成 $\frac{a+b}{2}$。

注意到我们其实已经推出来该怎么操作了，如下。

1. 如果 $a=b$ 立即跳出循环。
2. 如果 $a,b$ 都是偶数，不用进行任何操作，直接等效 $a\gets \frac{a}{2},b\gets \frac{b}{2}$。
3. 如果 $a$ 是偶数，$b$ 是奇数，进行 `B+=B` 的操作，等效 $a\gets \frac{a}{2}$。
4. 如果 $b$ 是偶数，$a$ 是奇数，进行 `A+=A` 的操作，等效 $b\gets \frac{b}{2}$。
5. 如果 $a,b$ 都是奇数且 $a$ 更大，进行 `A+=B` 的操作后进行 `B+=B` 的操作，等效 $a\gets \frac{a+b}{2}$。
6. 如果 $a,b$ 都是奇数且 $b$ 更大，进行 `B+=A` 的操作后进行 `A+=A` 的操作，等效 $b\gets \frac{a+b}{2}$。

### 证明

注意到规则 5 和规则 6 每次执行消耗两个操作次数，是效率最高的。所以我们应尽量使执行完后仍是双奇数。以操作 6 为例，也就是使得 $\frac{b-a}{2}$ 是偶数，且使得 $\frac{b-a}{2}$ 含有 $2$ 的因子尽量多，还要小于 $10^{18}$，且 $a,b$ 要尽量大。$a-b=2^{58}$ 就比较好。

在反复执行完规则 5 和规则 6 后应该是 $a,a+1$。由于 $a$ 是奇数，所以 $a+1$ 是偶数。下一步便是 $a,\frac{a+1}{2}$ 而且还要保证 $a-\frac{a+1}{2}=\frac{a-1}{2}$ 含有 $2$ 的因子尽量多，满足这个条件的只有 $a=2^{59}+1$，那么 $b=a=3\times2^{58}+1$。

而数据 `576460752303423487 864691128455135231` 在这种构造下的步数为 $3601<5000$。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int c[5005];
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int a,b,cnt=0;
    cin>>a>>b;
    while(!(a&1)&&!(b&1))
    {
        a/=2;
        b/=2;
    }
    while(a!=b)
    {
        cnt++;
        if((a&1)&&(b&1))
        {
            if(b>a)
            {
                b=(a+b);
                c[cnt]=1;
                cnt++;
                b/=2;
                c[cnt]=3;
            }
            else
            {
                a=(a+b);
                c[cnt]=2;
                cnt++;
                a/=2;
                c[cnt]=4;
            }
        }
        else if(a&1)
        {
            b/=2;
            c[cnt]=3;
        }
        else
        {
            a/=2;
            c[cnt]=4;
        }
    }
    cout<<cnt<<'\n';
    for(int i=1;i<=cnt;i++)
    {
        if(c[i]==1)cout<<"B+=A\n";
        else if(c[i]==2)cout<<"A+=B\n";
        else if(c[i]==3)cout<<"A+=A\n";
        else cout<<"B+=B\n";
    }
}
```

[AC 记录](https://www.luogu.com.cn/record/304330584)

感谢 @[Shellchen](https://www.luogu.com.cn/user/935896) 提醒我给出证明，~~你让我又写了一个半小时~~。

如果有任何疑问可以私信我，我会尽其所能地解答。
