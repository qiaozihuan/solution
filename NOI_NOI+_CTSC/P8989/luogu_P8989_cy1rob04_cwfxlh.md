# [P8989](https://www.luogu.com.cn/problem/P8989)        

发现期望要取模，于是必须想个办法直接算出最大期望步数。           


首先发现连的每条边肯定终点都是 1，这是显然的，于是记 $g_i$ 表示点 $i$ 向 1 连的边数，则考虑怎么算期望步数。令 $f_i$ 表示从 1 到 $i$ 期望走几步，期望步数就是 $f_n$。从 $i$ 到 $i+1$ 有 $g_i+1$ 条边，只有一条能成功走过去，其他的边都会重回原点，期望走 $g_i+1$ 次才成功，所以 $f_{i+1}=(g_i+1)(f_i+1)$。记 $G_i=g_i+1$，最后有：       

$$f_n=G_{n-1}(G_{n-2}(G_{n-3}(G_{n-4}\dots+1)+1)+1)$$      

$$f_n=\sum_{i=1}^{n-1}\prod_{j=i}^{n-1}G_j$$    

也就是说，期望步数是 G 的后缀积之和。       

问题变成了，将 $m+n-1$ 拆成 $n-1$ 个正整数，最大化它们的后缀积之和。         

首先否一个结论，答案不是直接平均分，本人最初以为是这个结果过不了样例。接下来开始推结论。     

首先序列不降，因为如果有 $G_i>G_{i+1}$ 交换显然更优。      

其次 $G_1$ 与 $G_{n-1}$ 差不超过 2（即极差不大于 2），原因可以通过分析将 $G_1+1$，将 $G_{n-1}-1$ 后发生的变化值得到。具体的，增加的值为：         

$$(G_{n-1}-G_1-1)\prod_{i=2}^{n-2}G_i-\sum_{i=2}^{n-1}\prod_{j=i}^{n-2}G_j$$          

将式子前半部分缩小为 $2\prod_{i=2}^{n-2}G_i$，发现如果 $G_2$ 到 $G_{n-2}$ 都 $>1$ 那么这个增加的值必定非负，于是调整显然更优。如果 $G_2=1$，那么找到最后一个 $=1$ 的位置 $x$，将 $G_x+1$，并将 $G_{n-1}-1$，可以通过同样的方式证明调整更优，并且同样缩小了极差。      

再来证明最后一条性质，如果 $m-n+1\ge2(n-1)$，那么 $G_1$ 是唯一的最小值。如果 $G_1=G_2$，那么将 $G_2+1$，并将 $G_1-1$，值不会变劣（并且如果第一个相同值连续段长度 $>2$ 的话会变得更优）。如果 $m-n+1<2(n-1)$，那么照上述方法调整的话会出现 $G_1=0$ 的情况，不符合要求，所以要特殊处理。          

综合这三条性质，已经可以具体的求出 $G$ 了。求答案的时候需要一个快速幂函数和求同底数幂的前缀和的函数，复杂度 $O(T\log m)$，记得特殊处理 $m-n+1<2(n-1)$。            

代码：           


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,m,mod,ans,k1,k2,k3,k4,k5,k6,k7,k8,k9;
int fstp(int X,int Y){int ret=1,bse=X%mod;while(Y){if(Y%2)ret=ret*bse%mod;bse=bse*bse%mod;Y/=2;}return ret;}
int getval(int X,int l,int r){
    if(X==1)return (r-l+1)%mod;
    if(X==0)return 0;
    int ret=(fstp(X,r+1)-fstp(X,l))%mod;
    ret=ret*fstp(X-1,mod-2)%mod;
    return ret;
}
void sol(){
    cin>>n>>m>>mod;
    if(n==1){cout<<0<<'\n';return;}
    if(m==0){cout<<(n-1)%mod<<'\n';return;}
    ans=0;
    n--;
    m+=n;
    if(m<2*n)ans=getval(2,1,m-n)+fstp(2,m-n)*(2*n-m);
    else{
        if(m%n==(n-1))ans=getval((m/n)+1,1,n-1)+fstp((m/n)+1,n-1)*((m/n)%mod);
        else{
            k1=(m/n);
            k3=(m%n)+1;
            k2=(n-1)-k3; 
            ans=(getval(k1+1,1,k3)+getval(k1,1,k2)*fstp(k1+1,k3))%mod;
            ans=(ans+(fstp(k1+1,k3)*fstp(k1,k2)%mod)*((k1-1)%mod))%mod;
        }
    }
    ans%=mod;
    ans+=mod;
    ans%=mod;
    cout<<ans<<'\n';
    return;
}
signed main(){
    ios::sync_with_stdio(false);
    cin>>T;
    while(T--)sol();
    return 0;
}
```
