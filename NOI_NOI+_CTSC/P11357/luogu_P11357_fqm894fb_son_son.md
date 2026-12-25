首先先考虑一下如何在 $3 \times n$ 次操作内做这件事。

因为序列是不停翻动的，所以不难感知到我们的最终构造应该形如连续做 $n$ 次一种操作之后再做 $n$ 次另一种。

在这里，我们把主视角切换到行。我们可以把这些数字按照值域分为 $n$ 类，其中第 $i$ 类最后将被放到第 $i$ 行。也就是从小到大。

我们希望在第二轮操作结束后，第一行全是第 $1$ 类点，第二行全是第 $2$ 类点以此类推。这样我们可以通过在第三轮操作中将行内升序排序以达到目的。

因此倒推我们需要在第一轮进行摆放，让每一列都是一个 $1$ 到 $n$ 的排列。这样第二轮操作给列内升序排序。这样我们便完成了 $3 \times n$ 的做法。

接下来考虑如何省掉一次。让我们从最后一轮入手。我们可以在之前做一些特殊处理使得最后我们只需要对前 $n-1$ 行做排序，最后一个自然升序。因为操作的上翻特性。我们需要提前让最后一行是 $0$ 到 $n-1$ 即可。

这并不困难。我们可以在开始之前，预先将 $0$ 填在第 $1$ 列，$1$ 填在第 $2$ 列以此类推。并在第二轮操作中，将 $1$ 类点，也就是最小的那些点放在最后一行，其余的再升序排序即可。这样我们便满足了之前的目标。

现在的问题是如何填出这个排列。

# 以下为乱搞做法

注意，其中乱搞指对于单次算法不能完全保证正确性，但通过随机化使得其事实上一定可以通过。

我们现在已经将第 $1$ 类填进去了对吧。接下来考虑如何填下一类点。因为每列有且仅有一个这类点，所以我们可以将 $n!$ 种填入方式全部枚举出来。

怎么判定这是否合法呢？

显然的，每个点想要去的位置不能已经被之前的点占用。

接下来可以发现变成了一个类似于填数独看看能不能推出来矛盾。

接下来的某一类点之讨论还没有填过的点。

首先，如果在一列中，某一类点只在一行内出现，那么说明这行必须要贡献出一个这一类的点。因为只在判合法，所以只需要维护行内不同类型点的个数即可。

其次，如果某一行的空格数等于行内还没填的点的个数，并且只有这一类点，则直接把它们全部填进去。

最终，如果出现一列中一类点没有了，则矛盾。

这与数独的核心区别在于很多情况无法填完整个盘面，导致只能从现有的表现出来合法的方案之中选一个。无法保证接下来也一定可以填。但随机下来概率高达成功概率 $99 \% $。复杂度看起来很高，实际上均摊下来甚至不到阶乘的量级。可以在 40 毫秒左右跑完，获得了 97 分。

