## 题意

给定 $n$，初始序列 $a_i=i(1\le i\le n)$，可以进行不超过 $10$ 次操作，选取序列中一个数 $x(x>1)$，使其 $x\to \varphi(x)$，要求最终序列异或和为 $0$。

实际上有不超过 $4$ 次操作的确定性做法。

## 做法

当 $n=1$ 时，无解。

我们希望选取若干个数进行操作使得变化量恰好为原序列的异或和。

当 $n\equiv3\pmod{4}$ 时，原序列异或和为 $0$，无需操作。

当 $n\equiv1\pmod{4}$ 时，原序列异或和为 $1$，操作一次 $3$ 即可（变化量 $3\oplus\varphi(3)=3\oplus2=1$）。

我们首先考虑如何用若干次操作使得变化量恰好为某个值 $m$。

我们考虑欧拉函数是一个积性函数，所以对于**奇数** $a$，$\varphi(2a)=\varphi(2)\varphi(a)=\varphi(a)$。对 $a$ 和 $2a$ 各进行一次操作，变化量为 $a\oplus2a\oplus\varphi(a)\oplus\varphi(2a)=a\oplus2a$。我们希望找出一个奇数 $a$ 使得 $a\oplus2a=m$。

我们从二进制的角度看一下 $a\oplus2a=m$，这相当于 $a$ 的第 $i$ 位是 $m$ 的前 $i$ 位的异或和，这个东西手玩一下就可以证明。

但是当 $2a>n$ 时是不可行的，我们记 $h=\lfloor\log_2{n}\rfloor$，我们操作一次 $2^h$，由于 $\varphi(2^h)=2^{h-1}$，所以变化量为 $2^h\oplus2^{h-1}$，此时我们可以将 $a$ 的第 $h-1$ 位翻转，也就是 $a\to a\oplus2^{h-1}$，$a\oplus2a$ 的变化量刚好和上面相同。可以证明，原始的 $a$ 的最高位是第 $h-1$ 位，于是调整后 $2a\le n$。

上面构造出来的 $m$ 需要满足 $m$ 是奇数并且 $\operatorname{popcount}(m)$ 为偶数，前者显然，后者是要让所有二进制位异或和为 $0$ 使得 $a$ 能够正常构造。

当 $n\equiv0\pmod{4}$ 时，需要的变化量是 $n$，若 $\operatorname{popcount}(n)\equiv1\pmod{2}$，我们令 $m=n\oplus1$，并额外对 $3$ 进行一次操作（变化量 $3\oplus\varphi(3)=3\oplus2=1$），反之，令 $m=n\oplus3$，并额外对 $2$ 进行一次操作（变化量 $2\oplus\varphi(2)=2\oplus1=3$）。

当 $n\equiv2\pmod{4}$ 时，需要的变化量是 $n+1$，若 $\operatorname{popcount}(n+1)\equiv1\pmod{2}$。我们令 $m=(n+1)\oplus4$，并额外对 $6$ 进行一次操作（变化量 $6\oplus\varphi(6)=6\oplus2=4$），反之，令 $m=n+1$，无需进行额外操作。

在上述过程中，我们认为每个数最多被操作一次，所以出现偶数次的应该忽略。

综合上述内容，我们可以在 $4$ 次操作内构造一组合法解。

单组时间复杂度 $O(\log n)$。

## 实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;cin>>T;
    while(T--)
    {
        ll n;cin>>n;
        if(n==1) cout<<"-1\n";
        else if(n%4==3) cout<<"0\n";
        else if(n%4==1) cout<<"1\n3\n";
        else
        {
            vector<ll>ans;
            ll req=0,x=0;
            if(n%4==0)
            {
                if(__builtin_popcountll(n)&1) req=n+1,x=3;
                else req=n+3,x=2;
            }
            else
            {
                if(__builtin_popcountll(n+1)&1) req=(n+1)^4,x=6;
                else req=n+1;
            }
            if(x) ans.push_back(x);
            int h=63-__builtin_clzll(n);
            ll val=0,cnt=0;
            for(int i=0;req>>i;i++)
                if((cnt+=(req>>i)&1)&1) val|=1ll<<i;
            if(val*2>n)
            {
                ans.push_back(1ll<<h);
                val^=(1ll<<h-1);
            }
            ans.push_back(val),ans.push_back(val<<1);
            sort(ans.begin(),ans.end());
            if(!ans.empty()&&ans.front()==1) ans.erase(ans.begin());
            for(int i=1;i<ans.size();i++)
                if(ans[i]==ans[i-1]) ans.erase(ans.begin()+i),ans.erase(ans.begin()+i-1);
            cout<<ans.size()<<"\n";
            for(int i=0;i<ans.size();i++)
                cout<<ans[i]<<" \n"[i==ans.size()-1];
        }
    }
}
```
:::
