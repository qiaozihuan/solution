首先把每种樱桃看作一个二进制位，则相当于每个点拥有一个 $[0,2^m)$ 之间的整数，需要让所有“主干枝”上节点数值按位或的结果（以下称为它的权值）相同。

设所有非叶子节点（包括根）的数值按位或的结果是 $x$，则最终这个相等的结果 $y$ 一定包含 $x$。此处“包含”是指，$x$ 中为 $1$ 的每一位在 $y$ 中也是 $1$，或者说，$x\text{ or }y=y$。所以，答案就是叶子节点的数量减去这些 $y$ 的出现次数的最大值。

考虑 dp 求出在每个根下，各个主干枝权值的出现次数数组（代码中的 `Cnt`）。首先以 $1$ 为根，统计每个子树中主干枝权值的数量 $cnt$（此处的主干枝是从子树根开始的），供后续使用；此时也自然得出 $1$ 对应的次数数组。

考虑当根从 $i$ 变为其子节点 $j$ 时，次数数组如何变化。首先，移除 $j$ 的子树内的叶子对应的主干枝权值，可以通过 $cnt_j$ 完成；然后，将剩余的所有权值与 $j$ 的数值进行按位或；最后，把 $cnt_j$ 加回到次数数组中。注意，初始移除的是从叶子到 $i$ 的路径，最后加回的则是到 $j$ 的路径。具体可以参见以下代码：
::::info[部分代码]
```
for(k=0;k<64;k++) Cnt[k|w[i]]-=cnt[j][k];
for(k=0;k<64;k++) tmp[k]=0;
for(k=0;k<64;k++) tmp[k|w[j]]+=Cnt[k];
for(k=0;k<64;k++) Cnt[k]=tmp[k]+cnt[j][k];
```
::::
所以可以自顶向下确定每个点作为根时的次数数组，然后据此统计答案。注意当前点的度数为 $1$ 时，要临时将次数数组中该节点数值对应的出现次数减一。
::::success[AC 代码]
```
#include <iostream>
#include <vector>
using namespace std;
vector<int> a[200001];
int val,cnt[200001][64],Cnt[64],w[200001],ans[200001];
void dfs0(int i,int fa) {
    int j,k,u;if(a[i].size()==1) cnt[i][w[i]]=1;
    for(j=0;j<a[i].size();j++) if((u=a[i][j])!=fa) {
        dfs0(u,i);
        for(k=0;k<64;k++) cnt[i][k|w[i]]+=cnt[u][k];
    }
}
void dfs(int i,int fa) {
    int j,k,u,tmp[64],tmp2[64];
    if(a[i].size()==1) Cnt[w[i]]--;
    for(k=0;k<64;k++) if((k|val|w[i])==k) ans[i]=max(ans[i],Cnt[k]);
    if(a[i].size()==1) Cnt[w[i]]++;
    for(j=0;j<a[i].size();j++) if((u=a[i][j])!=fa) {
        for(k=0;k<64;k++) tmp[k]=Cnt[k];
        for(k=0;k<64;k++) Cnt[k|w[i]]-=cnt[u][k];
        for(k=0;k<64;k++) tmp2[k]=0;
        for(k=0;k<64;k++) tmp2[k|w[u]]+=Cnt[k];
        for(k=0;k<64;k++) Cnt[k]=tmp2[k]+cnt[u][k];
        dfs(u,i);
        for(k=0;k<64;k++) Cnt[k]=tmp[k];
    }
}
int main() {
    int n,m,i,k,tmp,u,v,tot=0;
    cin>>n>>m;
    for(i=1;i<n;i++) {
        cin>>u>>v;a[u].push_back(v);a[v].push_back(u);
    }
    for(i=1;i<=n;i++) {
        cin>>k;while(k--) {cin>>tmp;w[i]|=1<<tmp-1;}
    }
    for(i=1;i<=n;i++) if(a[i].size()==1) tot++; else val|=w[i];
    dfs0(1,1);
    for(i=0;i<64;i++) Cnt[i]=cnt[1][i];
    dfs(1,1);
    for(i=1;i<=n;i++) cout<<tot-(a[i].size()==1)-ans[i]<<(i==n?'\n':' ');
    return 0;
}
```
::::
[AC 记录](https://www.luogu.com.cn/record/310785063)。
