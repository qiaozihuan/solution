神秘题目。

先考虑如何求出 $f(i)$。发现操作是把数按位划分为若干区间，然后对每个区间的值求和。

因此，我们可以使用 DP 求出 $f(i)$。但是一个更简单的方法是贪心，从低位往高位考虑并维护当前的和 $sum$，在加入一位时如果 $sum$ 能变大就让 $sum$ 变大，否则新开一位。

考虑使用 DP 描述这个限制，$f_{i,j,0/1/2},g_{i,j,0/1/2}$ 表示考虑到第 $i$ 位，当前的和为 $j$，与后 $i$ 位的大小关系是 $0/1/2$（表示小于，等于，大于）的**位值和**和答案。 

转移时可以枚举第 $i$ 位填 $j$，然后分类讨论大小关系和是否要新开一位，$f$ 对 $f$ 的转移系数需要根据是否新开一位设为 $1$ 或 $B$，$g$ 对 $g$ 的转移系数是 $1$，$f$ 对 $g$ 的转移系数是 $j$ 或 $jB$。

这样就有一个 $O(nB^2)$ 的做法。

考虑优化，发现转移到的 $j$ 是 $O(1)$ 段连续区间，可以使用差分维护。

对于 $f$ 对 $g$ 系数为 $j$ 的转移，发现转移到的 $j$ 和枚举的 $j$ 的差值固定，这一步可以直接差分维护，对于剩下的部分，在处理完 $i-1$ 对 $i$ 的转移后统一加上即可。

这样复杂度是 $O(nB)$，常数有一点大，我的赛时代码获得了 TLE on #4 的成绩。

事实上我赛后 AC 的一版代码在赛时的基础上加了若干 `inline`，并更换了若干数组的位置。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10,mod=998244353,iv2=(mod+1)/2;
bool Mbg;
int B,n1,n2,n;
int v1[N],v2[N];
int f[2][N][3],g[2][N][3];
inline void Add(int &a,int b){a+=b;if(a>=mod) a-=mod;}
inline void Sub(int &a,int b){a-=b;if(a<0) a+=mod;}
int DP(int *arr){
    for(int i=0;i<=B;i++)for(int j=0;j<=2;j++)f[0][i][j]=0,g[0][i][j]=0;
    f[0][0][1]=1;
    for(int i=1;i<=n;i++){
        for(int j=0;j<=B;j++){
            for(int o=0;o<=2;o++){
                f[i&1][j][o]=0;
                g[i&1][j][o]=0;
            }
        }
        for(int j=0;j<B;j++){
            int lim=B-1-j;
            for(int o=0;o<=2;o++){
                //(1ll*(mod-j)*f[i-1][o][j]+g[i-1][o][j])%mod;
                //v<arr[i]
                int val1=(1ll*(mod-j)*f[(i-1)&1][j][o]+g[(i-1)&1][j][o])%mod;
                int val2=1ll*f[(i-1)&1][j][o]*B%mod;
                int val3=f[(i-1)&1][j][o];
                int val4=g[(i-1)&1][j][o];
                if(arr[i]){
                    int pos=min(lim,arr[i]-1);
                    //cout<<i<<' '<<j<<' '<<o<<' '<<pos<<endl;
                    Add(f[i&1][j][0],val3);
                    Add(g[i&1][j][0],val1);
                    Sub(f[i&1][j+pos+1][0],val3);
                    Sub(g[i&1][j+pos+1][0],val1);
                    Add(f[i&1][pos+1][0],val2);
                    Add(g[i&1][pos+1][0],val4);
                    Sub(f[i&1][arr[i]][0],val2);
                    Sub(g[i&1][arr[i]][0],val4);
                }
                //v>arr[i]
                if(arr[i]<B-1){
                    int pos=max(lim,arr[i]);
                    if(pos>arr[i]){
                        Add(f[i&1][j+arr[i]+1][2],val3);
                        Add(g[i&1][j+arr[i]+1][2],val1);
                        Sub(f[i&1][j+pos+1][2],val3);
                        Sub(g[i&1][j+pos+1][2],val1);
                    }
                    Add(f[i&1][pos+1][2],val2);
                    Add(g[i&1][pos+1][2],val4);
                    Sub(f[i&1][B][2],val2);
                    Sub(g[i&1][B][2],val4);
                }
                if(j+arr[i]<B){
                    Add(f[i&1][j+arr[i]][o],val3);
                    Sub(f[i&1][j+arr[i]+1][o],val3);
                    Add(g[i&1][j+arr[i]][o],val1);
                    Sub(g[i&1][j+arr[i]+1][o],val1);
                }else{
                    Add(f[i&1][arr[i]][o],val2);
                    Sub(f[i&1][arr[i]+1][o],val2);
                    Add(g[i&1][arr[i]][o],val4);
                    Sub(g[i&1][arr[i]+1][o],val4);
                }
            }
        }
        for(int j=0;j<B;j++){
            for(int o=0;o<=2;o++){
                Add(f[i&1][j+1][o],f[i&1][j][o]);
                Add(g[i&1][j+1][o],g[i&1][j][o]);
                Add(g[i&1][j][o],1ll*j*f[i&1][j][o]%mod);
                //cout<<i<<' '<<j<<' '<<o<<' '<<g[i&1][j][o]<<' '<<f[i&1][j][o]<<endl;
            }
        }
        
    }
    int ans=0;
    for(int i=0;i<B;i++)Add(ans,g[n&1][i][0]),Add(ans,g[n&1][i][1]);
    return ans;
}
void slv(){
    cin>>B;
    cin>>n1;
    for(int i=1;i<=n1;i++) cin>>v1[i];
    cin>>n2;
    for(int i=1;i<=n2;i++) cin>>v2[i];
    int flg=0;
    for(int i=1;i<=n1;i++){
        if(v1[i]==0){
            v1[i]=B-1;
        }else{
            v1[i]--;break;
        }
    }n=max(n1,n2);
    int ans=(DP(v2)+mod-DP(v1))%mod;
    cout<<ans<<'\n';
    for(int i=1;i<=max(n1,n2);i++) v1[i]=0,v2[i]=0;
}
bool Med;
int main(){
    //freopen("pocket.in","r",stdin);
    //freopen("pocket.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t;cin>>t;
    while(t--) slv();cout.flush();
    return 0;
}
```
