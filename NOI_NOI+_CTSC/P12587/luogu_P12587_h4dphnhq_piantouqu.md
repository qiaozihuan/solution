注意到是[雨后屋檐](https://www.luogu.com.cn/problem/P14528)的弱化版，把主席树踢掉就可以了。

我们从 $\max$ 将这段区间一分为二，前面的答案是 $\sum_{i=1}^{id_{\max}}\max_{j=1}^ia_j-a_i$，$id_{\max}$ 是最大值的位置。

这个直接单侧递归线段树可以做到 $O(n\log^2n)$ 的，但是我们有更智慧的 $O(n\log n)$ 做法。

我们可以先用单调栈预处理出每个位置到下一个比它大的位置，它们之间的贡献是可以直接算的（它是目前这一段的前缀最大值），我们就可以得到任意一端的答案，再用倍增优化即可。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
using namespace std;
const int N=5e5+15,mod=998244353,inf=2e9;

int n;
int a[N];
int nxt[19][N],pre[19][N];
int v1[19][N],v2[19][N],sum[N];
vector<int> st;

void init(std::vector<signed> H){
    for(auto v:H) a[++n]=v;
    rep(i,1,n) sum[i]=sum[i-1]+a[i];
    rep(i,1,n){
        while(!st.empty()&&a[st.back()]<=a[i])
            nxt[0][st.back()]=i,
            v1[0][st.back()]=1ll*(i-st.back()-1)*a[st.back()]-(sum[i-1]-sum[st.back()]),
            st.pop_back();
        st.emplace_back(i);
    }
    st.clear();
    dep(i,n,1){
        while(!st.empty()&&a[st.back()]<=a[i])
            pre[0][st.back()]=i,
            v2[0][st.back()]=1ll*(st.back()-i-1)*a[st.back()]-(sum[st.back()-1]-sum[i]),
            st.pop_back();
        st.emplace_back(i);
    }
    rep(k,1,18) rep(i,1,n){
        nxt[k][i]=nxt[k-1][nxt[k-1][i]];
        v1[k][i]=v1[k-1][i]+v1[k-1][nxt[k-1][i]];
        pre[k][i]=pre[k-1][pre[k-1][i]];
        v2[k][i]=v2[k-1][i]+v2[k-1][pre[k-1][i]];
    }
}

long long query(signed S, signed E){
    int l=S,r=E,lt=0;
    dep(i,18,0) if(nxt[i][l]&&nxt[i][l]<=r)
        lt+=v1[i][l],l=nxt[i][l];
    if(nxt[0][l]&&nxt[0][l]<=r)
        lt+=v1[0][l],l=nxt[0][l];
    dep(i,18,0) if(pre[i][r]&&pre[i][r]>=l)
        lt+=v2[i][r],r=pre[i][r];
    if(pre[0][r]&&pre[0][r]>=l)
        lt+=v2[0][r],r=pre[0][r];
    return lt;
}
```
::::
