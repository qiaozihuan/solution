首先我们知道 $x\oplus y\geq (x\oplus k)+(y\oplus k)$，将左边的 $x,y$ 分别异或 $k$ 就能看出。所以 $(a_{i-1}\oplus a_i)+(a_{i}\oplus a_{i+1})$ 中，$a_i$ 无论怎么改变，这个式子最小也就是 $a_{i-1}\oplus a_{i+1}$，取到这个下界当且仅当 $a_i$ 和临项之一相同。

然后单独加的 $a_1,a_n$ 不好处理，我们当它是 $a_1\oplus 0,a_n\oplus 0$。因此我们需要在序列开头结尾加两个 $0$ 即可。

那么我们就可以转化题意：花费 $c$ 代价删点。朴素 DP 设 $f_i$ 表示前 $i$ 个数的最小答案。枚举删除的区间 $[j+1,i]$，有：
$$
f_i=\min_{j=1}^{i-1}(f_j+(a_i\oplus a_j)+(i-j-1)C)\\
=\min_j(f_j-jC+(a_i\oplus a_j))+(i-1)C
$$
考虑内部这个东西怎么算，发现值域很小，考虑进行分块。$a_i$ 是一个 $18$ 位的二进制数，分成高 $9$ 位和低 $9$ 位。容易得到两个数的异或是：
$$
2^9(h_i\oplus h_j)+(l_i\oplus l_j)
$$
令 $g_{i,j}$ 表示，对于高位是 $i$ 的所有 $a_k$，$f_k-kC+(j\oplus a_k)$ 的最小值。

考虑查询一个 $x$，设它的高低位分别是 $h,l$，答案是：
$$
\min_{i=0}^{2^9-1}(g_{i,l}+2^9(i\oplus h))
$$
考虑插入一个 $x$，设它的高低位分别是 $h,l$，答案是：
$$
g_{h,i}\gets \min(g_{h,i},f_i-iC+(i\oplus l))
$$
总时间复杂度：$O(n\sqrt{V}+V)$。

Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll MAXN=1e5+15,B=512;
ll _,n,c;
ll a[MAXN],f[MAXN],g[B][B];
void update(const ll &q,const ll &c){
    ll h=q>>9,l=q&511;
    for(ll i=0;i<B;i++) g[h][i]=min(c+(i^l),g[h][i]);
    return;
}
ll query(const ll &q){
    ll h=q>>9,l=q&511,res=1e18;
    for(ll i=0;i<B;i++) res=min(g[i][l]+((i^h)<<9),res);
    return res;
}
void solve(){
    cin>>n>>c;
    a[1]=0;
    a[n+2]=0;
    for(ll i=2;i<=n+1;i++) cin>>a[i];
    memset(g,0x3f,sizeof(g));
    update(0,-c);
    for(ll i=2;i<=n+2;i++){
        f[i]=(i-1)*c+query(a[i]);
        update(a[i],f[i]-i*c);
    }
    cout<<f[n+2]<<'\n';
    return;
}
int main(){
    cin>>_;
    while(_--) solve();
    return 0;
}
```
