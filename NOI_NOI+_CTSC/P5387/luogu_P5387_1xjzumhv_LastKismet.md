公平组合游戏，我们考虑 $|V|=1$ 的局面即可。

考虑快速计算 SG 函数值。描述合法的 $z=x\oplus y$，即满足 $z<x\land z\oplus x\le x$，且有 $z\oplus x\le x\iff\operatorname{highbit}(z)\in x\lor z=0$。数学归纳得到 $\mathrm{SG}(x)=(x\oplus \mathrm{highbit}(x))+1$。

于是我们得到了所有局面的 SG 函数值，考虑计数，不妨对每个 SG 函数值记录其相应的局面数量，容易执行 $|V|-1$ 次异或卷积得到答案，FWT 之后快速幂再 IFWT 回来即可。

```cpp
void MAIN(){
    sto const int N=1e6+5;
    ll v;int n;read(v,n);
    sto mint f[N<<1];
    rep(i,1,n)++f[(i^1<<__lg(i))+1];
    int m=1<<__lg(n)+1;
    sto auto FWT=[&](mint x=1){
        for(int st=2,k=1;st<=m;st<<=1,k<<=1)
            for(int i=0;i<m;i+=st)repl(j,0,k)
                f[i+j]+=f[i+j+k],f[i+j+k]=f[i+j]-f[i+j+k]-f[i+j+k],
                f[i+j]*=x,f[i+j+k]*=x;
    };FWT();repl(i,0,m)f[i]^=v;FWT(mint(1)/2);
    mint ans;repl(i,1,m)ans+=f[i];put(ans);
}
```
