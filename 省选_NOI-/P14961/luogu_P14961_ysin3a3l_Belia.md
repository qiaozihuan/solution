~~震惊！这位名叫 Belia 的蒟蒻居然场切了 T4！！！~~

感觉这场比赛几乎都是构造题，所以直接上思路吧。

Update on 2026/1/6：证明了一下“则对于所有 $k$，必须满足 $h_k\ge c_k-1+s_k$。”。

### 思路

我们设 $b_i=a_i\oplus a_{i+1}$（$1\le i<n$）。则每次操作 $i$ 等价于：

$b_{i-1}\gets b_{i-1}\oplus b_i$

$b_i\gets b_i$

$b_{i+1}\gets b_{i+1}\oplus b_i$

实际上操作可以看作用 $b_i$ 去异或其相邻的 $b_{i-1}$ 或 $b_{i+1}$。则问题就转化为：我们可以通过一系列操作，将某个 $b_i$ 移动到其他位置并同时影响相邻的 $b$。

接着我们对每个二进制位 $k$，设：

1. $c_k$：$b$ 中最高位为 $k$ 的数量

2. $h_k$：最高位 $> k$ 且第 $k$ 位为 $1$ 的 $b$ 的数量

3. $s_k$：$a_1$ 的第 $k$ 位

我们设差分 $b_i = a_i \oplus a_{i+1}$。操作可交换相邻 $b$。  
要求 $a_i \le a_{i+1}$ 可逐位分析：对每个 $b_i$（最高位 $k$），其前缀 $p_i$ 在 $k$ 位须等于 $a_1$ 的 $k$ 位 $s_k$。  
这产生 $c_k$ 个约束，等价于 $c_k-1$ 个间隔内 $b$ 的 $k$ 位异或为 $0$。  
仅最高位 $>k$ 且 $k$ 位为 $1$ 的 $b$ 可调整奇偶，设其数量为 $h_k$。  
为满足所有间隔及首个前缀奇偶 $s_k$，需 $h_k \ge c_k-1 + s_k$。

则对于所有 $k$，必须满足 $h_k\ge c_k-1+s_k$。

到这里，就做完啦。~~什么鬼我居然做出来了！~~

时间复杂度为 $O(n \cdot w)$，其中 $w=60$ 是二进制位数。

### 代码：
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long//#define ll long long你值得拥有
using namespace std;
const int maxn=5e5+5,maxb=60;
ll t,n,a[maxn],cnt_msb[maxb],h[maxb],s;
void solve()
{
    memset(cnt_msb,0,sizeof(cnt_msb)),memset(h,0,sizeof(h));
    for(ll i=1;i<n;i++)
    {
        ll d=a[i]^a[i+1];
        if(d==0)
		continue;
        ll msb=63-__builtin_clzll(d);
        cnt_msb[msb]++;
        for(ll k=0;k<msb;k++)
        if((d>>k)&1)
        h[k]++;
    }
    for(ll k=0;k<maxb;k++)
    {
        if(cnt_msb[k]==0)
		continue;
        ll need=cnt_msb[k]-1+((s>>k)&1);
        if(h[k]<need)
        {
            cout<<"NO\n";
            return;
        }
    }
    cout<<"YES\n";
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);//cincout加速代码
    cin>>t;
    while(t--)
    {
        cin>>n;
        for(ll i=1;i<=n;i++)
        cin>>a[i];
        s=a[1],solve();
    }
    return 0;
}
```
