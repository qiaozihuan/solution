首先虽然这是个期望，但是答案乘上的东西就是他的分母，所以相当于计算所有情况的贡献。

这个式子一看上去就很让人头晕眼花，首先是这个 $\max$，我们枚举一下哪个是 $\max$，设 $|I_{boy}-I_{girl}|$ 最大，那么我们写成以下形式：
$$
|I_{boy}-I_{girl}|\oplus I_{boy}\oplus I_{girl} \oplus A_{boy}\oplus A_{girl} \oplus G_{boy}   \oplus G_{girl}
$$

那么我们直接枚举 $I_{boy},I_{girl}$ 是 $V^2$ 的，下面考虑如何计算固定 $I_{boy},I_{girl}$ 且 $|I_{boy}-I_{girl}|$ 是最大的时候 $A_{boy}\oplus A_{girl}\oplus G_{boy}   \oplus G_{girl}$ 对答案的贡献。

考虑到二进制每个位互相不影响，于是拆开每个二进制位来做。

我们记 $cntA_{d,b}$ 为满足以下条件的 $(A_{boy},A_{girl})$ 的数量：

 - $|A_{boy}-A_{girl}|=d$。

 - 二进制下 $A_{boy} \oplus A_{girl}$ 的第 $b$ 位是 $1$。

再记 $sizA_{d}$ 为满足 $|A_{boy}-A_{girl}|=d$ 的 $(A_{boy},A_{girl})$ 的数量。

这个预处理 $V^2 \log V$ 即可解决。

于是对于 $|I_{boy}-I_{girl}|=d$ 的一对 $I_{boy},I_{girl}$，其在第 $b$ 位的答案为：

 - 二进制下 $I_{boy}\oplus I_{girl}\oplus d$ 的第 $b$ 位为 $1$： $(\sum_{i=0}^{d}cntA_{d,b}\sum_{i=0}^{d}cntG_{d,b}+\sum_{i=0}^{d}(sizA_{d}-cntA_{d,b})\sum_{i=0}^{d}(sizG_{d}-cntG_{d,b}))\cdot 2^b$。

 - 二进制下 $I_{boy}\oplus I_{girl}\oplus d$ 的第 $b$ 位为 $0$： $(\sum_{i=0}^{d}(sizA_{d}-cntA_{d,b})\sum_{i=0}^{d}cntG_{d,b}+\sum_{i=0}^{d}cntA_{d,b}\sum_{i=0}^{d}(sizG_{d}-cntG_{d,b}))\cdot 2^b$。

发现这个求和完全可以前缀和解决，那么就结束了。

显然 $|A_{boy}-A_{girl}|$ 为最大的情况和 $|I_{boy}-I_{girl}|$ 一样，重复地做即可。

时间复杂度 $V^2\log V$，下为代码：

::::info[代码]
```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#define int long long
using namespace std;
int t,u1[3],u2[3],cnt[3][2005][65],sum[3][2005][65],siz[3][2005],sumsiz[3][2005];
signed main(){
    cin>>t;
    for(int tt=1;tt<=t;tt++){
        memset(cnt,0,sizeof(cnt));memset(sum,0,sizeof(sum));memset(siz,0,sizeof(siz));memset(sumsiz,0,sizeof(sumsiz));
        cin>>u1[0]>>u1[1]>>u1[2]>>u2[0]>>u2[1]>>u2[2];
        for(int op=0;op<3;op++){
            for(int x=0;x<=u1[op];x++){
                for(int y=0;y<=u2[op];y++){
                    siz[op][abs(x-y)]++;
                    for(int i=0;i<11;i++){
                        if((x^y)&(1<<i)) cnt[op][abs(x-y)][i]++;
                    } 
                }
            }
            for(int i=0;i<=2000;i++){
                sumsiz[op][i]=siz[op][i];
                if(i>0) sumsiz[op][i]+=sumsiz[op][i-1];
                for(int j=0;j<11;j++){
                    sum[op][i][j]+=cnt[op][i][j];
                    if(i>0) sum[op][i][j]+=sum[op][i-1][j];
                }
            }
        }
        unsigned int ans=0;
        for(int d=0;d<=2000;d++){
            for(int op=0;op<3;op++){
                for(int x=0;x<=u1[op];x++){
                    if(x-d>=0&&x-d<=u2[op]){
                        int y=x-d;
                        int val=x^y^d;
                        for(int i=0;i<11;i++){
                            if(val&(1<<i)){
                                if(op==0){
                                    ans+=sum[1][d][i]*sum[2][d][i]*(1<<i);
                                    ans+=(sumsiz[1][d]-sum[1][d][i])*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                }else if(op==1){
                                    if(d>0){
                                        ans+=sum[0][d-1][i]*sum[2][d][i]*(1<<i);
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                    }
                                }else{
                                    if(d>0){
                                        ans+=sum[0][d-1][i]*sum[1][d-1][i]*(1<<i);
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*(sumsiz[1][d-1]-sum[1][d-1][i])*(1<<i);
                                    }
                                }
                            }else{
                                if(op==0){
                                    ans+=(sumsiz[1][d]-sum[1][d][i])*sum[2][d][i]*(1<<i);
                                    ans+=sum[1][d][i]*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                }else if(op==1){
                                    if(d>0){
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*sum[2][d][i]*(1<<i);
                                        ans+=sum[0][d-1][i]*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                    }
                                }else{
                                    if(d>0){
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*sum[1][d-1][i]*(1<<i);
                                        ans+=sum[0][d-1][i]*(sumsiz[1][d-1]-sum[1][d-1][i])*(1<<i);
                                    }
                                }
                            }
                        }
                    }
                    if(x+d<=u2[op]){
                        int y=x+d;
                        int val=x^y^d;
                        for(int i=0;i<11;i++){
                            if(val&(1<<i)){
                                if(op==0){
                                    ans+=sum[1][d][i]*sum[2][d][i]*(1<<i);
                                    ans+=(sumsiz[1][d]-sum[1][d][i])*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                }else if(op==1){
                                    if(d>0){
                                        ans+=sum[0][d-1][i]*sum[2][d][i]*(1<<i);
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                    }
                                }else{
                                    if(d>0){
                                        ans+=sum[0][d-1][i]*sum[1][d-1][i]*(1<<i);
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*(sumsiz[1][d-1]-sum[1][d-1][i])*(1<<i);
                                    }
                                }
                            }else{
                                if(op==0){
                                    ans+=(sumsiz[1][d]-sum[1][d][i])*sum[2][d][i]*(1<<i);
                                    ans+=sum[1][d][i]*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                }else if(op==1){
                                    if(d>0){
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*sum[2][d][i]*(1<<i);
                                        ans+=sum[0][d-1][i]*(sumsiz[2][d]-sum[2][d][i])*(1<<i);
                                    }
                                }else{
                                    if(d>0){
                                        ans+=(sumsiz[0][d-1]-sum[0][d-1][i])*sum[1][d-1][i]*(1<<i);
                                        ans+=sum[0][d-1][i]*(sumsiz[1][d-1]-sum[1][d-1][i])*(1<<i);
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        cout<<"Case #"<<tt<<": "<<ans<<'\n';
    }
    return 0;
}
```
::::