最后可以加入随机化。失败后重新跑一遍这个算法，并改变全排列的顺序即可。这个概率在做几次后就可以忽略不计了。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,a[10][10];
long long ans[10][10],ji[10][10];
inline long long sol(long long x){
    return x/n+1;
}
long long vis[10],jj[10];
struct sss{
    long long x,y;
}peo[10];
long long falg,ansnow[10][10];
long long sum[10][10],wa[10][10];
mt19937 rng(time(0)^clock());
inline void p(long long nam){
    for(int i=1;i<=n;i++){
        if(ans[peo[i].x][jj[i]]!=-1)return;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++)sum[i][j]=0;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            ansnow[i][j]=ans[i][j];
            wa[i][j]=0;
            if(sol(a[i][j])>=nam)sum[i][sol(a[i][j])]++;
        }
    }
    for(int i=1;i<=n;i++){
        ansnow[peo[i].x][jj[i]]=a[peo[i].x][peo[i].y];
    }
    long long flag=1;
    while(flag){
        flag=0;
        for(int cl=nam+1;cl<=n;cl++){
            long long num=0;
            for(int j=1;j<=n;j++){
                if(wa[cl][j])continue;
                num=0;
                long long jjj;
                for(int i=1;i<=n;i++){
                    if(ansnow[i][j]==-1){
                        if(sum[i][cl])num++;
                        if(sum[i][cl])jjj=i;
                    }
                }
                if(num==0)return;
                else if(num==1){
                    flag=1;
                    sum[jjj][cl]--;
                    ansnow[jjj][j]=1;
                    wa[cl][j]=1;
                }
            }
        }
        if(flag==0){
            for(int cl=nam+1;cl<=n;cl++){
                for(int i=1;i<=n;i++){
                    if(sum[i][cl]==0)continue;
                    long long jj=0;
                    for(int j=1;j<=n;j++){
                        jj+=(ansnow[i][j]==-1);
                    }
                    if(jj==sum[i][cl] && jj!=0){
                        flag=1;
                        for(int j=1;j<=n;j++){
                            if(ansnow[i][j]==-1){
                                ansnow[i][j]=1;
                                wa[cl][j]=1;
                                sum[i][cl]=0;
                            }
                        }
                    }
                }
            }
        } 
    }
    falg=1;
    for(int i=1;i<=n;i++){
        ans[peo[i].x][jj[i]]=a[peo[i].x][peo[i].y];
    }
}
inline void dfs(long long nam,long long dep){
    if(falg==1)return;
    if(dep==n){
        p(nam);
        return;
    }
    long long xia[]={0,1,2,3,4,5,6,7,8,9};
    for(int i=1;i<=10;i++)swap(xia[rng()%n+1],xia[rng()%n+1]);
    for(int i=1;i<=n;i++){
        if(vis[xia[i]]==0){
            vis[xia[i]]=1;
            jj[dep+1]=xia[i];
            dfs(nam,dep+1);
            vis[xia[i]]=0;
        }
    }
}
inline long long sl(long long i){
    falg=0;
    long long top=0;
    for(int ii=1;ii<=n;ii++){
        for(int jj=1;jj<=n;jj++){
            if(sol(a[ii][jj])==i){
                peo[++top]=((sss){ii,jj});
            }
        }
    }
    dfs(i,0);
    if(falg==0)return 0;
    return 1;
}
int main(){
    scanf("%lld",&n);
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            scanf("%lld",&a[i][j]);
        }
    }
    while(1){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                ans[i][j]=-1;
            }
        }
        memset(ji,0,sizeof(ji));
        for(int k=1;k<=n;k++){
            long long jii,jij,nmin=0x3f3f3f3f3f3f3f3f;
            for(int i=1;i<=n;i++){
                for(int j=1;j<=n;j++){
                    if(a[i][j]<nmin && ji[i][j]==0){
                        jii=i,jij=j;
                        nmin=a[i][j];
                    }
                }
            }
            ans[jii][k]=nmin;
            ji[jii][jij]=1;
        }
        long long fflag=1;
        for(int i=2;i<=n;i++){//颜色
            if(sl(i)==0){
                fflag=0;
                break;
            }
        }
        if(fflag==1)break;
    }
    printf("%lld\n",3*n-1);
    for(int i=1;i<=n;i++){
        printf("D ");
        for(int j=1;j<=n;j++){
            printf("%lld ",ans[i][j]);
        }
        printf("\n");
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            a[i][j]=ans[i][j];
        }
    }
    for(int i=1;i<=n;i++){
        long long _[10];
        for(int j=1;j<=n;j++){
            _[j]=a[j][i];
        }
        sort(_+1,_+n+1);
        a[n][i]=_[1];
        for(int j=1;j<n;j++){
            a[j][i]=_[j+1];
        }
        printf("R ");
        for(int j=1;j<=n;j++){
            printf("%lld ",a[j][i]);
        }
        printf("\n");
    }
    for(int i=1;i<n;i++){
        long long _[10];
        for(int j=1;j<=n;j++){
            _[j]=a[i][j];
        }
        sort(_+1,_+n+1);
        printf("D ");
        for(int j=1;j<=n;j++){
            printf("%lld ",_[j]);
        }
        printf("\n");
    }
}
```
