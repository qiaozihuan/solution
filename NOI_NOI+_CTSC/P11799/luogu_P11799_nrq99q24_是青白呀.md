预处理出 $f_{i,j,0/1,0/1}$ 表示 $\le m$ 的所有数中，第 $i$ 位为 $0/1$ 且第 $j$ 位为 $0/1$ 的数的数量；$g_i$ 表示 $\le m$ 的所有数中，第 $i$ 位为 $1$ 的数的数量。可以使用数位 dp 求这两个数组，枚举首个 $<m$ 的位即可。

对于 $a_i=a_j$ 的情况，开个桶并利用 $g$ 数组特殊处理即可。下面只考虑 $a_i<a_j$ 的情况，注意求出来的值要乘 $2$。

考虑把所有 $a_i$ 插入 01 Trie，在 Trie 上枚举每一个 $a_i$，并枚举其与 $a_j$ 首个不同的位置。然后再枚举每一位，统计有多少个不同的 $k$ 和 $a_j$ 会在这一位上作出贡献，其中 $k$ 需要满足在当前位与 $a_i$ 相同，在贡献位与 $a_i$ 不同，个数可以利用预处理的 $f$ 简单求出；$a_j$ 需要满足在当前位与 $a_i$ 不同且在之前的位与 $a_i$ 相同，可以通过在 Trie 上维护子树中的元素个数快速得到。

总复杂度 $O(n\log^2V)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define int long long
#define qingbai qwq
using namespace std;
typedef long long ll;
const int N=2e5+5,M=2e6+5,mo=998244353,inf=(ll)1e18+7;
const double PI=acos(-1);
void read(int &a){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    a=x*w;
}
int n,m,a[N];
int ch[N*31][2],sz[N*31],cntp=1,rt=1;
int f[31][31][2][2],g[31];
int ans=0;
void insert(int &x,int dep,int v){
    if(!x)x=++cntp;
    if(!dep){
        sz[x]++;
        return;
    }
    insert(ch[x][(v>>(dep-1))&1],dep-1,v);
    sz[x]=sz[ch[x][0]]+sz[ch[x][1]];
}
void dfs(int x,int dep,int v){
    if(!x)return;
    if(!dep)return;
    int nxtv=(v>>(dep-1))&1;
    if(!nxtv){
        rep(j,0,29){
            if((v>>j)&1)ans+=f[dep-1][j][0][0]*sz[ch[x][1]]%mo*(1<<j);
            else ans+=f[dep-1][j][0][1]*sz[ch[x][1]]%mo*(1<<j);
            ans%=mo;
        }
    }
    else{
        rep(j,0,29){
            if((v>>j)&1)ans+=f[dep-1][j][1][0]*sz[ch[x][0]]%mo*(1<<j);
            else ans+=f[dep-1][j][1][1]*sz[ch[x][0]]%mo*(1<<j);
            ans%=mo;
        }
    }
    dfs(ch[x][nxtv],dep-1,v);
}
unordered_map<int,int>cnt;
signed main(){
    read(n),read(m);
    rep(i,1,n)
        read(a[i]),insert(rt,30,a[i]),cnt[a[i]]++;
    rep(i,0,29){
        if(!((m>>i)&1))continue;
        else g[i]++;
        rep(j,0,i-1)
            g[j]+=(1<<(i-1));
        rep(j,i+1,29)
            if((m>>j)&1)g[j]+=1<<i;
    }
    rep(i,0,29){
        rep(j,0,i-1){
            f[i][j][(m>>i)&1][(m>>j)&1]++;
            rep(k,0,29){
                if(!((m>>k)&1))continue;
                if(k>i){
                    rep(x,0,1){
                        rep(y,0,1)
                            f[i][j][x][y]+=1<<(k-2),f[i][j][x][y]%=mo;
                    }
                }
                else if(k==i){
                    rep(y,0,1)
                        f[i][j][0][y]+=1<<(k-1),f[i][j][0][y]%=mo;
                }
                else if(k>j){
                    rep(y,0,1)
                        f[i][j][(m>>i)&1][y]+=1<<(k-1),f[i][j][(m>>i)&1][y]%=mo;
                }
                else if(k==j)f[i][j][(m>>i)&1][0]+=1<<k,f[i][j][(m>>i)&1][0]%=mo;
                else f[i][j][(m>>i)&1][(m>>j)&1]+=1<<k,f[i][j][(m>>i)&1][(m>>j)&1]%=mo;
            }
        }
        f[i][i][0][0]=m+1-g[i],f[i][i][1][1]=g[i];
    }
    rep(i,0,29){
        rep(j,i+1,29){
            rep(x,0,1){
                rep(y,0,1)
                    f[i][j][x][y]=f[j][i][y][x];
            }
        }
    }
    rep(i,1,n)
        dfs(rt,30,a[i]);
    ans*=2,ans%=mo;        
    rep(i,1,n){
        rep(j,0,29){
            if((a[i]>>j)&1)ans+=(m+1-g[j])*cnt[a[i]]%mo*(1<<j);
            else ans+=g[j]*cnt[a[i]]%mo*(1<<j);
            ans%=mo;
        }
    }
    printf("%lld\n",ans);
    return 0;
}
```
