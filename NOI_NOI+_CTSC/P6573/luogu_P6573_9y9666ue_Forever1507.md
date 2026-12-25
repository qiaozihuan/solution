## P6573

简要题意：多次询问，任意查询有向图中两点最短路。特别的，图中所有边 $(a,b)$ 都满足 $\lfloor\frac{b}{k}\rfloor=1+\lfloor\frac{a}{k}\rfloor$。

感觉边的限制条件基本已经在明示做法了啊（？

考虑以块长为 $k$ 分块，就会发现一条边只会从左往右连接相邻的两个块，于是图上问题就转化成了一个序列问题。

只对相邻的位置有直接贡献的序列问题非常自然的想到倍增，具体来说：$f_{i,j,k,p}$ 表示第 $i$ 个块的第 $j$ 个点跳到第 $i+2^k$ 个块的第 $p$ 个点（为了方便理解才这么写，实际编写代码的过程中显然应该把 $i,j$ 压到一位里）的最小代价，转移的话直接合并就可以了。

然后查询的时候也是一个特别平凡的倍增，直接枚举最大能跳的步数直接跳就可以了。

时间复杂度 $O(n\log n k^2)$，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int k,n,m,o;
int f[50005][16][6];
#define pii pair<int,int>
#define fi first
#define se second
pii get(int x){
    return {x/k,x%k};
}
int calc(int i,int j){
    return i*k+j;
}
int ans[6],tmp[6];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>k>>n>>m>>o;
    memset(f,0x3f,sizeof(f));
    for(int i=1;i<=m;++i){
        int u,v,w;
        cin>>u>>v>>w;
        f[u][0][get(v).se]=w;
    }
    for(int len=1;len<=16;++len){
        for(int i=0;i+(1<<len)<=n/k;++i){
            for(int p=0;p<k;++p){
                for(int q=0;q<k;++q){
                    for(int t=0;t<k;++t){
                        f[calc(i,p)][len][q]=min(f[calc(i,p)][len][q],f[calc(i,p)][len-1][t]+f[calc(i+(1<<len-1),t)][len-1][q]);
                    }
                }
            }
        }
    }
    while(o--){
        int a,b;
        cin>>a>>b;
        if(get(a).fi>=get(b).fi){
            cout<<-1<<'\n';
            continue;
        }
        memset(ans,0x3f,sizeof(ans));
        ans[get(a).se]=0;
        int now=get(a).fi;
        for(int i=16;i>=0;--i){
            if(get(b).fi-now>=(1<<i)){
                memcpy(tmp,ans,sizeof(tmp));
                memset(ans,0x3f,sizeof(ans));
                for(int j=0;j<k;++j){
                    for(int p=0;p<k;++p){
                        ans[p]=min(ans[p],tmp[j]+f[calc(now,j)][i][p]);
                    }
                }
                now+=(1<<i);
            }
        }
        if(ans[get(b).se]>1e9)ans[get(b).se]=-1;
        cout<<ans[get(b).se]<<'\n';
    }
    return 0;
}
```
