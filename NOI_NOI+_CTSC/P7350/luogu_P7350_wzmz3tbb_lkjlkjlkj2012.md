### 思路
数据范围写 $\lvert S\rvert\ge50$，可以看出 $50$ 比较特别。同时显然其他长度可以转化为构造长度为 $50$ 的碰撞，考虑长度为 $50$ 时怎么做即可。

很显然哈希碰撞只能考虑 $base$，$mod$ 性质或利用生日悖论暴力。这里没有什么性质，考虑暴力。设 $s=\underbrace{aa\dots a}_{50}$。我们随机枚举两个长为 $50$ 的 $01$ 串 $a$，$b$，计算其哈希。这样，字符串 $t_i=s_i+a_i+b_i$ 的哈希 $hash(t)=hash(s)+hash(a)+hash(b)$，我们希望它等于 $hash(S)$。我们每次随机枚举 $a$，由于 $s$ 已知，我们可以计算出要构造碰撞，$hash(b)$ 应为多少。查 `map` 看之前是否枚举过这个哈希值的 $01$ 串即可。

假设我们枚举了 $N$ 个 $01$ 串，我们可以近似看成制造了 $N^2$ 个随机 $t$。由于每次成功率为 $\frac{1}{mod}$，$mod\le10^9+9$，所以算法效率足够。

### 代码

:::warning[确定查看代码吗？]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,base,mod,pb[200005],alla,sha;
string s;
map<int,bool> mm;
map<int,bitset<50>> mp;
signed main()
{
    ios::sync_with_stdio(0),cin.tie(0);
    mt19937 rdgen(time(0));
    shuffle_order_engine<mt19937,256> rdgen2(rdgen);
    discard_block_engine<shuffle_order_engine<mt19937,256>,256,64> rdgen3(rdgen2);
    uniform_int_distribution<int> rdgen4(0,1);
    cin>>base>>mod;
    cin>>s;
    n=s.length();
    pb[0]=1;
    for(int i=1;i<=n;i++)
        pb[i]=pb[i-1]*base%mod;
    for(int i=0;i<50;i++)
        (alla+=pb[i]*'a'%mod)%=mod,(sha+=pb[i]*s[n-i-1]%mod)%=mod;
    int target=(sha-alla+mod)%mod;
    while(true)
    {
        bitset<50> b;
        int ha=0;
        for(int i=0;i<50;i++)
        {
            b[i]=rdgen4(rdgen3);
            (ha+=b[i]*pb[i]%mod)%=mod;
        }
        mm[ha]=true,mp[ha]=b;
        int gha=(target-ha+mod)%mod;
        if(mm[gha])
        {
            bitset<50> gg=mp[gha];
            for(int i=0;i<n-50;i++)
                cout<<s[i];
            for(int i=49;i>=0;i--)
                cout<<(char)('a'+b[i]+gg[i]);
            break;
        }
    }
}
```
:::
