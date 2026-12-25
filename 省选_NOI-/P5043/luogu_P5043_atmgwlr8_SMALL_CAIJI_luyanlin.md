瞄了一眼题解都是 Hash 做法，所以来水一解题解补一下。

### 前置芝士：最小表示

先讲解一下树的最小表示，在此之前先讲解一下树的括号化定理。

:::info[括号化定理]{open}
当 dfs 一棵树时，每遍历到一个节点，就在一个字符串中加入一个左括号，每遍历完一个点，就在字符串中加入一个右括号，遍历完整棵树后，那个全是括号的字符串就叫做括号序列，括号序列每个节点对应的左右括号一定配对，这个东西不难证，请读者自行证明。
:::

我们回到最小表示，最小表示就是所有合法括号序列中字典序最小的那个。

### 判断有根树同构

只要判断两棵树的最小表示是否相等即可。

### 解法

首先我们先思考如何求有根树的最小表示。因为本题数据范围小，可以直接枚举每个点求出以那个点为根的最小表示，然后再统计字典序最小的那个就可以了。当然如果要优化可以找到树的重心然后只要跑两遍 dfs 就可以求出树的最小表示了。

而我求有根树的最小表示的方式比较特殊。可以说我求的最小表示并一定严格意义上的最小表示。

在 dfs 每个节点的时候，我们记录他每个儿子的括号序列，并按照字典序排序并拼在一起，外面再套一层括号，得到该节点的最小表示。这个方式大概是没有问题的。

虽然这个方式的正确性我不会证，他可以求解这个问题我是会证的。

充分性：因为对于一样的同样的一些子树，他得到的括号序列显然一定是一样的（排序嘛）。

必要性：如果存在两棵树的最小表示不同，那么如果它们同构，那就会让两棵树的最小表示相同。

要讲的应该没了，没有什么公式，应该会更好理解一些吧。

放一下代码：

```c++
#include<bits/stdc++.h>
using namespace std;
map<string,int>mp;//用map存储最小表示是否在前面出现过以及出现的编号。
vector<int>vec[55];
int siz[55];
string s[55][55];
string dfs(int fa,int x){
    int tot=0;
    for (int v:vec[x]){
        if (v==fa)continue;
        s[x][++tot]=dfs(x,v);//这里要千万注意，s不要全局变量只开一维，那样会在dfs的时候s会在dfs的时候被更新。
    }
    sort(s[x]+1,s[x]+tot+1);
    string ans="(";
    for (int i=1;i<=tot;i++){
        ans+=s[x][i];
    }
    ans+=")";
    return ans;
}
int main() {
    int n;
    scanf("%d",&n);
    for (int i=1;i<=n;i++){
        int T;
        scanf("%d",&T);
        for (int i=1;i<=T;i++){
            vec[i].clear();
        }
        int fa;
        for (int i=1;i<=T;i++){
            scanf("%d",&fa);
            if (fa==0)continue;
            vec[fa].push_back(i);
            vec[i].push_back(fa);
        }
        string y="";
        for (int j=1;j<=T;j++){
            string ans=dfs(0,j);
            if (j==1)y=ans;
            else y=min(y,ans);
        }
        if (i==1){
            printf("1\n");
            mp[y]=1;
        }
        else{
            if (mp[y]!=0)printf("%d\n",mp[y]);
            else{
                printf("%d\n",i);
                mp[y]=i;
            }
        }
    }
    return 0;
}
```

不要脸求赞。
