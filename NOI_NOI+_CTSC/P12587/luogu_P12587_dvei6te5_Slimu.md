我是拿容斥做的有没有懂的。。。

## 思路

首先我们先做一个 RMQ 将区间的最大值的位置 $mx$ 求出来，然后分成左右两部分，显然这两部分互不影响。

于是我们只考虑左部，右部同理。

我们发现当 $i$ 作为询问区间右端点时，他所造成贡献的区间为 $(i,nt_i)$ 其中 $nt_i$ 为满足 $j>i$ 且 $h_j>h_i$ 的最小的 $j$，造成的贡献为 $(nt_i-i-1)\times h_i-\sum_{j=i+1}^{nt_i-1} h_j$，我们将这个贡献记作 $R_i$。

我们对 $R$ 求 $[l,mx)$ 的区间和，这时我们发现一个问题，就是我们每个 $R_i$ 都会重复计算所有 $j\in (i,nt_i)$ 的 $R_j$ 的贡献，但是我们发现既然 $l\le i \le mx$，那么 $(i+1,nt_x)$ 一定在 $[l,mx)$ 中，所以我们可以改为算 $R'_i=R_i-\sum_{j=i+1}^{nt_i-1}{R'_i}$ 将重复的贡献容斥掉，这时求 $R'$ 的 $[l,mx)$ 的区间和就对了。

如果你愿意可以写 $O(n)-O(1)$ RMQ，将复杂度降为 $O(n+q)$，但是这样太难写了，而且因为常数不一定能跑过 $O(n\log n+q)$。

::::success[code]
```
//by CuteLord uid:1114894
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5,B=20;
int n;
int pre[N];
int L[N],R[N];
signed pr[N],sf[N];
int smL[N],smR[N];
vector<signed>h;
int Mx[N][B];
int Max(int i,int j){
    return (h[i-1]<h[j-1]?j:i);
}
void init(vector<signed>h){
    ::h=h;
    n=h.size();
    for(int i=1;i<=n;i++)Mx[i][0]=i,pre[i]=pre[i-1]+h[i-1];
    for(int i=1;i<=19;i++){
        for(int j=1;j<=n-(1<<i)+1;j++){
            Mx[j][i]=Max(Mx[j][i-1],Mx[j+(1<<i-1)][i-1]);
        }
    }
    for(int i=1;i<=n;i++)pr[i]=sf[i]=0;
    stack<int>st;
    for(int i=1;i<=n;i++){
        while(!st.empty()&&h[st.top()-1]<h[i-1])st.pop();
        if(!st.empty()){
            int la=st.top();
            L[i]=1ll*(i-la-1)*h[i-1]
                -(pre[i-1]-pre[la])
                -(smL[i-1]-smL[la]);
            sf[la]=max(sf[la],h[i-1]);
        }
        smL[i]=smL[i-1]+L[i];
        st.push(i);
    }while(!st.empty())st.pop();
    for(int i=n;i;i--){
        while(!st.empty()&&h[st.top()-1]<h[i-1])st.pop();
        if(!st.empty()){
            int la=st.top();
            R[i]=1ll*(la-i-1)*h[i-1]
                -(pre[la-1]-pre[i])
                -(smR[i+1]-smR[la]);
            pr[la]=max(pr[la],h[i-1]);
        }
        smR[i]=smR[i+1]+R[i];
        st.push(i);
    }while(!st.empty())st.pop();
}
int sumL(int l,int r){
    return smL[r]-smL[l-1];
}
int sumR(int l,int r){
    return smR[r]-smR[l-1];
}
int qMx(int l,int r){
    int lg=__lg(r-l+1);
    return Max(Mx[l][lg],Mx[r-(1<<lg)+1][lg]);
}
int query(signed l,signed r){
    int mx=qMx(l,r);
    int 
    ans=smR[l]-smR[mx]
       +smL[r]-smL[mx];
    return ans;
}
```
::::
