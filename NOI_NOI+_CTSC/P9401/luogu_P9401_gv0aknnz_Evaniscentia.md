[题目传送门](https://www.luogu.com.cn/problem/P9401)。

## 思路

注意到 $a_i\le 5\times 10^5$，特判全选 $b$ 的情况后我们就能确定剩下的情况答案一定小于等于 $5\times 10^5$。

不妨枚举答案 $ans$，如果 $ans\mid a_i$，选择 $a_i$，否则选择 $b_i$，此时我们只需判断所有选择 $b_i$ 的 $\gcd$ 是否是 $ans$ 的倍数，由于分成的区间不多，因此可以使用 ST 表统计所有 $b_i$ 的 $\gcd$，时间复杂度为 $\mathcal O(nd\log V)$，其中 $d=\max_{i=1}^V d(i)$。

这样的时间复杂度显然过不去，但是在上述算法中，我们只关心 $a_i$，两个 $a_i$ 相同的元组被选进去的情况一定是一样的，不妨合并 $a_i$ 相同的状态，假设合并状态 $i,j(a_i=a_j)$，那么新的状态中 $a=a_i,b=\gcd(b_i,b_j)$。时间复杂度 $\mathcal O(V\log^2 V)$。

一个卡常的技巧是遇到不合法的直接退出循环，不用计算剩下的 $\gcd$ 了，优化很显著。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=1e6+7,N=5e5;
int n;
ll b[Maxn];

ll st[Maxn][21];
inline ll kgcd(int l,int r){
    if(l>r) return 0;
    int k=log2(r-l+1);
    return gcd(st[l][k],st[r-(1<<k)+1][k]);
}

int ps[N+5];

template<typename T>
inline void qread(T &x){
    x=0; char ch;
    while((ch=getchar())&&(ch>'9'||ch<'0')) ; x=(ch^48);
    while((ch=getchar())&&(ch<='9'&&ch>='0')) x=(x<<1)+(x<<3)+(ch^48);
}

int main(){
    qread(n);
    int len=0; ll ansp=0;
    for(int i=1;i<=n;i++){
        int x; ll y;
        qread(x),qread(y); len=max(len,x);
        b[x]=gcd(b[x],y); ansp=gcd(ansp,y);
    }
    for(int i=1;i<=len;i++) st[i][0]=b[i];

    for(int i=1;i<=18;i++)
        for(int j=1;j+(1<<i)-1<=len;j++)
            st[j][i]=gcd(st[j][i-1],st[j+(1<<i-1)][i-1]);    
    
    for(int ans=len;ans;--ans){
        ll ret=kgcd(len/ans*ans+1,len);
        for(int j=0;j<=len and !(ret%ans);j+=ans) ret=gcd(ret,kgcd(j+1,j+ans-1));
        if(!(ret%ans)){
            cout<<max(ans*1ll,ansp); break;
        }
    }

    return 0;
}
```
