放在模拟赛 T1 了，奋斗两个小时切了。

话说这道题目好像不太适合放在 T1。

题目的意思是给出一个有色的有根树，我们选择一个点，并且可以把这个点的子树中的点和同层的点交换，问子树内与这个点颜色相同的点的数量的最大值。

算法：根号分治，启发式合并。

我们发现，$ans=\sum_{d>=dis_i}\min(val_{i,d},cnt_{d,c_i})$。

$val_{i,d}$ 为 $i$ 子树里面深度为 $d$ 的点的数量，$cnt_{d,c}$ 为颜色为 $c$ 且深度为 $d$ 的点的数量。

我们要分别求出这两个数组。

求 $cnt_{d,c}$，只需要使用一个 map，将所有颜色为 $c$ 的点的深度加入 map 即可。

求 $val_{i,d}$ 是一个常见的启发式合并问题，我们对于每个点，使用一个 vector 维护 $val_{i,dis_i+d}$，易得 $d\le sz_i$，单次求解时间复杂度为 $O(n\log_2 n)$，**而且很难跑满**。

关于如何对于这两个数组求出 $ans$，我们需要使用根号分治。

对于出现次数小于 $B$ 的点，暴力合并这两个数组，时间复杂度 $O(nB)$

否则我们对于这个颜色进行一个启发式合并，合并数组时提前对 $cnt_{d,c}$ 取最小值并且动态维护数组和即可，时间复杂度为 $O(\frac{n}{B}\log_2n)$。

取 $B=\sqrt{n\log_2n}=1300$，时间复杂度为 $O(nB)$。

第二问的话，维护子树内与这个点颜色相同的点的数量即可计算，使用上述根号分治即可。

具体细节见代码，细节还是很多的。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define SZ 1300
#define N 100010
int sz[N][N/SZ+10],a[N],dis[N],cnt[N],col[N/SZ+10],tot,dfn[N],tod;
int dis_cnt[N][N/SZ+10],ans[N][N/SZ+10];
vector <int> vc[N],idx[N],vc2[N][N/SZ+10];
vector <pair<int,int>> dep[N];
pair <int,int> res;
void dfs_dis(int id){
    dfn[id]=++tod;
    sz[id][0]=1;
    for (int i=1; i<=tot; i++){
        sz[id][i]=(a[id]==col[i]);
        if (a[id]==col[i]) dis_cnt[dis[id]][i]++;
    }
    for (auto x:vc[id]){
        dis[x]=dis[id]+1;
        dfs_dis(x);
        for (int i=0; i<=tot; i++) sz[id][i]+=sz[x][i];
    }
}
bool check(int a,int b){
    if (dfn[b]>=dfn[a]&&dfn[b]<dfn[a]+sz[a][0]) return true;
    return false;
}
int get_sz(int id){
    int ans=0;
    for (auto x:idx[a[id]]){
        if (check(id,x)) ++ans;
    }
    return ans;
}
void dfs(int id){
    int son=0;
    for (auto x:vc[id]) dfs(x);
    for (auto x:vc[id]) if (vc2[x][0].size()>=vc2[son][0].size()) son=x;
    for (int i=0; i<=tot; i++){
        ans[id][i]=ans[son][i];
        swap(vc2[id][i],vc2[son][i]);
    }
    for (auto x:vc[id]){
        if (x==son) continue;
        for (int i=0; i<=tot; i++){
            for (int j=1; j<=vc2[x][i].size(); j++){
                int val=vc2[id][i][vc2[id][i].size()-j];
                val+=vc2[x][i][vc2[x][i].size()-j];
                if (i) val=min(val,dis_cnt[dis[id]+j][i]);
                ans[id][i]+=val-vc2[id][i][vc2[id][i].size()-j];
                vc2[id][i][vc2[id][i].size()-j]=val;
            }
        }
    }
    for (int i=0; i<=tot; i++){
        vc2[id][i].push_back(min(1,(i==0?1:dis_cnt[dis[id]][i])));
        ans[id][i]+=min(1,(i==0?1:dis_cnt[dis[id]][i]));
    }
    for (int i=1; i<=tot; i++){
        if (a[id]==col[i]){
            res=max(res,make_pair(ans[id][i],sz[id][i]-ans[id][i]));
            return ;
        }
    }
    int Ans=0;
    for (auto x:dep[a[id]]){
        int val=x.first-dis[id]+1;
        if (val>0&&val<=vc2[id][0].size()){
            Ans+=min(x.second,vc2[id][0][vc2[id][0].size()-val]);
        }
    }
    res=max(res,make_pair(Ans,get_sz(id)-Ans));
}
int main(){
    //freopen("team.in","r",stdin);
    //freopen("team.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int n,m; cin>>n>>m;
    for (int i=1; i<=n; i++){
        cin>>a[i]; a[i]++; cnt[a[i]]++;
        idx[a[i]].push_back(i);
    }
    for (int i=2; i<=n; i++){
        int x; cin>>x; vc[x+1].push_back(i);
    }
    for (int i=1; i<=m; i++){
        if (cnt[i]>=SZ) col[++tot]=i;
    }
    dfs_dis(1);

    for (int i=1; i<=m; i++){
        map <int,int> mp;
        for (auto x:idx[i]) mp[dis[x]]++;
        for (auto x:mp) dep[i].push_back(x);
    }
    dfs(1);
    cout<<res.first<<" "<<-res.second;
}

```
:::
