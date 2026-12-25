感觉还是比较 educational。

首先容易想到 $F_i=af_{i-1}+bf_i$，这里 $f$ 是斐波那契数列。

那我们要找到最小的 $i$ 满足 $af_{i-1}+bf_i\equiv 0 \pmod m$，$b\gets -b$，得到
$$
af_{i-1}\equiv bf_i \pmod m
$$
一个（可能）经典的结论是，斐波那契数列在模意义下有长度至多为 $6m$ 的循环节。

那你发现 $m$ 是质数的情况就是好做的了，可以变成 $\frac{a}{b}\equiv \frac{f_i}{f_{i-1}}$，然后你显然是可以用 map 维护了。

现在 $m$ 不是质数了，$b,f$ 等可能没有逆元，这个时候找出 $d=\gcd(a,b,m),a=a'd,b=b'd,m=m'd$，那么有
$$
a'f_{i-1}\equiv b'f_i \pmod {m'}
$$
这个时候我们希望把 $b'$ 除到右边，那么就希望 $\gcd(b',m')=1$，于是处理 $d'=\gcd(b',m'),b''=b'd',m''=m'd'$。

你发现由于 $b'f_i$ 是 $d'$ 的倍数，$a'f_{i-1}$ 也是，显然 $\gcd(a',d')=1$，于是 $f_{i-1}$ 就是 $d'$ 的倍数了。

把 $d'$ 除过去，那么
$$
a'\frac{f_{i-1}}{d'}\equiv b''f_i \pmod {m''}
$$
我们现在就可以把 $b''$ 除到左边了，但是我们同样希望能够把 $\frac{f_{i-1}}{d'}$ 除到右边，这个时候，记 $d'''=\gcd(\frac{f_{i-1}}{d'},m'')$，我们声称 $d'''=1$。

证明考虑，若 $d'''\ne 1$，那么式子的右边同样和 $m''$ 有公约数，这个肯定不能是 $b''$ 提供的，那么只能是 $f_i$ 提供的了，也就是 $d'''\mid f_i$

由辗转相除法的结论可以知道 $\gcd(f_{i-1},f_i)=1$，而刚才的结论表明 $d'''$ 是 $f_i,f_{i-1}$ 的公约数，那就只能是 $1$ 了。

于是有一个很舒服的结论就是
$$
a' (b'')^{-1}\equiv f_i (\frac{f_{i-1}}{d'})^{-1}\pmod {m''}
$$
式子只和 $m'',d'$ 有关系，枚举这两个，发现倒闭了。

但是可以发现 $d'=\gcd(f_{i-1},m')$，于是我们枚举 $m'$ 就行了。

这样子复杂度是 $O(d(m)m\log m)$，感觉不太能过，实际上在枚举 $m'$ 的时候循环节长度也是 $O(m')$ 的，于是轻松优化到 $O(\sigma(m)\log m+q\log m)$，这里的 $\sigma$ 表示约数之和。
::::info[code]
```
const int N=2e5+5,inf=1e9+7;
int q,m,T;
void exgcd(int a,int b,int& x,int& y){
    if(a==1){
        x=1,y=0;
        return ;
    }
    exgcd(b,a%b,y,x);
    y-=(a/b)*x;
}
int inv(int x,int m){
    int n,tmp;
    exgcd(x,m,n,tmp);
    return (n%m+m)%m;
}
map<pii,int> H[N];
bool vst; int main(){ tst=clock();
    q=read(),m=read();
    for(int m_=2;m_<=m;m_++)if(m%m_==0){
        int x=0,y=1,j=1;
        while(1){
            if(x!=0&&y!=0){
                int d_=__gcd(x,m_),m__=m_/d_,x_=x/d_;
                auto t=mkp(d_,1ll*y*inv(x_,m__)%m__);
                if(!H[m__].count(t))H[m__][t]=j;
                else chkmin(H[m__][t],j);
            }
            int t=x;
            x=y; y=(t+y)%m_;
            if(x==0&&y==1)break;
            j++;
        }
    }
    while(q--){
        int a=read(),b=(m-read())%m;
        if(!a){puts("0"); continue;}
        if(!b){puts("1"); continue;}
        int d=__gcd(__gcd(a,b),m),m_=m/d;
        a/=d,b/=d;
        int d_=__gcd(b,m_),m__=m_/d_;
        b/=d_;
        int ans=H[m__][mkp(d_,1ll*a*inv(b,m__)%m__)];
        if(!ans)ans=-1;
        printf("%d\n",ans);
    }
    return ret();
}
```
::::
