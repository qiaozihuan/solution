神秘好题。讲一下官方题解做法。

我们希望有一个比较「万能」的输出序列 $P_3$，使得我们只要输出其一段前缀就可以将数归零。

长度为 $1$ 的时候，显然为 $P_0=\{\tt1\}$。

长度为 $2$ 的时候，考虑一下如何处理。

- 首先我们除去 $\tt 11$，即加入 $\tt 11$。
- 然后考虑 $\tt 10,01$ 要怎么办，那我们发现，上面的那个异或后仍然是 $\tt 10,01$。  
  如果我们这次加入 $\tt 10$，那么结果就会变成 $\tt 00$ 或 $\tt 11$。前面那个 $\tt 00$ 是我们想要的。
- 至于最后的那个 $\tt 11$，我们再加入一次 $11$ 不就好了吗？

故序列为 $P_1=\{\tt 11,10,11\}$。

考虑长度为 $4$，或者更大的 $2^k(k>1)$ 的时候要怎么办。

首先，如果存储的数的前 $2^{k-1}$ 和后 $2^{k-1}$ 位相同，那这是好的。由于循环移位对前后无影响，所以我们直接将 $P_{k-1}$ 的每个元素数位上复制一下即可。

那如果不是的话，我们可以先对前 $2^{k-1}$ 位异或一下 $P_{k-1}$ 的第一项，然后再做以上的事情，如果发现还是不行的话就继续异或 $P_{k-1}$ 的下一项，做以上操作，以此类推，最后总能让前 $2^{k-1}$ 位和后 $2^{k-1}$ 位相同，最后使得其变为 $2^k$ 个 $\tt 0$。

总操作次数是 $2^8-1=255<300$。

```cpp
#include<bits/stdc++.h>
#define N 105
#define ll long long
#define mod 
using namespace std;

vector<string>vec;

vector<string>gen(int dep)
{
    if(!dep) return {"1"};
    auto vec=gen(dep-1),v0=vec,v1=vec;
    for(auto &i:v0) i+=string(i.size(),'0');
    for(auto &i:v1) i+=i;
    vector<string>res=v1;
    for(auto &i:v0)
    {
        res.push_back(i);
        for(auto &j:v1) res.push_back(j);
    }
    return res;
}

void sol()
{
    for(auto i:vec)
    {
        cout<<i<<endl;
        int n;
        cin>>n;
        if(!n) return;
    }
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    // ios::sync_with_stdio(0);
    // cin.tie(0);
    // cout.tie(0);
    int t;
    cin>>t;
    vec=gen(3);
    while(t--) sol();
    return 0;
}
```
