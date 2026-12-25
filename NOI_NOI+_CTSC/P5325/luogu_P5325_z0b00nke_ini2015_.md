已严肃完成今日 min25 筛大学习。
### description
给你一个积性函数 $f$，$f(p^k)$ 是关于 $p$ 的低次多项式，求
$$
\sum_{i=1}^nf(i)
$$
Min25 筛是一个 $O(\frac{n^{\frac 34}}{\log n})$ 解决这个问题的算法。
### solution
记 $\operatorname{minp}_i$ 表示 $i$ 的最小质因子，$p_i$ 表示第 $i$ 个质数。

把答案拆成两个部分，第一个部分是所有质数的 $f$ 之和，第二个部分是所有合数的 $f$ 之和。

对于所有质数的 $f$ 的和，我们可以把 $f$ 拆成单项式，那么我们相当于要对 $p^k$ 求和。

用一个神秘 DP 来解决这个问题，记 $g_{n,i}$ 为 $1\sim n$ 内，所有质数和所有 $\operatorname{minp}_j> p_i$ 的 $j$ 的 $k$ 次方之和，也即
$$
g_{n,i}=\sum_{p\le n}p^k+\sum_{\operatorname{minp}_j>p_i}j^k
$$
找到最小的质数满足 $p_i>\sqrt n$，那 $g_{n,i}$ 就是所求。

尝试做转移，显然随着 $i$ 增大，我们只需要把 $\operatorname{minp}_j=p_i$ 的贡献删掉就行了，由于 $i^k$ 是完全积性函数，我们可以直接把 $p^i$ 的贡献删掉，也即
$$
g_{n,i}\gets -g_{\frac{n}{p_i},i}
$$
这样子把 $1\sim p_i$ 的质数也删掉了，于是应该有贡献
$$
g_{n,i}\gets \sum_{j\le i}p_j^k
$$
由于 $p_i\le \sqrt n$，这个容易用线性筛预处理。

直接 DP，复杂度是 $\frac{n^{\frac 34}}{\log n}$。

处理第二个部分，记 $h_{n,i}$ 表示 $1\sim n$ 内所有 $\operatorname{minp}_j> p_i$ 的 $f(j)$ 之和。

现在对于 $h_{n,i> \sqrt n}$ 的 case 是平凡的，考虑从后往前 DP，求出 $h_{n,0}$。

$h$ 同样是两部分组成的，第一部分是 $> p_i$ 的质数的贡献，这是容易计算的。

另一部分是 $> p_i$ 的合数，这个时候，枚举最小质因子及其出现次数 $p_k^c$，那么有
$$
h_{n,i}\gets f(p_k^c)\big(h_{\frac{n}{p_k^c},k}+[c\ne 1]\big)
$$
这里的 $[c\ne 1]$ 是在统计 $f(p_k^c)$ 本身的贡献。

然后就做完了！

时间复杂度应该是 $O(\frac{n^{\frac 34}}{\log n})$。
::::info[code]
```
const int iv6=fpow(6,mod-2),iv2=fpow(2,mod-2);
ll n,sq;
bool flag[N];
int pri[N],cnt;
int tot;ll num[N];
int pre1[N],pre2[N];
int g1[N],g2[N];
int idx[N],idy[N];
inline void upd(int& x){if(x>=mod)x-=mod;}
inline int add(int x,int y){upd(x+=y); return x;}
inline int del(int x,int y){upd(x+=mod-y); return x;}
inline int S1(int x){return 1ll*x*(x+1)%mod*iv2%mod;}
inline int S2(int x){return 1ll*x*(x+1)%mod*(2*x+1)%mod*iv6%mod;}
inline int pos(ll x){return (x<=sq)?idx[x]:idy[n/x];}
inline int F(int x){return 1ll*x*(x-1)%mod;}
void init(){
    for(int i=2;i<N;i++){
        if(!flag[i]){
            pri[++cnt]=i;
            pre1[cnt]=add(i,pre1[cnt-1]);
            pre2[cnt]=add(1ll*i*i%mod,pre2[cnt-1]);
        }
        for(int j=1;j<=cnt && i*pri[j]<N;j++){
            flag[i*pri[j]]=1;
            if(i%pri[j]==0)break;
        }
    }
}
int h(ll x,int i){
    if(pri[i]>=x)return 0;
    int k=pos(x);
    int ans=del(del(g2[k],g1[k]),del(pre2[i],pre1[i]));
    for(int j=i+1;j<=cnt&&1ll*pri[j]*pri[j]<=x;j++){
        ll pn=pri[j];
        for(int c=1;pn<=x;c++,pn=1ll*pn*pri[j]){
            int cur=pn%mod;
            upd(ans+=1ll*F(cur)*add(h(x/pn,j),(c!=1))%mod);
        }
    }
    return ans;
}
bool vst; signed main(){ tst=clock();
    n=read(); sq=sqrt(n);
    init();
    for(ll l=1,r;l<=n;l=r+1){
        r=n/(n/l);
        num[++tot]=n/l;
    }
    for(int i=1;i<=tot;i++){
        int x=num[i]%mod;
        g1[i]=del(S1(x),1),g2[i]=del(S2(x),1);
        if(num[i]<=sq)idx[num[i]]=i;
        else idy[n/num[i]]=i;
    }
    for(int i=1;i<=cnt;i++){
        for(int j=1;j<=tot&&1ll*pri[i]*pri[i]<=num[j];j++){
            int k=pos(num[j]/pri[i]);
            upd(g1[j]+=mod-1ll*pri[i]*del(g1[k],pre1[i-1])%mod);
            upd(g2[j]+=mod-1ll*pri[i]*pri[i]%mod*del(g2[k],pre2[i-1])%mod);
        }
    }
    printf("%d\n",add(h(n,0),1));
    return ret();
}
inline int ret(){
    db ted=clock();
    CheckSpace();
    CheckTime();
    return 0;
}
//  Think twice,code once
```
::::
