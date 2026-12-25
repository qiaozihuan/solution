距离比赛时隔 $171$ 天，本题终于得到了爆标做法。接下来我们给出一个时间复杂度为 $O(n)$ 的算法。

::::warning[注意]
此算法的提出与本题解的撰写**没有借助任何 AI 辅助**。
::::

[书接上回](https://www.luogu.com.cn/article/idvjrhew)，我们快进到最后的式子：

$$
\begin{aligned}
2w_1&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}((n-i-1)(n-i)-(j-i-1)(j-i)) \\
&=A-B \\
A&=\sum_{i=1}^{n-1}i(n-i-1)(n-i)((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2} \\
B&=\sum_{i=1}^{n-1}i((n-i-1)!)^2\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}(j-i-1)(j-i)
\end{aligned}
$$

$A,B$ 有两层求和号，卷积计算内层求和号可以做到 $O(n\log n)$。

## $A$

考虑优化，我们试图递推计算内层求和号。先来看看较简单的 $A$。记

$$
a_k=\sum_{j=k}^{n-1}\frac{(j-1)!j!}{((j-k)!)^2}
$$

我们写出待卷积的多项式。为了美观，这里的「多项式」允许出现负数次幂。

$$
P=\sum_{i=1}^{n-1}(i-1)!i!x^i \\
Q=\sum_{i=0}^{n-2}\frac{x^{-i}}{(i!)^2} \\
a_k=[x^k](PQ)
$$

### $P,Q,PQ$

考虑求导。先挖掘 $P,Q$ 的性质。

