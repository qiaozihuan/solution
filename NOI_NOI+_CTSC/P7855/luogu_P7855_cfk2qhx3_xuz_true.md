### 思路

首先手推一下得出一个简单结论：

称人 1 和 2 之间的人为一段区间。

这段区间被分成两个连续段，一段卷，一段颓。

由于所有暂人一开始都是卷态（我们这样钦定显然最优），区间中的颓态只有可能是暂颓人被恒颓人感染，进而传播给一群暂颓人，所以最靠近恒颓人的暂卷人会阻碍这一传播。

答案形如：

`1 4 3 4 3 | 4 4 4 4 2`

考虑交换带来的影响。

在上面那一段区间交换一次，发现最优为：

`1 4 3 4 4 4 4 4 3 | 2`

将那个分界点直接扔到区间的边界（即与最右边的 4 交换），卷态就可以最多。

但是我们还漏了一种情况：

若一个区间一个暂卷人都没有，我们可以直接扔进去一个暂卷人占领该区间。

一个显然的事情是有一些 3 根本没有用，只有在分界处的 3 是有意义的。将这些没有用的 3 称作冗余 3，有用的分界处的 3 称作关键 3。

冗余 3 对答案没有贡献，所以我们一开始可以用冗余 3 占领空区间，这是比用关键 3 占领优的。

如：

`1 4 3 4 3 4 4 4 4 2 4 4 4 4 1`

若希望占领空区间：

`1 4 4 4 3 4 4 4 4 2 3 4 4 4 1`

即可不耗费代价并将后一个区间占领。

但是还是有特殊情况：

若冗余 3 不够用了，用关键 3 更优时，需要使用关键 3。

这样会导致多出一个空区间（这个区间前面的 3 都是冗余的，肯定早就用完了）。

那么考虑用堆维护，出现这种情况时将新的空区间加入即可。本质类似反悔贪心。

综上所述，我们一共有 3 种选择：

- 关键 3 移动到右端点
- 冗余 3 占领空区间
- 关键 3 占领空区间

三种情况取最大值即可。

还有讲的不清楚的地方就看代码吧。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 2000005
int n,k,a[N],L[N],R[N],tot,vis[N],Vis[N],len[N],ans,cnt;
priority_queue<int>q;//空区间大小
priority_queue<pair<int,int>>qa,qb;
//qa表示将这一段的关键3移到右端点的价值
//qb表示清空这一段的损失
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;for(int i=1;i<=n;i++)cin>>a[i],ans+=(a[i]==1);
    for(int i=1;i<=n;i++)if(a[i]<=2){R[tot]=i-1;L[++tot]=i+1;vis[tot]=a[i];}
    tot--;//将区间拆出来，vis记录哪边是1，vis[i]
    for(int i=1;i<=tot;i++){
        if(vis[i]==1){
            bool fl=0;
            for(int j=R[i];j>=L[i];j--){
                if(a[j]==3){
                    if(!fl){
                        fl=1;int x=j-L[i]+1;
                        ans+=x;qa.push({R[i]-L[i]+1-x,j});
                        qb.push({-x,j});//丢掉这个关键3损失一整段
                        len[j]=R[i]-L[i]+1;//用于加入新的空区间
                    }
                    else cnt++;
                }
            }
            if(!fl)q.push(R[i]-L[i]+1);
        }
        else{
            bool fl=0;
            for(int j=L[i];j<=R[i];j++){
                if(a[j]==3){
                    if(!fl){
                        fl=1;int x=R[i]-j+1;
                        ans+=x;qa.push({R[i]-L[i]+1-x,j});
                        qb.push({-x,j});
                        len[j]=R[i]-L[i]+1;
                    }
                    else cnt++;//cnt记录冗余3个数
                }
            }
            if(!fl)q.push(R[i]-L[i]+1);//记录空区间
        }
    }
    for(int i=1;i<=k;i++){
        while(!qa.empty() && Vis[qa.top().second])qa.pop();
        while(!qb.empty() && Vis[qb.top().second])qb.pop();
        //在qa中被取过的就肯定不会再被移到另一个区间了
        int bst=-1,op=0;
        if(!qa.empty()){
            int v=qa.top().first;
            if(v>bst)bst=v,op=1;
        }
        if(cnt && !q.empty()){
            int v=q.top();
            if(v>bst)bst=v,op=2;
        }
        if(!qb.empty() && !q.empty()){
            int v=q.top()+qb.top().first;//价值减去损失
            if(v>bst)bst=v,op=3;
        }
        //三种情况取最大值
        //1.关键3移动到右端点
        //2.冗余3占领空区间
        //3.关键3占领空区间
        if(bst<=0)break;ans+=bst;
        if(op==1){Vis[qa.top().second]=1;}
        if(op==2){cnt--;q.pop();}
        if(op==3){Vis[qb.top().second]=1;q.pop();q.push(len[qb.top().second]);}
    }
    cout<<ans<<'\n';
    return 0;
}
```
:::
