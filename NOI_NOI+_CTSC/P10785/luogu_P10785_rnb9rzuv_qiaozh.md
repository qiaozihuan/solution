定义两个集合序列 $S_a$ 和 $S_b$ ，长度为 $m$ （和值域一一对应），初始元素都为空集。

对于所有 $i\in[l，r]$ ， $j\in\{0,1,2\}$ ， $S_a[a_{i,j}]$ 和 $S_b[b_{i,j}]$ 都加入 $i$ 。

如果能把 $S_a$ 中的集合重新进行排列得到 $S_b$ ，那么可知 $a$ 和 $b$ 在 $[l,r]$ 是等价的。这个 $1$ 到 $m$ 的排列就是所求的 $p$ 。

还是考虑双指针 $l$ 和 $r$ ，需要一种有点像字典树的森林通过维护 $S_a$ 或 $S_b$ 中不同集合的相同前缀，支持判断 $S_a$ 重新排列能否得到 $S_b$ ， $l$ 和 $r$ 的后移。

从一棵树的根节点到节点 $node$ 的路径表示 $S_a$ 或 $S_b$ 中的一种集合。每一节点有两个权值， $ord$ 是集合里的元素，路径上所有节点的 $ord$ 组成的集合就是 $S_a$ 或 $S_b$ 中的一种集合。 $num$ 代表这种集合在 $S_a$ 或 $S_b$ 中有几个。两片森林同构且对应权值相等当且仅当 $S_a$ 重排后就是 $S_b$ 。因为双指针区间 $[l,r]$ 都满足这个条件，所以只用建一片森林，每次指针改变就检查对森林影响是否相同。

每次 $r$ 后移时找到 $a_{r,0,1,2}$ 对应的节点（必须和 $b_{r,0,1,2}$ 对应相同节点，否则 $l$ 后移），在其下方增加一个节点，权值相应变化。 $l$ 后移就涉及到把 $ord$ 最小的根结点删除，再合并子树到 $ord$ 相同的根结点的那棵树上去。因为只有 $ord$ 相同的节点间才能合并，所以被合并加上被删的节点最多 $3n$ 个，所有 $l$ 的后移均摊 $O(n)$ ，加上每次 $r$ 后移是 $O(1)$ ，总共复杂度 $O(n+q)$ 。

代码很丑，因为是cqyc退役oier几年后目击noi有感而发写的

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,q,ind=0;
int a[300010][3],b[300010][3],pa[600010],pb[600010],s[300010];
vector<int> G[900010];
int fa[900010],ord[900010],num[900010],to[900010];
int root[600010];
void he(int node1,int node2) {
    num[node2]+=num[node1];
    to[node1]=node2;
    for(int i=0;i<G[node1].size();i++) {
        bool boo=0;
        for(int j=0;j<G[node2].size();j++) {
            if(ord[G[node1][i]]==ord[G[node2][j]]) {
                boo=1;he(G[node1][i],G[node2][j]);break;
            }
        }
        if(!boo) {
            G[node2].push_back(G[node1][i]);
            fa[G[node1][i]]=node2;
        }
    }
}
int cmpa[3],cmpb[3];
void sortt(int i,bool boo) {
    if(boo) {
        if(cmpa[0]>cmpa[1]) swap(cmpa[0],cmpa[1]),swap(a[i][0],a[i][1]);
        if(cmpa[1]>cmpa[2]) swap(cmpa[1],cmpa[2]),swap(a[i][1],a[i][2]);
        if(cmpa[0]>cmpa[1]) swap(cmpa[0],cmpa[1]),swap(a[i][0],a[i][1]);
    } else {
        if(cmpb[0]>cmpb[1]) swap(cmpb[0],cmpb[1]),swap(b[i][0],b[i][1]);
        if(cmpb[1]>cmpb[2]) swap(cmpb[1],cmpb[2]),swap(b[i][1],b[i][2]);
        if(cmpb[0]>cmpb[1]) swap(cmpb[0],cmpb[1]),swap(b[i][0],b[i][1]);
    }
}
int main()
{
    scanf("%d%d%d",&n,&m,&q);
    for(int i=1;i<=n;i++) scanf("%d%d%d",&a[i][0],&a[i][1],&a[i][2]);
    for(int i=1;i<=n;i++) scanf("%d%d%d",&b[i][0],&b[i][1],&b[i][2]);
    for(int i=0;i<=3*n+2;i++) to[i]=-1;
    int l=1,r=0;
    while(l<=n) {
       if(r==n) {
           s[l]=r;break;
       }
       r++;
       bool boo=0;
       for(int i=0;i<3;i++) {
           while(to[pa[a[r][i]]]!=-1) pa[a[r][i]]=to[pa[a[r][i]]];
           while(to[pb[b[r][i]]]!=-1) pb[b[r][i]]=to[pb[b[r][i]]];
           cmpa[i]=pa[a[r][i]],cmpb[i]=pb[b[r][i]];
       }
        sortt(r,1);sortt(r,0);
       for(int i=0;i<3;i++) if(cmpa[i]!=cmpb[i]) boo=1;
       if(!boo) {
           s[l]=r;
           for(int i=0;i<3;i++) {
               if(i>0) {if(cmpa[i]==cmpa[i-1]) {
                   pa[a[r][i]]=ind;pb[b[r][i]]=ind;
                   num[cmpa[i]]--;num[ind]++;continue;
               }}
               G[cmpa[i]].push_back(++ind);
               if(cmpa[i]==0) root[r]=ind;
               fa[ind]=cmpa[i];pa[a[r][i]]=ind;pb[b[r][i]]=ind;
               num[cmpa[i]]--;num[ind]=1;ord[ind]=r;
           }
        } else {
           r--;
           to[root[l]]=0;
           for(int i=0;i<G[root[l]].size();i++) {
               int yu=G[root[l]][i];
               if(root[ord[ yu ]]==0) {
                   root[ord[yu]]=yu;continue;
               } else {
                   he(yu,root[ord[yu]]);
               }
           }
           l++;s[l]=r;
       }
   }
   while(l<=n) {s[l]=r;l++;}
   for(int i=1;i<=q;i++) {
        scanf("%d%d",&l,&r);
        if(s[l]>=r) cout << "Yes" << endl;
        else cout << "No" << endl;
   }
   return 0;
}
```
