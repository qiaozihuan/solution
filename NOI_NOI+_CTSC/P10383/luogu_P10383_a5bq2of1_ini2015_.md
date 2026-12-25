神秘题。

下文记 $\prod a_i=A,\prod b_i=B$。

首先直接做这个约分很不可做，我们考虑取模之后~~加一些葱花~~。

记 $3\times 10^9=V$，我们取一个大模数 $P>V^2$，然后求出来 $\frac A B\equiv v\pmod P$。

然后我们需要找到 $p,q\le V,\frac pq\equiv v$。

我们钦定在模意义下的 $p,q$ 就是答案。
::::info[正确性证明]
令 $p,q$ 为正确答案，假设我们求出来了错误答案 $x,y$。

$\frac pq\equiv\frac xy\pmod P\iff P\mid py-xq$

考虑右边 $\le V^2$，因为 $P>V^2$，因而右边必然为 $0$。

我们只需要对 $x,y$ 约分，就能得到 $p,q$。
::::
现在的工作就是解方程
$$
p,q\le V\\
p\equiv vq\pmod P
$$
我们考虑枚举 $q$，然后找到合法的 $p$。

直接枚举显著倒闭，我们设立一个阈值 $R$，把 $q$ 拆分成 $aR+b$。

那么相当于 $p=bv+aRv$，然后 $a,b$ 都在可枚举的范围内了。

把 $aRv$ 插到 set 里面，枚举 $b$，查询是否存在 $aRv+bv\in[0,V]\cup[P,P+V]$ 即可，在 set 里面查询 lowerbound 即可。
::::info[关于 BSGS]
不难发现这里本质上其实就是 BSGS。
::::

参数的话，可以取 $P=9\times 10^{18}+41,R=6000$。

时间复杂度 $O(n+R\log V+\frac V R\log V)$，理论是根号的，这里由于常数问题 $R$ 并没有取 $\sqrt V$。

不难发现**要开 `__int128`。**

需要卡常。
::::info[卡常技巧]
把 `set` 换成 `vector`。

调整 $R$。
::::
::::info[code]
```
bint P=9e18,V=3e9;
const int R1=500000,R2=6000;
int n,m,Testid;
bint v;
inline bint fpow(bint a,bint b){
    bint res=1;
    for(;b;b>>=1,a=a*a%P)if(b&1)res=res*a%P;
    return res;
}
vector<bint> s;
bint gcd(bint x,bint y){
    if(!y)return x;
    return gcd(y,x%y);
}
inline void check(bint p){
    if(!p)return ;
    bint q=p*fpow(v,P-2)%P;
    if(p<=V && q<=V){
        bint d=gcd(p,q);
        p/=d,q/=d;
        write(p),write(q);
        exit(0);
    }
}
int main(){
    P+=41;
    n=read(),m=read(),Testid=read();
    bint A=1,B=1;
    for(int i=1;i<=n;i++)(A*=read())%=P;
    for(int i=1;i<=m;i++)(B*=read())%=P;
    v=A*fpow(B,P-2)%P;
    for(int i=0;i<R1;i++)s.pb(v*i*R2%P); sort(s.begin(),s.end());
    for(int i=0;i<R2;i++){
        auto it1=lower_bound(s.begin(),s.end(),(P-i*v%P)%P); check((*it1+(i*v))%P);
        auto it2=lower_bound(s.begin(),s.end(),0);           check((*it2+(i*v))%P);
    }
    return 0;
}
//  Think twice,code once
```
::::
