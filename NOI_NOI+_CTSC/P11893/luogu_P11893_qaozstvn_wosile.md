这里是一个非常弱智的做法。

考虑容斥原理，那么设 $f(S)(S \subseteq \{0,1,2,3,4\})$ 表示我们只使用 $S$ 内的数，去掉所有数都出现这个限制的方案数，那么我们有：

$$ans=\sum\limits_{S}(-1)^{|S|+1}f(S)$$

然后我们惊奇的发现有 $32$ 个 $f(S)$ 要求。注意到可以根据 $0/1$ 的出现情况和 $3/4$ 的出现情况把 $S$ 分成 $6$ 类：

- AA：$0,1$ 均在 $S$ 中，$3,4$ 均在 $S$ 中；
- AB：$0,1$ 均在 $S$ 中，$3,4$ 不均在 $S$ 中（只出现一个或两者均不出现）；
- BA：$0$ 在 $S$ 中，$1$ 不在 $S$ 中，$3,4$ 均在 $S$ 中；
- BB：$0$ 在 $S$ 中，$1$ 不在 $S$ 中，$3,4$ 不均在 $S$ 中；
- CA：$0$ 不在 $S$ 中，$3,4$ 均在 $S$ 中；
- CB：$0$ 不在 $S$ 中，$3,4$ 不均在 $S$ 中。

手推一下可以发现，假如我们记 $g(S)=[0 \in S \lor 1 \in S]+[2 \in S]+[3 \in S \lor 4 \in S]$，确定若干个关键位置之后答案和 $g(S)^n$ 有关。那么以上每一类的答案都可以写成一个和 $g(S)$ 有关的式子。

具体的式子推法不再赘述，对于题目中所描述的限制，可以考虑枚举 $0$ 和 $3$ 最后一次出现的位置然后计数。详见代码。

值得注意的是，我们的式子中含有 $3^n$ 和 $2^n$，直接快速幂可能会超时，我们可以使用费马小定理，转而计算 $3^{n \bmod (10^9+6)}$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define mod 1000000007
#define moD 1000000006
int qp(int x,int y=mod-2){
    int ans=1;
    while(y){
        if(y&1)ans=1LL*ans*x%mod;
        x=1LL*x*x%mod;
        y>>=1;
    }
    return ans;
}
int p[5][5],m,m2;
// 这里的 p[i][j] 表示 i^(n-j)
int inv[5][5];
int AA(int x){
    return (p[x][0]+1LL*m*p[x][1]%mod+1LL*(mod+m-1)*(x-1)%mod*p[x][2]%mod+1LL*(mod+m-1)*(mod+m-2)%mod*(x-1)%mod*p[x][3]%mod+1LL*(mod+m-1)*p[x][2]%mod)%mod;
}
int AB(int x){
    return (1LL*(mod+m-1)*p[x][2]%mod*(x-1)%mod+p[x][0])%mod;
}
int BA(int x){
    return (p[x][1]+1LL*(x-1)*(mod+m-1)%mod*p[x][2]+1LL*(x-1)*p[x][1]%mod)%mod;
}
int BB(int x){
    return 1LL*(x-1)*p[x][1]%mod;
}
int CA(int x){
    return (p[x][0]+1LL*m*p[x][1])%mod;
}
int CB(int x){
    return p[x][0];
}
char s[10000005];
int main(){
    int l;
    inv[2][0]=inv[3][0]=1;
    for(int i=0;i<5;i++)inv[1][i]=1;
    inv[2][1]=qp(2),inv[3][1]=qp(3);
    for(int i=2;i<5;i++)inv[2][i]=1LL*inv[2][1]*inv[2][i-1]%mod,inv[3][i]=1LL*inv[3][1]*inv[3][i-1]%mod;
    scanf("%d",&l);
    scanf("%s",s+1);
    for(int i=1;i<=l;i++)m=(10LL*m+s[i]-'0')%mod;
    for(int i=1;i<=l;i++)m2=(10LL*m2+s[i]-'0')%moD;
    p[1][0]=1,p[2][0]=qp(2,m2),p[3][0]=qp(3,m2);

    for(int i=1;i<5;i++)for(int j=1;j<=3;j++)p[j][i]=1LL*p[j][0]*inv[j][i]%mod;
    int ans=0;
    for(int i=0;i<32;i++){
        int x=(!!(i&3))+(!!(i&4))+(!!(i&24));
        int val;
        if((i&27)==27)val=AA(x);
        else if((i&3)==3)val=AB(x);
        else if((i&25)==25)val=BA(x);
        else if((i&1)==1)val=BB(x);
        else if((i&24)==24)val=CA(x);
        else val=CB(x);
        if(__builtin_popcount(i)&1)ans=(ans+val)%mod;
        else ans=(ans-val+mod)%mod;
    }
    printf("%d",ans);
    return 0;
}
```
