[link](https://www.luogu.com.cn/problem/P15632)

# Solution

如果直接正向处理，会有大数处理，有可能要高精度。但是我们可以发现，操作 `B+=B` 等价为 `A/=2` 的高精度版，这样可以去掉高精度。

我们还可以发现，如果保持 $A>B$，那么进行操作 `A+=B`，然后进行 `B+=B`，等价于把 $A \gets \lfloor \frac{A+B}{2} \rfloor$，$\lvert A-B \rvert$ 变成原来的一半。

因为这组操作要求 $A$，$B$ 为奇数，所以要在操作之前把 $A$，$B$ 变为奇数，继续进行操作。

:::info[证明正确性]
如果原来 $A,B$ 已经是奇数且 $A>B$（或 $A<B$），进行了若干次操作后 $A<B$（或 $A>B$），我们称之为一组操作。下面默认 $A>B$。

显然一组操作最劣时 $\lvert A - B \rvert$ 是二的整数次幂，这样就要一直用两次操作来实现 $A \gets \lfloor \frac{A+B}{2} \rfloor$，最后还要一次操作，因为 $\lvert \frac{A - B}{2} \rvert$ 是奇数，要让它是偶数，总共 $\log{(\lvert A - B \rvert)} + 1$ 次操作。

  因为 $\frac{A - B}{2}$ 是整数（因为 $\lvert A - B \rvert$ 是二的整数次幂），显然 $\frac{A + B}{2}$ 也是整数，暴力带进去可以发现 $\frac{B}{2} < A$，两组操作差就小于 $\frac{A+B}{2}$，为了方便，直接让差取 $\frac{A+B}{2}$，不难发现只会进行 $\log (\lvert A - B \rvert)$ 组操作，最大是 $62 \times 63 + 63 = 63^2 = 3969$，显然在每组操作前让 $A,B$ 变为奇数的操作不会超过 $1031$，可以通过。
:::

# Code

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef char ch;
typedef string str;
typedef double db;
typedef __int128 i128;
const ll inf=9e18;
const i128 Inf=1e35;
ll a,b,cnt;
bool fl;
vector<str> vec;
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
  	cin>>a>>b;
    while(a%2==0) a/=2,vec.push_back("B+=B\n");
    while(b%2==0) b/=2,vec.push_back("A+=A\n");
    if(a<b) swap(a,b),fl=1;
    while(a-b>0)
    {
        a+=b;
        vec.push_back((fl?"B+=A\n":"A+=B\n"));
        while(a%2==0)
        {
            a/=2;        
            vec.push_back((fl?"A+=A\n":"B+=B\n"));
        }
        if(a<b) swap(a,b),fl=!fl;
    }
    cout<<vec.size()<<"\n";
    for(str s:vec) cout<<s;
}
```
:::
