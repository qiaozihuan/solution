你首先考虑无界单词的定义：一个字符串没有 Border。然后考虑定义长度为 $n$ 的无界单词数量为 $f_n$，你发现有一个转移。因为长度为奇数无法转移出新 Border，所以有转移 $f_n=f_{n-1} \times 2$。然后偶数长度可以构造出，所以有一半长度的方案都会匹配出来，有转移 $f_n=f_{n-1}\times 2-f_{\lfloor\frac{n}{2}\rfloor}$。这样就可以算出第一问。之后考虑构造第二问。我们发现这个东西可以转化为一个二进制数，然后你就发现求固定排名的数就类似于**主席树查询**，也即计算出一个数左边有多少个数，设为 $x$，那么接下来如果排名 $k<x$ 那么就递归左侧，否则找右侧第 $k-x$ 名递归下去就可以快速计算答案。

具体的我们怎么做呢？这个东西又有点类似数位 DP，给每一位都定值不行就调整，其实本质是一样的。你发现数据范围很小那么考虑一个极大复杂度的做法：先求出当前已经确定的前缀的 Border，显然可以算出基础的贡献。考虑怎么计算出后面的方案数来分成子问题下去求解。当前到 $pi$ 位，那么初始的方案数 $g_i=2^{i-pi}$，满足 $pi< i\le n$。也就是前缀全部的方案数。正难则反，考虑减去不合法方案数，枚举 Border 的数量 $j$。（注意由于定义所以有 $j\le \lfloor\frac{i}{2}\rfloor $）

1. $j\ge pi$，剩余不确定位置为 $i-2j$，有转移 $g_i=g_i-g_j\times 2^{i-2j}$。
2. $pi > j\ge i-pi$，不重合部分难以确定考虑直接枚举位置，如果出现不同位置那么这个 $j$ 不合法，显然不用转移否则为 $g_i=g_i-g_j$。
3. 否则 $i-j-pi$ 个位置不确定，有转移 $g_i=g_i-g_j\times 2^{i-j-pi}$。

没事复杂度 $\mathcal O(n^4)$ 还活着。感觉好理解点。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define us unsigned 
const int N=655;
us ll f[N],k,pw[N];
int n,nxt[N];
char ans[N];
void init_dp(){
    f[0]=1;
    for(int i=1;i<=64;i++)
        f[i]=(f[i-1]<<1)-(i&1?0:f[i>>1]);
    return;
}
void solve(){
    init_dp();
    cin>>n>>k;
    cout<<f[n]<<"\n";
    for(int i=1;i<=n;i++)
        ans[i]='\0', nxt[i]=0;
    for(int pi=1;pi<=n;pi++){
        ans[pi]='a';
        int j=0;
        nxt[1]=0, f[1]=1;
        for(int i=2;i<=pi;i++){
            while(j&&ans[j+1]!=ans[i]) j=nxt[j];
            if(ans[j+1]==ans[i]) ++j;
            nxt[i]=j;
            f[i]=(nxt[i]?0:1);
        }
        for(int i=pi+1;i<=n;i++){
            f[i]=pw[i-pi];
            for(int j=1;j<=(i>>1);j++){
                us ll op=1;
                if(j>=pi) op=pw[i-(j<<1)];
                else if(j>=i-pi){
                    int p1=i-j+1, p2=1;
                    for(;p1<=pi;++p1,++p2) if(ans[p1]!=ans[p2]) op=0;
                }else op=pw[i-pi-j];
                f[i]-=f[j]*op;
            }
        }
        if(f[n]<k) ans[pi]='b', k-=f[n];
    }
    for(int i=1;i<=n;i++)
        cout<<ans[i];
    cout<<"\n";
    return;
}
int main(){
    for(int i=0;i<=64;i++) pw[i]=(1ull<<i);
    int t;
    cin>>t;
    while(t--) solve();
    return 0;
}
```
