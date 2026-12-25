# 带权并查集+dp
**_~~本蒟蒻的第一篇题解~~_** 

大家都在用二分图，~~但我不会用~~，所以我就来写篇带权并查集吧！

---
### 题意

这题讲的其实就是一共有 $n$ 个人，分 2 组，没有双向关系的人不能放一起，求 2 组人数差最少的一种方案。无解输出 ```No solution```。


---

### 思路

为方便理解，若两个人之间没有双向关系，则在他们之间连一条边。那么最后，整个图将会由若干个连通块组成，连通块中只要有一个节点的阵营确定，那么这个连通块中节点阵营都可以确定。处理出一个一个连通块中，两个对立阵营分别的人数，然后跑 dp 就好，不过要记得记录转移路径。

显而易见，处理连通块中阵营人数有多种方法，你甚至可以用 bfs（~~我是不是可以再出一篇 bfs+dp~~）。而在此处我选择了使用带权并查集，直接在线处理。


---

### 代码+解释
 _**find 函数**_ 

$team_i$ 代表 $i$ 与父亲的关系，$0$ 代表同一阵营，$1$ 代表不同阵营。

```cpp
int find(int u){
    if(fa[u]!=u){
        int f=find(fa[u]);
        team[u]^=team[fa[u]]; 
        fa[u]=f;
    } 
    return fa[u];
}
```
与正常并查集的区别就在 $team_i$ 值的修改，需要保证与原本的父亲的关系不变。原父亲的值一定是 $0$（$team$ 数组预处理为 $0$），当父亲改变后值变为 $1$，经过异或，带动当前节点一起改变。

 _**并集**_

 
```cpp
int fi=find(i),fj=find(j);
if(fi!=fj){
    fa[fi]=fj;
    team[fi]^=team[i]^team[j]^1;
}else if(team[i]==team[j]){
    printf("No solution");
    return 0;
}
```

首先处理 $i,j$ 不在同一集，$team_{fi}$ 的值需要因 $team_i$ 和 $team_j$ 的值而改变。如果他们值一样则需要改变 $team_{fi}$ 值，才能使并集后他们的值不一样，否则不用改变。

如果 $i,j$ 在一集，那么就不用并集了，但需要检查 $team_i$ 和 $team_j$ ，确保不一样，否则说明产生了冲突，进入无解情况，输出 ```No solution```。

**dp**

比较基础的 dp，但还是讲一下。

$dp_{i,j,k}$ 代表处理完以 $1$~$i$ 作为父亲的集，并选择了在当前集中 $team$ 值为 $k$ 的阵营人数后，刚好有 $j$ 人。

对于每个集，可以选择两个阵营中其中一个，加上人数转移，其实就是把另一个阵营加到了剩下那组里

~~用了三维数组纯属方便记录路径（）~~

（假设以 $i$ 为父亲的集中的两个阵营角色，已经分别预处理在了 $ve_{i,0}$ 和 $ve_{i,1}$ 这两个 vector 中）


```cpp
    dp[0][0][0]=dp[0][0][1]=1;
    for(int i=1;i<=n;i++)
        for(int j=0;j<=n/2;j++)
            for(int k=0;k<=1;k++) if(j-ve[i][k].size()>=0){
                dp[i][j][k]=dp[i-1][j-ve[i][k].size()][0]|dp[i-1][j-ve[i][k].size()][1]; 
                if(i==n&&dp[i][j][k]) mx=max(mx,j); 
            }
```

最后答案就是 $i=n$，并且 $j$ 最接近 $\frac{n}{2}$ 的那条路径了，直接看 $k$ 填 $0$ 或 $1$ 哪个有值，就选哪个，然后将 $j$ 减去对应阵营的人数，一步步往回推就好。

**完整代码**


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,mx=0,fa[110],team[110],vis[110],rel[110][110],dp[110][110][2];
vector<int> ve[110][2];

int find(int u){
    if(fa[u]!=u){
        int f=find(fa[u]);
        team[u]^=team[fa[u]]; 
        fa[u]=f;
    } 
    return fa[u];
}
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++)
        for(int j=-1;j;rel[i][j]=1) scanf("%d",&j);
    for(int i=1;i<=n;i++) fa[i]=i;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++) if(i!=j&&!rel[i][j]){
            int fi=find(i),fj=find(j);
            if(fi!=fj){
                fa[fi]=fj;
                team[fi]^=team[i]^team[j]^1;
            }else if(team[i]==team[j]){
                printf("No solution");
                return 0;
            }
        } 
    for(int i=1;i<=n;i++) ve[find(i)][team[i]].push_back(i);
    dp[0][0][0]=dp[0][0][1]=1;
    for(int i=1;i<=n;i++)
        for(int j=0;j<=n/2;j++)
            for(int k=0;k<=1;k++) if(j-ve[i][k].size()>=0){
                dp[i][j][k]=dp[i-1][j-ve[i][k].size()][0]|dp[i-1][j-ve[i][k].size()][1]; 
                if(i==n&&dp[i][j][k]) mx=max(mx,j); 
            }
    int cnt=0;
    for(int i=n;i>=1;i--){
        for(int j=0;j<=1;j++){
            if(dp[i][mx][j]){
                for(int k:ve[i][j]) vis[k]=1,cnt++;
                mx-=ve[i][j].size();
                break;  
            }
        } 
    }
    printf("%d ",cnt);
    for(int i=1;i<=n;i++) if(vis[i]) printf("%d ",i);
    printf("\n%d ",n-cnt);
    for(int i=1;i<=n;i++) if(!vis[i]) printf("%d ",i);
	return 0;
}
```


---

 **谢谢观看**

**Thank you for your time**
