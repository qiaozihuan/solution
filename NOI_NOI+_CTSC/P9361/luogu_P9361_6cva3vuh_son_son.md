注意到 $m \le 5$。

考虑暴力，可以让每个点向比自己低的人连边之后每次询问进行 bfs 最短路，$O(Q \times m\times n^2)$ 差得有点远。

注意到答案小于等于 $n$。

考虑一些贪心。我们最终的目的形如，经过一些跳跃后在第 $i$ 行我们跳到了 $y$ 的前面。因此我们可以考虑当我们确定一次跳跃要跳到某一行后最优该如何跳。

令当前在第 $i$ 行，我是 $x$ ，我能选的人有这场比赛中排名比我靠后的人们和我自己，根据贪心，我们需要找出这些人中在目标场次排名最靠前的人跳过去。

发现暴力找是 $O(m\times n^2)$ 的，但是注意如果我们对每场比赛都将排名从差向好枚举，我们要做的就是取一个前缀 min ，那这个东西一第推肯定 $O(m\times n)$ 即可。

现在我们已经有了每个人的第一步。现在可以考虑对于每个询问有什么更好的暴力。

因为最终的答案可能出现在任何一排，所以我们需要同时维护每一行最优能跳到哪里，初始化肯定是 $x$ 的每个分身处于每行的位置。

每一步，每个最优都可以考虑其他每一行作为下一步的终点并刷新那行的最优位置，我们可以重复做这个操作直到有一行成功。因为答案小于等于 $n$ ，所以至多拓展 $n$ 次，复杂度 $O(Q \times m \times n)$。

考虑如何将 $n$ 降到 $\log$。

依旧 st 表加倍增跳，定义 $st_{i,j,k}$ 表示，换了**小于等于** $2^i$ 个人，起始为名叫 $j$ 的人，最终要跳到 $k$ 行的最靠前排名是多少。

初始化就是每人的第一步。

转移 $st_{i,j,k}=\min(st_{i,j,k},st_{i-1,a_{p,st_{i-1,j,p}},k})$ ，其中 $p$ 为中转的行在哪。复杂度为 $O( \log_{}{n} \times n \times m^2)$。

对于查询，考虑 lca 同样的跳，$O(Q \times \log_{}{n} \times m)$。

注意，输出是求出答案的 $+2$ ，因为这个跳的步数是不包含第一步的，并且我跳到的位置需要先跳到那个小于 $y$ 的位置再跳到 $y$ 所以要 $+2$。

还需要注意，如果答案是 1 ，也就是在一行内 $x$ 就比 $y$ 高需要特判。

# AC code:

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[10][100005],rk[10][100005],st[6][20][6][100005],p[6],_[6];
int main(){
    scanf("%d%d",&n,&m);
    memset(st,0x3f,sizeof(st));
    for(int i=1;i<=m;i++){
        for(int j=1;j<=n;j++){
            scanf("%d",&a[i][j]);
            rk[i][a[i][j]]=j;
        }
    }
    for(int i=1;i<=m;++i){
        for(int j=1;j<=m;++j){
            int nmin=n+1;
            for(int k=n;k>=1;k--){
                nmin=min(nmin,rk[j][a[i][k]]);
                st[i][0][j][k]=nmin;
                
            }
        }
    }
    for(int f=1;f<=19;++f){
        for(int i=1;i<=m;++i){
            for(int j=1;j<=m;++j){
                for(int k=1;k<=n;k++){
                    for(int z=1;z<=m;++z){
                        st[i][f][j][k]=min(st[i][f][j][k],st[z][f-1][j][st[i][f-1][z][k]]);
                    }
                }
            }
        }
    }
    int q;
    scanf("%d",&q);
    
    while(q--){
        int x,y;
        scanf("%d%d",&x,&y);
        int flag=0;
        for(int i=1;i<=m;i++){
            if(rk[i][x]<rk[i][y]){
                flag=1;
            }
            p[i]=rk[i][x];
        }
        if(flag==1){
            printf("1\n");
            continue;
        }
        int ans=0;
        for(int f=19;f>=0;f--){
            memset(_,0x3f,sizeof(_));
            for(int i=1;i<=m;++i){
                for(int j=1;j<=m;++j){
                    _[j]=min(_[j],st[i][f][j][p[i]]);
                }
            }
            int flag=0;
            for(int i=1;i<=m;i++){
                if(_[i]<=rk[i][y])flag=1;
            }
            if(flag==0){
                ans+=(1<<f);
                for(int i=1;i<=m;i++){
                    p[i]=_[i];
                }
            }
            if(ans>n){
                printf("-1\n");
                ans=-1;
                break;

            }
        }
        if(ans!=-1) printf("%d\n",ans+2);
    }
}
```
