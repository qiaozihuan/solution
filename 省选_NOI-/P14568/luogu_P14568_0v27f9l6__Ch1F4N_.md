力大砖飞的做法，不太好写但是很好想到。

考虑插入 dp，从前往后考虑，前两类限制就是要求插入的数在最前面或者最后面，后两类限制就是要求插入的数必须于 $1,n$ 处于同一个段内，考虑设计 $dp_{i,j,0/1,0/1}$ 表示考虑前 $i$ 个数形成了 $j$ 个段并且 $1,n$ 是否在第一段，最后一段中，直接转移即可。时间复杂度 $O(n^2)$。

注意两个细节：

1. 只有一个段的时候往最后一个段的开头插入数可能会导致这个数出现在整个序列的开头，第一个段同理。

2. 插入第一个数的时候就算你预计是作为第一个段插入但是也有可能插入的数是 $n$，预计作为最后一个段插入同理。

代码写了详细注释。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 998244353;
const int maxn = 5e3+114;
int dp[maxn][2][2];//考虑 [1,i] j 个连续段 是否有包含了 1/n 的连续段
int g[maxn][2][2];
//不同的连续段之间至少有一个空位置供后面放
int n;
int ty[maxn];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    if(n==1){
        cout<<1<<"\n";
        return 0;
    }
    for(int i=1;i<=n;i++){
        cin>>ty[i];
    }
    dp[0][0][0]=1;
    for(int i=0;i<n;i++){
        for(int j=0;j<=i;j++){
            for(int l=0;l<2;l++){
                for(int r=0;r<2;r++){
                    //加入 i+1
                    if(ty[i+1]==0){
                        if(l==1) continue;
                        //前缀 min
                        //放在第一段前面
                            //是 1
                            if(j>0) g[j][1][r]=(g[j][1][r]+dp[j][l][r])%mod;
                            //不是 1
                            if(j>0) g[j][0][r]=(g[j][0][r]+dp[j][l][r])%mod;
                        //新开一段放在第一段前面
                            //是 1
                            g[j+1][1][r]=(g[j+1][1][r]+dp[j][l][r])%mod;
                            if(j==0&&r==0){
                                //是 n
                                g[j+1][l][1]=(g[j+1][l][1]+dp[j][l][r])%mod;
                            }
                            //不是 1
                            g[j+1][0][r]=(g[j+1][0][r]+dp[j][l][r])%mod;
                    }else if(ty[i+1]==1){
                        if(r==1) continue;
                        //前缀 max
                        //放在最后一段后面
                            //是 n
                            if(j>0) g[j][l][1]=(g[j][l][1]+dp[j][l][r])%mod;
                            //不是 n
                            if(j>0) g[j][l][0]=(g[j][l][0]+dp[j][l][r])%mod;
                        //新开一段放在最后一段后面
                            //是 n
                            g[j+1][l][1]=(g[j+1][l][1]+dp[j][l][r])%mod;
                            if(j==0&&l==0){
                                g[j+1][1][r]=(g[j+1][1][r]+dp[j][l][r])%mod;
                            }
                            //不是 n
                            g[j+1][l][0]=(g[j+1][l][0]+dp[j][l][r])%mod;
                    }else if(ty[i+1]==2){
                        //后缀 min
                        if(l==0){
                            //自己一定是 1
                                //放在第一段前面
                                if(j>0) g[j][1][r]=(g[j][1][r]+dp[j][l][r])%mod;
                                //新开一段放在第一段前面    
                                g[j+1][1][r]=(g[j+1][1][r]+dp[j][l][r])%mod;
                        }else{
                            //一定要放在第一段后面
                                //不合并第一段第二段
                                if(j>0){
                                    if(j>1) g[j][l][r]=(g[j][l][r]+dp[j][l][r])%mod;
                                    else if(r==0){
                                        //此时会对结尾产生影响
                                        g[j][l][0]=(g[j][l][0]+dp[j][l][r])%mod;
                                        g[j][l][1]=(g[j][l][1]+dp[j][l][r])%mod;
                                    }
                                }
                                //合并第一段第二段
                                if(j>1) g[j-1][l][r]=(g[j-1][l][r]+dp[j][l][r])%mod;
                        }
                    }else{
                        //后缀 max
                        if(r==0){
                            //自己一定是 n
                                //放在最后一段后面
                                if(j>0) g[j][l][1]=(g[j][l][1]+dp[j][l][r])%mod;
                                //新开一段放在最后一段后面
                                g[j+1][l][1]=(g[j+1][l][1]+dp[j][l][r])%mod;
                        }else{
                            //一定要放在最后一段前面
                                //不合并最后一段和倒数第二段
                                if(j>0){
                                    if(j>1) g[j][l][r]=(g[j][l][r]+dp[j][l][r])%mod;
                                    else if(l==0){
                                        //此时会对开头产生影响
                                        g[j][0][r]=(g[j][0][r]+dp[j][l][r])%mod;
                                        g[j][1][r]=(g[j][1][r]+dp[j][l][r])%mod;
                                    }
                                }
                                //合并最后一段和倒数第二段
                                if(j>1) g[j-1][l][r]=(g[j-1][l][r]+dp[j][l][r])%mod;
                        }
                    }
                }
            }
        }
        for(int j=0;j<=n;j++){
            for(int l=0;l<2;l++){
                for(int r=0;r<2;r++){
                    dp[j][l][r]=g[j][l][r];
                    g[j][l][r]=0;
                }
            }
        }
    }
    cout<<dp[1][1][1]<<"\n";
    return 0;
}
```
