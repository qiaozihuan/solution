> ## 题目描述
> 
> 给定两个长度为 $n$ 的非负整数序列 $a,b$，下标从 $0$ 到 $n-1$。
> 
> 现有另外两个序列 $A,B$ 满足对于任意 $i$ ($0 \le i < n$) $A_i=2^{a_i},B_i=2^{b_i}$。
> 
> 现有另外一个序列 $C$ 满足对于任意 $i$ ($0 \le i < 2n-1$) 有 $C_i=\max\limits_{0 \le j,k < n,j+k=i} A_j+B_k$。
> 
> 请输出 $C$ 的值对 $998244353$ 取模后的结果。
> 
首先发现这个想要低于 $n^2$ 的做法是几乎没办法做的。

然后考虑 $2^{a}+2^{b}$ 之间的比较大小实际上等价于以 $\max(a,b)$ 为第一关键字，$\min(a,b)$ 作为第二关键字的一个神秘物品。

首先考虑当 $i\in [0,n)$ 与 $i\in[n,2\times n)$ 的答案其实本质无区别，只需要把两个数组都反转一下就可以了。

然后发现其实我可以直接钦定 $a_i>b_i$，然后令 $a_i$ 取到最大值，只要对 $a,b$ 跑两次就可以了。

首先考虑把这个 $a$ 按照前缀最大值分段。比如现在有 $i\in[l,r]$ 的时候最大值是 $mx$，并且 $a_{r+1}>mx$，则我们可以发现，这个 $mx$ 作为最大值是贡献不到 $i\in[r+1,n)$ 的。

而且有一个很好的性质，由于当前前缀最大值段是一个后缀，而其对应的 $b$ 是一段前缀。（虽然没啥用）。

我们考虑直接对于所有的取到最大值的 $a$，枚举所有前缀的 $b$，从大到小排序。对于每一个 $b_i$，直接在所有可能取道最大值的 $a_i$ 枚举。

维护两个东西 $U,S$，代表所有可能贡献到的 $i\in[l,r]$，所有能取道最大值的 $a_i$ 的下标。

对于一个 $b_k$，它能贡献到的一定是 $S$ 的最后几位。然后直接枚举所有的位置，然后更新即可。然而这样的时间复杂度就是 $\sum len^2$ 的，会 TLE。

然后试着利用 $U$，考虑到我们已经对 $b$ 排序了，而所有的 $a$ 都一定是最大值，所以第一次匹配到的 $U$ 一定是最大值，可以直接给标记了，之后不再更新。虽然这样还是需要枚举，但是每个 $b$ 只用连续枚举 $\frac{len}{w}$ 个寻找可更新位置，$len$ 次更新。所以复杂度是对的。

:::info[代码（不建议参考）]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define N 100007
#define M 998244353
#define W 1570
#define int long long
int ans[N];
int a[N],b[N];
int pw[N*2];
int n;
struct node{
    int a,b;
    bool operator<(const node &B)const{
        return max(a,b)<max(B.a,B.b)||max(a,b)==max(B.a,B.b)&&min(a,b)<min(B.a,B.b);
    }
}p[N];

struct bitst{
    unsigned long long a[W],mxl;
    void reset(){
        memset(a,0,sizeof(a));
    }
    void set(int i){
        a[i>>6]|=1ull<<(i&63);
    }
    void flip(int i){
        a[i>>6]^=1ull<<(i&63);
    }
    int get(int i){
        return (a[i>>6]>>(i&63))&1;
    }
    bool empty(){
        for(int i=0;i<mxl;++i){
            if(a[i]) return 0;
        }
        return 1;
    }
    void operator |= (const bitst &b){
        for(int i=0;i<mxl;++i){
            a[i]|=b.a[i];
        }
    }
    void operator ^= (const bitst &b){
        for(int i=0;i<mxl;++i){
            a[i]^=b.a[i];
        }
    }
    void operator &= (const bitst &b){
        for(int i=0;i<mxl;++i){
            a[i]&=b.a[i];
        }
    }
    bitst operator<<(int k){
        bitst res;
        res.mxl=mxl;
        memset(res.a,0,sizeof(res.a));
        int w=k>>6,b=k&63;
        if(b==0){
            for(int i=mxl-1;i>=w;--i){
                res.a[i]=a[i-w];
            }
        }
        else{
            for(int i=mxl-1;i>w;--i){
                res.a[i]=(a[i-w]<<b)|(a[i-w-1]>>(64-b));
            }
            res.a[w]=a[0]<<b;
        }
        return res;
    }
};
void solve1(){//a>=b
    int i=0,mx=a[0];//now
    for(;i<n;++i){
        mx=max(mx,a[i]);
        int ll=i;
        while(i<n-1&&a[i+1]<=mx){
            ++i;
        }
        int rr=i;
        int len=rr-ll+1;
        bitst S,U,T;
        S.reset(),U.reset();
        int mxw=S.mxl=U.mxl=T.mxl=(len+63)/64;
        for(int i=0;i<len;++i){
            U.set(i);
            if(a[ll+i]==mx) S.set(i);
        }
        vector<pair<int,int> > B;
        for(int j=0;j<len;++j){
            B.push_back({b[j],j});
        }
        sort(B.begin(),B.end(),greater<pair<int,int>>());
        for(auto v:B){
            if(U.empty()) break;
            T=(S<<v.second);
            T&=U;
            for(int w=0;w<mxw;++w){
                unsigned int u=T.a[w];
                while(u){
                    int poss=__builtin_ctzll(u);
                    int pos=(w<<6)|poss;
                    int idx=ll+pos;
                    node pp={mx,v.first};
                    if(p[idx]<pp){
                        p[idx]=pp;
                    }
                    u=u&(u-1);
                }
                U.a[w]&=~T.a[w];
            }
        }
    }
}

void solve(){
    for(int i=0;i<n;++i){
        p[i]={0,0};
    }
    solve1();
    for(int i=0;i<n;++i){
        swap(a[i],b[i]);
    }
    solve1();
    for(int i=0;i<n;++i){
        swap(a[i],b[i]);
    }
    for(int i=0;i<n;++i){
        ans[i]=pw[p[i].a]+pw[p[i].b];
        ans[i]%=M;
    }
}

signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    pw[0]=1;
    for(int i=1;i<=200000;++i){
        pw[i]=pw[i-1]*2;
        pw[i]%=M;
    }
    cin>>n;
    for(int i=0;i<n;++i){
        cin>>a[i];
    }
    for(int i=0;i<n;++i){
        cin>>b[i];
    }
    solve();
    for(int i=0;i<n;++i){
        cout<<ans[i]<<' ';
    }
    reverse(a,a+n);
    reverse(b,b+n);
    solve();
    for(int i=n-2;i>=0;--i){
        cout<<ans[i]<<' ';
    }
}
```

：：：
