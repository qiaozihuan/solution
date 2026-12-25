假设这个文本编辑器非常的菜，他在一行最左最右不支持操作，那么这个题的答案就很明了，我们能够借助的跳板仅有“每次换行的时候和当前行所能容纳的最大值”，只需要枚举一行，然后跑到那一行去，再从那一行暴跑到终点就可以了。

可惜这个文本编辑器虽然很菜但是其实也不是很菜，他可以左右换行，但是我们马上就发现，这个左右换行操作最多做两次。

因为很容易就能发现，我与其进行多次左右换行，还不如在我在某一行开头的时候直接跳到我在不断左右换行之后到达的终点。

然后就是模拟了，找一行中转一下，然后直接跑过去就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=2e9;
int T;
int n,stx,sty,edx,edy;
int A[1000005];
int to0[1000005];
int ton[1000005];
int main(){
    // freopen("secret.in","r",stdin);
    // freopen("secret.out","w",stdout);
    // scanf("%d",&T);
    T=1;
    while(T--){
        scanf("%d",&n);
        scanf("%d%d%d%d",&stx,&sty,&edx,&edy);
        for(int i=1;i<=n;i++){
            scanf("%d",&A[i]);
        }
        for(int i=1;i<=n;i++)to0[i]=ton[i]=inf;
        int nowy=sty;
        for(int i=stx-1;i>=1;i--){
            //计算从(stx,sty)到(i,0)的最短距离，最小值？
            //这里用这个东西计算一下，然后后面用距离更新，正着反着跑吧，反正。
            nowy=min(nowy,A[i]+1);
            int len=(stx-i)+(A[i]+1-nowy)+1;
            to0[i+1]=len;
        }
        nowy=sty;
        for(int i=stx;i<n;i++){
            nowy=min(nowy,A[i]+1);
            int len=(i-stx)+(A[i]+1-nowy)+1;
            to0[i+1]=len;
        }
        nowy=sty;
        for(int i=stx-1;i>=1;i--){
            nowy=min(nowy,A[i]+1);
            to0[i]=min(to0[i],(stx-i)+(nowy-1));
        }
        nowy=sty;
        for(int i=stx;i<=n;i++){
            nowy=min(nowy,A[i]+1);
            to0[i]=min(to0[i],(i-stx)+(nowy-1));
            // printf("%d %d %d %d\n",i,nowy,stx,to0[i]);
        }
        // for(int i=1;i<=n;i++){
        //     printf("%d ",to0[i]);
        // }
        // puts("");
        for(int i=2;i<=n;i++){
            to0[i]=min(to0[i],to0[i-1]+1);
        }
        for(int i=n-1;i>=1;i--){
            to0[i]=min(to0[i],to0[i+1]+1);
        }
        // for(int i=1;i<=n;i++){
        //     printf("%d ",to0[i]);
        // }
        // puts("");
        //如果只是要到行末，不见得要过0
        //------------------------------------------------
        ton[n]=to0[n];
        for(int i=1;i<n;i++){
            ton[i]=to0[i+1]+1;
        }
        nowy=sty;
        for(int i=stx;i>=1;i--){
            nowy=min(nowy,A[i]+1);
            ton[i]=min(ton[i],(stx-i)+(A[i]+1-nowy));
        }
        nowy=sty;
        for(int i=stx;i<=n;i++){
            nowy=min(nowy,A[i]+1);
            ton[i]=min(ton[i],(i-stx)+(A[i]+1-nowy));
        }
        // for(int i=1;i<=n;i++){
        //     ;
        // }
        // for(int i=1;i<=n;i++){
        //     printf("%d ",ton[i]);
        // }
        // puts("");
        int Min=inf,ans=inf;
        for(int i=edx;i>=1;i--){
            Min=min(Min,A[i]+1);
            ans=min(ans,to0[i]+(edx-i)+(edy-1));//直接走过来，或者是从n过来
            ans=min(ans,ton[i]+(edx-i)+abs(Min-edy));
        }
        Min=inf;
        for(int i=edx;i<=n;i++){
            Min=min(Min,A[i]+1);
            ans=min(ans,to0[i]+(i-edx)+(edy-1));
            ans=min(ans,ton[i]+(i-edx)+abs(Min-edy));
        }
        Min=sty;
        if(stx==edx)ans=min(ans,abs(edy-sty));
        if(stx<edx){
            for(int i=stx+1;i<=edx;i++)Min=min(Min,A[i]+1);
            ans=min(ans,abs(stx-edx)+abs(Min-edy));
        }
        if(stx>edx){
            for(int i=edx;i<stx;i++)Min=min(Min,A[i]+1);
            ans=min(ans,abs(stx-edx)+abs(Min-edy));
        }
        printf("%d\n",ans);
    }
    return 0;
}
/*
观察容易发现，跳跃最多发生两次，一次跳出，一次跳进。

考虑对于一个下标什么时候跳进比较好。

容易发现跳进一定是作为一个末尾出现的，对于每个末尾我们都能计算出跳进之后要走的距离，问题就变成了跳过来的最快距离。

有两种方案，一种是直接走过来，另一种是跳过来，其实都好计算。

然后跳进了之后，再想要计算到终点的距离，其实用最小值算两遍就做完了。

考虑我想跳到开头，有三种可能性：

1. 我直接跳
2. 我跳到我后面的第一个比我小的值，然后跳行
3. 我跳到我前面的第一个比我小的值，然后跳行
4. 我跳到一个反正离结尾比较近的地方，然后跳结尾。
容易发现一种权值贡献只要有就行，不管在哪里贡献都是满的。

显然不可以统计从别的地方的最小值跳过来的答案，因为这个东西早就贡献了。

然后再统计一下最大值，这个东西其实就是好统计的了，先用最小值更新一轮，然后我再去更新直接走的。

最后怎么统计到达终点的路程？

考虑和最小值最大值都谈一谈。直接走过来的路程可以直接计算。

时间复杂度O(n)
1
3
2 329297073
2 34677903
3369004 342250692 0 
*/
```