$$
P'=\sum_{i=1}^{n-1}(i!)^2 x^{i-1} \\
(x^2P')'=\sum_{i=1}^{n-1}i!(i+1)! x^{i} \\
x(x^2P')'=\sum_{i=2}^{n}(i-1)!i! x^{i} \\
x(x^2P')'=P-x+(n-1)!n!x^n
$$

对左边应用乘法求导法则。

$$
2x^2P'+x^3P''=P-x+(n-1)!n!x^n 
$$

记

$$
C=-x+(n-1)!n!x^n \;\;\;\;\;\;\;\; (1)
$$

则

$$
2x^2P'+x^3P''=P+C \;\;\;\;\;\;\;\; (2)
$$

同样处理 $Q$。注意 $Q$ 的 $x^0$ 求导后成为零。

$$
Q'=-\sum_{i=1}^{n-2}\frac{x^{-i-1}}{(i-1)!i!} \\
(xQ')'=\sum_{i=1}^{n-2}\frac{x^{-i-1}}{((i-1)!)^2} \\
x^2(xQ')'=\sum_{i=0}^{n-1}\frac{x^{-i}}{(i!)^2} \\
x^2(xQ')'=Q-\frac{x^{2-n}}{((n-2)!)^2} \\
x^2Q'+x^3Q''=Q-\frac{x^{2-n}}{((n-2)!)^2} 
$$

记

$$
D=-\frac{x^{2-n}}{((n-2)!)^2} \;\;\;\;\;\;\;\; (3)
$$

则

$$
x^2Q'+x^3Q''=Q-D \;\;\;\;\;\;\;\; (4)
$$

出现了二阶导数。考虑将 $PQ$ 求导两次。

$$
(PQ)''=((PQ)')'=(P'Q+PQ')'=P''Q+PQ''+2P'Q' \;\;\;\;\;\;\;\; (5)
$$

利用 $(2),(4)$ 式可以消去 $P'',Q''$ 项。将 $(5)$ 式乘 $x^3$ 并代入可得

$$
\begin{aligned}
x^3(PQ)''&=(x^3P'')Q+(x^3Q'')P+2x^3P'Q' \\
&= (P+C-2x^2P')Q + (Q+D-x^2Q')P + 2x^3P'Q' \\
&= 2PQ+CQ+DP-2x^2P'Q-x^2PQ'+2x^3P'Q' \;\;\;\;\;\;\;\; (6)
\end{aligned}
$$

### $P'Q',P'Q,PQ'$

注意 $CQ,DP$ 的系数可以直接提取。然而 $P'Q',P'Q,PQ'$ 也不好处理。考虑同样递推之。进行求导，先处理困难的 $P'Q'$：

$$
(P'Q')'=P''Q'+P'Q'' \;\;\;\;\;\;\;\; (7)
$$

我们发现，利用 $(2),(4)$ 式代入 $P'',Q''$ 就可以消去二阶导数。将 $(7)$ 式乘 $x^3$ 并代入可得

$$
\begin{aligned}
x^3(P'Q')'&=(P+C-2x^2P')Q'+(Q+D-x^2Q')P' \\
&= PQ'+CQ'+QP'+DP'-3x^2P'Q' \\
&= (PQ)'+CQ'+DP'-3x^2P'Q' \;\;\;\;\;\;\;\; (8)
\end{aligned}
$$

$CQ',DP'$ 的系数亦可直接提取，因此 $(8)$ 带来的递推仅与 $PQ$ 和 $P'Q'$ 的系数相关。

接下来分别处理 $P'Q,PQ'$：

$$
\begin{aligned}
x^3(P'Q)'&=x^3P''Q+x^3P'Q' \\
&=(P+C-2x^2P')Q+x^3P'Q' \\
&=x^3P'Q'+PQ+CQ-2x^2P'Q \;\;\;\;\;\;\;\; (9)
\end{aligned}
$$

$$
\begin{aligned}
x^3(PQ')'&=x^3P'Q'+x^3PQ'' \\
&=x^3P'Q'+(Q+D-x^2Q')P \\
&=x^3P'Q'+PQ+DP-x^2PQ' \;\;\;\;\;\;\;\; (10)
\end{aligned}
$$

对含有导数的 $(6),(8),(9),(10)$ 式提取 $x^k$ 的系数，就可以得到系数的递推式。以 $(6)$ 式为例：

$$
\begin{aligned}
x^3(PQ)''&=2PQ+CQ+DP-2x^2P'Q-x^2PQ'+2x^3P'Q' \\
[x^k]x^3(PQ)''&=[x^k](2PQ+CQ+DP-2x^2P'Q-x^2PQ'+2x^3P'Q') \\
[x^{k-3}](PQ)''&=2[x^k]PQ+[x^k](CQ+DP) \\
&-2[x^{k-2}]P'Q-[x^{k-2}]PQ'+2[x^{k-3}]P'Q' \\
(k-1)(k-2)[x^{k-1}]PQ&=2[x^k]PQ+[x^k](CQ+DP) \\
&-2[x^{k-2}]P'Q-[x^{k-2}]PQ'+2[x^{k-3}]P'Q' \;\;\;\;\;\;\;\; (11)
\end{aligned}
$$

同理将 $(8),(9),(10)$ 化为系数递推式。我们省去一点过程。注意导数的化简与合并同类项。

对于 $(8)$：

$$
(k+1)[x^{k-2}]P'Q'=(k+1)[x^{k+1}]PQ+[x^k](CQ'+DP') \;\;\;\;\;\;\;\; (12)
$$

对于 $(9)$：

$$
k[x^{k-2}]P'Q=[x^{k-3}]P'Q'+[x^k]PQ+[x^k]CQ \;\;\;\;\;\;\;\; (13)
$$

对于 $(10)$：

$$
(k-1)[x^{k-2}]PQ'=[x^{k-3}]P'Q'+[x^k]PQ+[x^k]DP \;\;\;\;\;\;\;\; (14)
$$

然而 $(11),(12),(13),(14)$ 式中，出现的 $PQ,P'Q,PQ',P'Q'$ 的系数，其次数有些凌乱，不便确定递推的顺序。

### 循迹

这时，观察到 $(12)$ 式的 $P'Q'$ 系数仅与 $PQ$ 相关；$(13),(14)$ 式的 $P'Q,PQ'$ 系数均仅与 $PQ,P'Q'$ 相关；

这意味着，假若将 $(12)$ 的 $P'Q'$ 系数代入 $(13),(14)$，再将 $(12),(13),(14)$ 的 $P'Q',P'Q,PQ'$ 系数代入 $(11)$，就得到了**仅与 $PQ$ 系数相关的递推式**！

我们需要非常小心地处理次数的平移。将 $(12)$ 代入 $(13)$ 消去 $P'Q'$：

$$
\begin{aligned}
k[x^{k-2}]P'Q&=\frac{1}{k}(k[x^k]PQ+[x^{k-1}](CQ'+DP'))+[x^k]PQ+[x^k]CQ \\
&=2[x^k]PQ+\frac{1}{k}[x^{k-1}](CQ'+DP')+[x^k]CQ \;\;\;\;\;\;\;\; (15)
\end{aligned}
$$

将 $(12)$ 代入 $(14)$ 消去 $P'Q'$：

$$
\begin{aligned}
(k-1)[x^{k-2}]PQ'&=\frac{1}{k}(k[x^k]PQ+[x^{k-1}](CQ'+DP'))+[x^k]PQ+[x^k]DP \\
&=2[x^k]PQ+\frac{1}{k}[x^{k-1}](CQ'+DP')+[x^k]DP \;\;\;\;\;\;\;\; (16)
\end{aligned}
$$

之后，将 $(12),(15),(16)$ 代入 $(11)$：

$$
\begin{aligned}
(k-1)(k-2)[x^{k-1}]PQ&=2[x^k]PQ+[x^k](CQ+DP) \\
&-2[x^{k-2}]P'Q \\
&-[x^{k-2}]PQ' \\
&+2[x^{k-3}]P'Q' \\
&=2[x^k]PQ+[x^k](CQ+DP) \\
&-\frac{2}{k}(2[x^k]PQ+\frac{1}{k}[x^{k-1}](CQ'+DP')+[x^k]CQ) \\
&-\frac{1}{k-1}(2[x^k]PQ+\frac{1}{k}[x^{k-1}](CQ'+DP')+[x^k]DP) \\
&+\frac{2}{k}(k[x^k]PQ+[x^{k-1}](CQ'+DP')) \\
&=(4-\frac{4}{k}-\frac{2}{k-1})[x^k]PQ \\
&+(-\frac{2}{k^2}-\frac{1}{(k-1)k}+\frac{2}{k})[x^{k-1}](CQ'+DP') \\
&+(1-\frac{2}{k})[x^k]CQ \\
&+(1-\frac{1}{k-1})[x^k]DP \;\;\;\;\;\;\;\; (17)
\end{aligned}
$$

由于 $CQ,DP,CQ',DP'$ 的单项系数均可 $O(1)$ 计算，因此 $(17)$ 式给出了 $O(n)$ 递推 $PQ$ 系数的算法。

至此我们在 $O(n)$ 的时间复杂度下计算了 $A$。

## $B$

接下来处理 $B$。记

$$
b_i=\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}(j-i-1)(j-i)
$$

我们希望 $O(n)$ 求出 $b_{1\dots n-1}$。式子不太美观，改写一下：

$$
\begin{aligned}
b_i&=\sum_{j=i}^{n-1}\frac{(j-1)!j!}{((j-i)!)^2}((j-i)^2-(j-i)) \\
&=\sum_{j=i+1}^{n-1}\frac{(j-1)!j!}{((j-i-1)!)^2}-\sum_{j=i+1}^{n-1}\frac{(j-1)!j!}{(j-i-1)!(j-i)!}
\end{aligned}
$$

注意 $j=i$ 的一项值为零。

拆分为两个求和号。前者和 $a_i$ 的形式相同，已经计算过了。后者则略有不同，记为 $c_i$。

$$
b_i=a_{i+1}-c_i
$$

问题化为计算 $c_{1\dots n-1}$。写出待卷积的多项式，发现其中一个多项式，就是计算 $A$ 时用到的 $P$。

$$
P=\sum_{i=1}^{n-1}(i-1)!i!x^i \\
R=\sum_{i=1}^{n-1}\frac{x^{-i}}{(i-1)!i!} \\
c_k=[x^k](PR) \;\;\;\;\;\;\;\; (18)
$$

使用与计算 $PQ$ 系数相同的方法，可以计算 $PR$ 的系数。然而再做一遍略有些繁琐，可否简单一点？

### 同心

注意到 $R$ 与已研究的 $Q$ 有关系：

$$
Q=\sum_{i=0}^{n-2}\frac{x^{-i}}{(i!)^2} \\
-xQ'=\sum_{i=1}^{n-2}\frac{x^{-i}}{(i-1)!i!} \\
R=-xQ'+\frac{x^{1-n}}{(n-2)!(n-1)!}
$$

记

$$
E=\frac{x^{1-n}}{(n-2)!(n-1)!}
$$

则

$$
R=-xQ'+E \;\;\;\;\;\;\;\; (19)
$$

将 $(19)$ 代入 $(18)$：

$$
\begin{aligned}
c_k&=[x^k]P(-xQ'+E) \\
&=[x^k](-xPQ'+PE) \\
&=-[x^{k-1}]PQ'+[x^k]PE
\end{aligned}
$$

$PE$ 的系数可以 $O(1)$ 提取（事实上不会贡献到 $c_{1\dots n-1}$ 上）。而 $PQ'$ 的系数已经计算过，我们援引 $(16)$ 式：

$$
(k-1)[x^{k-2}]PQ'=2[x^k]PQ+\frac{1}{k}[x^{k-1}](CQ'+DP')+[x^k]DP
$$

此时 $PQ$ 的系数已经递推求出，$CQ',DP',DP$ 的系数亦可 $O(1)$ 求出，因此可以 $O(1)$ 求出单项 $PQ'$ 的系数。

这样，求 $c_{1\dots n-1}$ 就做到了 $O(n)$，我们在 $O(n)$ 的时间复杂度下计算了 $B$。

最后，代回初始的式子，我们就 $O(n)$ 完成了整道题。

## Code

需要注意的是，上述所有推导可能在边界出现问题。为此，可以考虑特判 $n\le 4$，计算系数时，左右 $4$ 个系数按定义计算，中间的系数采用递推式。

注意需要线性求逆元。

[提交记录](https://www.luogu.com.cn/record/299999997)。

::::info[Code std]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 800004
#define ll long long
#define mod 998244353
int n;
ll fac[N],ifac[N],iv[N];
ll qpow(ll a,ll b,ll p){
	ll r=1;
	while(b)(b&1)&&(r=r*a%p),a=a*a%p,b>>=1;
	return r;
}
#define inv(x) (qpow(x,mod-2,mod))
ll p[N],q[N],pq[N],pqd[N];
inline ll getp(int deg){
	if(1<=deg&&deg<=n-1)return fac[deg-1]*fac[deg]%mod;
	else return 0;
}
inline ll getq(int deg){
	if(2-n<=deg&&deg<=0)return ifac[-deg]*ifac[-deg]%mod;
	else return 0;
}
inline ll getpd(int deg){
	return (deg+1)*getp(deg+1)%mod;
}
inline ll getqd(int deg){
	return (deg+1)*getq(deg+1)%mod;
}
inline ll getcq(int deg){
	return (fac[n-1]*fac[n]%mod*getq(deg-n)%mod-getq(deg-1)+mod)%mod;
}
inline ll getdp(int deg){
	return (-ifac[n-2]*ifac[n-2]%mod*getp(deg-(2-n))%mod+mod)%mod;
}
inline ll getcqd(int deg){
	return (fac[n-1]*fac[n]%mod*getqd(deg-n)%mod-getqd(deg-1)+mod)%mod;
}
inline ll getdpd(int deg){
	return (-ifac[n-2]*ifac[n-2]%mod*getpd(deg-(2-n))%mod+mod)%mod;
}
inline ll slvpqcd(int k){
	ll res=0;
	for(int j=k;j<=n-1;++j)res=(res+fac[j-1]*fac[j]%mod*ifac[j-k]%mod*ifac[j-k])%mod;
	return res;
}
inline ll getpr(int deg){
	return (1<=deg&&deg<=n-1)?pqd[deg-1]:0;
}
ll solve4(ll n){
    ll ans=0;
    for(int k=1;k<=4;++k)pq[k]=slvpqcd(k);
    for(int k=n-4;k<=n-1;++k)pq[k]=slvpqcd(k);
    pq[0]=pq[n]=0;
    for(ll k=n-4;k>=4;--k){
		pq[k-1]=((
		(4-4*iv[k]-2*iv[k-1])%mod*pq[k]%mod
		+(-2*iv[k]*iv[k]%mod-iv[k-1]*iv[k]%mod+2*iv[k])%mod*(getcqd(k-1)+getdpd(k-1))%mod
		+(1-2*iv[k])%mod*getcq(k)%mod
		+(1-iv[k-1])*getdp(k)%mod
		)%mod+mod)%mod*iv[k-1]%mod*iv[k-2]%mod;
	}
    for(int i=1;i<=n-1;++i)ans=(ans+
        i*(n-i-1)%mod*(n-i)%mod*fac[n-i-1]%mod
        *fac[n-i-1]%mod*pq[i]%mod)%mod;
        
    for(int k=2;k<=n;++k){
		pqd[k-2]=(2*pq[k]
		+iv[k]*(getcqd(k-1)+getdpd(k-1))%mod
		+getdp(k))%mod
		*iv[k-1]%mod;
	}
    for(int i=1;i<=n-1;++i)ans=(ans+mod-i*fac[n-i-1]%mod
        *fac[n-i-1]%mod*(pq[i+1]+getpr(i))%mod)%mod;
    ans=(ans+n*(n-1)/2%mod*fac[n-1]%mod*fac[n-1]%mod)%mod;
    return ans;
}
int main(){
    scanf("%d",&n);
    if(n==1)return puts("0"),0;
    if(n==2)return puts("1"),0;
    if(n==3)return puts("18"),0;
    if(n==4)return puts("392"),0;
    fac[0]=1;
    for(int i=1;i<=n;++i)fac[i]=fac[i-1]*i%mod;
    ifac[n]=inv(fac[n]);
    for(int i=n-1;i>=0;--i)ifac[i]=ifac[i+1]*(i+1)%mod;
    for(int i=1;i<=n;++i)iv[i]=ifac[i]*fac[i-1]%mod;
    printf("%lld\n",solve4(n));
    return 0;
}
```

::::

::::info[歌词]

马蹄破春寒　朝霞满笔端  
诗中人归来款款  
平地风乍起　韵脚都吹乱  
两泓秋水也起波澜

闲敲棋子共话　将灯花剪 | 长夏忽一梦  
落墨飞星　剑光映明月　 | 霜叶醉花红  
西出关阙　千树飞雪　折柳不曾歇  
斜阳孤照　离心伤别

诗中人　苍茫云海间  
数圆缺　风雨杳如年  
不敢问书笺　心事托鸿雁  
愿此生若只如初见

误拂弦悄悄将春水吹皱　
画中人把青梅嗅  
朱砂划乱　奈何天涯远走  
红妆艳色　难掩悲愁

漫漫长路向着　高山悬月 | 盛夏犹苦寒  
停步回望　故友与故园　 | 芳草萋萋然  
铺陈画卷　心中牵念　以丹青作结  
逆川远目　不舍昼夜

画中人　依旧桃花面  
琵琶泪　拨断五十弦  
笔端清光绝　自嘲不知倦  
入梦再逢　描摹眉眼

出悬泉　骏马锦车　漫漫黄沙　相伴于身侧 | 傲然持节　不堪回首拜别　莫作黄鹄与黄雀  
执掌称量天下者　也曾同嗅兰　　　　　　 | 椒花称颂千万岁　岂敢　曾同嗅兰  
殊不知悭缘难解　烟波散尽　断桥已断　　 | 柳浪如莺　长歌当换　情溺金山  
　　　　　　　　　　　　　　　　　　　 | 烟雨起烟波　断桥未断  
回忆如梦　也相循　枯荣如明灭　春秋相循 | 滴滴更漏落心上穿音　再相循　明灭自相循  

镜中人　定格在少年  
同心者　万里也并肩  
在火树银花照亮那瞬间  
忽忆起昔年　共一卷  

兜兜转转再趟一遍人间  
再同你看那弯旧月

::::
