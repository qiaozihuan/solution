## 题目分析

一种暴力是考虑每次随一个点，然后全问一遍，然后最大的那个几个是相邻的。然后分成若干个联通块继续递归，可以获得 $72$ 分，过不了 #48 的神秘数据。

正解考虑你先找叶子当根就可以轻松获得整棵树的子树大小。然后从其他叶子往上找祖先就行，每次把子树大小更大的全问一遍（和当前枚举的叶子问，这样可以根据叶子为根的子树大小即子树外大小判断出来是不是祖先）。这个卡不满就能过。

## 代码

```cpp
#include<bits/stdc++.h>
#define ALL(x) (x).begin(),(x).end()
using namespace std;
constexpr int N=4e3+1;
int query(int u,int v);
int query_pro(int u,int v){
    static int mp[N][N];
    if(u>v)
        swap(u,v);
    if(!mp[u][v])
        mp[u][v]=query(u,v);
    if(u==v)
        return N;
    return mp[u][v];
}
vector<pair<int,int> >guess(int n){
    vector<pair<int,int> >ed,p;
    int minv=0x3f3f3f3f,rt=1;
    for(int i=2;i<=n;i++)
        if(query_pro(1,i)<minv)
            minv=query_pro(1,i),rt=i;
    for(int i=1;i<=n;i++)
        p.push_back({i,(i!=rt)?query_pro(rt,i):n});
    sort(ALL(p),[](pair<int,int>a,pair<int,int>b)->bool{
        return a.second<b.second;
    });
    for(int i=0;i<n;i++)
        if(p[i].second==1){
            int cur=i;
            while(p[cur].first!=rt){
                int fath=n-1;
                for(int j=cur+1;j<n;j++)
                    if(p[j].second>p[cur].second&&query_pro(p[i].first,p[j].first)==n-p[cur].second){
                        fath=j;
                        break;
                    }
                ed.push_back({p[cur].first,p[fath].first});
                cur=fath;
            }
        }
    sort(ALL(ed)),ed.erase(unique(ALL(ed)),ed.end());
    return ed;
}
```
