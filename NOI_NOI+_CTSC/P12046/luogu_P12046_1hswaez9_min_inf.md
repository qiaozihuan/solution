这都啥啊？

首先选出一些与 $0$ 相连的边，把环分成若干段，每段选一条边。

直接设 $f_{i,0/1,0/1,0/1}$ 表示前 $i$ 条环边，有没有选与 $0$ 相连的边，第一段选没选最后一段选没选，显然可以矩阵快速幂。

```cpp
T qpow(T x,ll y){
    T ret{};repn(i,8)ret[i][i]=1;
    while(y){
        if(y&1)ret=ret*x;
        x=x*x,y>>=1;
    }
    return ret;
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin>>n>>k;
    T A{};
    repn(i,8){
        A[i][i]=1;
        if((i&4)&&!(i&1))A[i][i|1]=1;
        if(!(i&4)&&!(i&2))A[i][i|2]=1;
    }
    A=qpow(A,k);
    T B{};
    repn(i,8){
        B[i][i]=1;
        if((i&4)&&(i&1))B[i][i^1]=1;
        if(!(i&4))B[i][i|4]=1;
    }
    T r=qpow(A*B,n/k);
    cout<<(r[0][5]+r[0][6]).val()<<'\n';
}
```
