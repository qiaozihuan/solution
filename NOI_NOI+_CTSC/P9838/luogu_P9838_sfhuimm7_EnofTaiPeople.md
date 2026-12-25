一道在 Ad-hoc 随机区分中让我勉强进入线下榜前十的题目，感谢出题人，NOIP2023rp++！

容易发现题面的 $f(x)$ 的值等于 `__builtin_ctzll(x)+1`，不妨设 $c_d=\sum\limits_{x=1}^n[f(x)=d]$，考虑 $\sum\limits_{x=1}^n[f(x)\ge d]=\sum\limits_{x=1}^n[2^{d-1}|x]=\lfloor\dfrac n{2^{d-1}}\rfloor$，于是 $c_d=\lfloor\dfrac n{2^{d-1}}\rfloor-\lfloor\dfrac n{2^{d}}\rfloor$，可以 $O(1)$ 计算。

所有本质相同的 $p_x$ 共有 $C=\prod c_d!$ 个，于是我们可以只需要求基于本质相同排列的第 $\lceil\dfrac KC\rceil$ 小，$n\ge30$ 时，$C>10^{18}\ge K,\lceil\dfrac KC\rceil=1$，即只需要求最小值。

这部分是平凡的，只需要将最大的 $f(x)$ 和序列两边匹配即可，我们只需要快速算 $\sum\limits_{k=l}^rk(n-k+1)$ 的值即可，可以直接利用 $\sum\limits_{k=1}^nk^2=\dfrac{n(n+1)(2n+1)}6$ 的公式得出，硬是没有背可以现推（我小学推出来过）或拉插（更方便）：
```cpp

int S1(ll r){
    r%=M;
    return (r*(r+1)/2%M*(n%M+1)%M+M-LL(r+r+1)*(r+1)*r/6%M)%M;
}
int S1(ll l,ll r){
    if(l>r)return 0;
    int res=S1(r);
    if(l)del(res,S1(l-1));
    return res;
}
namespace sol1{
    void sol(){
        ll L,R,d;
        int k,ans=0;
        for(L=R=0,k=61;L+R<n;--k){
            d=(n>>k)-(n>>k+1);
            add(ans,k+1,S1(L+1,L+(d+1>>1))),L+=d+1>>1;
            add(ans,k+1,S1(R+1,R+(d>>1))),R+=d>>1;
            if(L>R)swap(L,R);
        }printf("%d\n",ans);
    }
}
```

否则，如果直接枚举本质不同 $p_x$ 的全排列可以通过 $n\le15$ 的数据，获得 $65$ 分。

考虑不使用如此暴力的方法，发现 $n\le29$ 时最后算出来的结果的数值在 $9990$ 以内，所有 $c_d$ 剩余的状态数 $\prod (c_d+1)$ 在 $3920$ 以内，可以设 $F_{S,V}$ 表示剩余 $c_d$ 的状态为 $S$，当前值为 $V$ 的方案数，发现每次转移只会转移 $\sum rest_d$ 等于特定值的方案，所以每个状态只会转移一次。

时空复杂度 $O(SV)$ 跑得很快：
```cpp

namespace sol3{
    int p[N],v[N],ct[N],c[6],V;
    ll f[3925][9997];
    int b[3925],bt,id[1<<21];
    vector<int>lk[55];
    void sol(){
        int i,j,k,l,r,x,y;
        for(i=1;i<=5;++i)c[i]=0;
        for(i=1;i<=n;++i){
            ++c[p[i]=val(i)],v[i]=i*(n-i+1);
            lk[i].clear();
        }
        sort(p+1,p+n+1);
        for(i=1,--K;i<=5;++i)
            for(j=1;j<=c[i];++j)K/=j;
        if(!K)return sol1::sol();
        ++K,sort(v+1,v+n+1);
        for(i=1,V=0;i<=n;++i)V+=p[i]*v[i];
        for(int a=bt=0;a<=c[1];++a)
            for(int t=0;t<=c[2];++t)
                for(int d=0;d<=c[3];++d)
                    for(int e=0;e<=c[4];++e)
                        for(int h=0;h<=c[5];++h){
                            id[b[++bt]=a<<12|t<<9|d<<6|e<<3|h]=bt;
                            lk[a+t+d+e+h].push_back(bt);
                        }
        for(l=1;l<=bt;++l)
            for(r=0;r<=V;++r)f[l][r]=0;
        f[bt][0]=1;
        for(i=1;i<=n;++i){
            for(int l:lk[n-i+1]){
                for(r=0;r<=V;++r){
                    if(!f[l][r])continue;
                    for(x=0;x<4;++x)
                        if((b[l]>>x*3)&7)
                            f[id[b[l]-(1<<x*3)]][r+(5-x)*v[i]]+=f[l][r];
                    if(b[l]>>12)f[id[b[l]-(1<<12)]][r+v[i]]+=f[l][r];
                }
            }
        }
        for(l=0;f[1][l]<K;K-=f[1][l++]);
        printf("%d\n",l);
    }
}
```
再次祝所有人 NOIP2023rp++！
