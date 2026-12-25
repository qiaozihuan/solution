# [P14321](https://www.luogu.com.cn/problem/P14321)

思路：提供一篇好想还好写的做法，考虑先转成期望，答案乘 $n!$ 就是结果，先把这两种操作变为人话，就是可以把相邻两位奇偶性取反，所以我们可以把序列转为 $01$ 序列。手模几个样例不难发现在 $n\bmod 4=1$ 时，一定把 $0$ 变为 $1$，其他情况把 $1$ 变为 $0$。以前一种情况举例，我们有这样一个序列 $0…0///0…0$，$·$ 是可插入的，$/$ 是不能插入的，我们还有一些 $1$，要把他们插入进相邻的 $0$ 之中，于是问题就转化成有 $\frac{n+1}{2}$ 个空，将 $\frac{n+1}{2}$ 插入进其中的 $\frac{\left \lfloor \frac{n}{2} \right \rfloor }{2}$ 个空中，这是简单的，这种情况的答案就是 $\left \lfloor \frac{n}{2} \right \rfloor\times n!$。另一种情况同理不难推出 $\left \lfloor \frac{n}{2} \right \rfloor\times \frac{\left \lfloor \frac{n}{2} \right \rfloor }{2}\times \frac{1}{\frac{n+1}{2}+1} \times n!+\frac{\frac{n+1}{2}}{2}n!$。时间复杂度 $\mathcal{O}(N+T)$。

code

```cpp
int fac[N],inv[N];
inline void solve(){
    int n;
    read(n);
    int ans;
    if(n%4==1){
        ans=n/2;
        ans=ans*fac[n]%mod;
    }else{
        ans=(n+1)/2/2*fac[n]%mod;
        int temp=1ll*n/2*((n+1)/2/2)%mod;
        temp=temp*inv[(n+1)/2+1]%mod;
        temp=temp*fac[n]%mod;
        ans=(ans+temp)%mod;
    }
    write(ans);
    puts("");
}

signed main()
{   
    int _=1;
    read(_,mod);
    fac[0]=1;
    for(int i=1;i<=10000000;++i) fac[i]=1ll*fac[i-1]*i%mod;
    inv[0]=1;
    inv[1]=1;
    for(int i=2;i<=10000000;++i) inv[i]=1ll*inv[mod%i]*(mod-mod/i)%mod;
    while(_--) solve();
    return (0-0);
}
```
