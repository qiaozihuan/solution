[观察显示](https://www.luogu.com.cn/record/list?pid=P11345&user=&status=&page=1&orderBy=1)，我（4.54KB）怎么是本题最长解 /ll

---

考虑对每条边求贡献次数。

钦定 $1$ 是根，对于边 $(u,v)$ 我们令 $u$ 是 $v$ 的父亲。

一条边在 $(l,r)$ 情况下产生贡献的充要条件是以 $v$ 为根的子树内存在编号在 $[l,r]$ 范围内的点且删去这个子树后得到的图中仍然存在编号在 $[l,r]$ 范围内的点。

产生贡献的对不好统计，但是不产生贡献的对的充要条件容易得到是这个段完全存在于这个子树内或者完全不存在于子树内，这个会容易一些。

我们考虑维护子树内的编号集合以及答案。

已知编号集合的情况下，我们考虑放到数轴上，把集合内的值对应点染色。

没被染色的连续段和染色的连续段显然根据长度可以直接算出贡献。

假设我们往一个确定的集合内添加一个数，那么我们并不需要重新算一遍总贡献，考虑到影响的连续段有限，把左右两边的贡献以及所在零段被分割的贡献给更新一遍就好。

插入的不是一个数而是一整段也同理。

于是可以考虑树启。

每个节点维护一个存连续段的 `set`，然后直接启发式合并，插入的过程中更新答案，最后跑一遍 dfs 统计总结果即可。

合并时左右端点的分讨需要仔细。

并查集一定要查。

警惕取模不规范导致的爆精度。啊当然 `__int128` 万岁。

时间复杂度 $O(n\log^2n)$。

如果 CE 请检查 `#define int long long` 这样的东西有没有把题目要求的函数相关类型改成非 `int` 的东西。

```cpp
#include<vector>
int maintenance_costs_sum(std::vector<int> U, std::vector<int> V, std::vector<int> W);
#include<bits/stdc++.h>
#define mod 1000000007
using namespace std;
vector<pair<__int128,__int128>>ve[250005];
__int128 lf[250005],ans[250005];
__int128 find(int x){
	return x==lf[x]?x:lf[x]=find(lf[x]);
}
__int128 ret[250005];
set<pair<__int128,__int128>>st[250005];
int n;
void dfs(__int128 x,__int128 fa);
__int128 FLC(__int128 x,__int128 fa,__int128 w);
int maintenance_costs_sum(vector<int> U, vector<int> V, vector<int> W){
    n=U.size()+1;
    for(int i=0;i<n-1;i++)
    ve[U[i]+1].push_back({V[i]+1,W[i]}),
    ve[V[i]+1].push_back({U[i]+1,W[i]});
    dfs(1,0);
    return FLC(1,0,0);
}
// signed main(){
//     int n;
//     cin>>n;n--;
//     vector<int>a,b,c;
//     while(n--){
//         int x,y,z;
//         cin>>x>>y>>z;
//         a.push_back(x);
//         b.push_back(y);
//         c.push_back(z);
//     }
//     cout<<'\n';
//     n=a.size()+1;
//     for(int i=0;i<n-1;i++)
// 	cout<<a[i]+1<<' '<<b[i]+1<<' '<<c[i]+1<<'\n';
// 	cout<<"\n";
//     cout<<maintenance_costs_sum(a,b,c)<<'\n';
// 	cout<<"\n";
//     for(int i=1;i<=n;i++)
//     cout<<i<<" "<<ret[i]<<'\n';
//     return 0;
// }
/*
11
3 2 1
4 2 6
1 0 7
8 4 6
7 5 3
9 2 8
10 8 2
2 0 7
5 2 7
6 3 5
*/
#define int __int128
int cnt(int x){
    return x*(x+1)/2;
}
void merge(int x,int y){
    x=find(x),y=find(y);
    if(st[x].size()<st[y].size())swap(x,y);
    for(auto i:st[y]){
        pair<int,int>a=i;
        auto flc=st[x].lower_bound(i);
        int lft=0,rit=0;
        if(flc!=st[x].end()){
            rit=(*flc).first;
            if(rit-1==a.second)
            ans[x]-=cnt((*flc).second-(*flc).first+1);
        }else rit=-1;
        if(flc!=st[x].begin()){
            flc--;
            lft=(*flc).second;
            if(lft+1==a.first)
            ans[x]-=cnt((*flc).second-(*flc).first+1);
            flc++;
        }else lft=-1;
        if(lft==-1)lft=0;
        if(rit==-1)rit=n+1;
        lft++,rit--;
        ans[x]-=cnt(rit-lft+1);
        if(lft==a.first&&rit==a.second){
            if(flc==st[x].end())rit=a.second;
            else rit=(*flc).second;
            if(flc==st[x].begin())lft=a.second;
            else flc--,lft=(*flc).first;
            ans[x]+=cnt(rit-lft+1);
            flc=st[x].lower_bound(i);
            if(flc!=st[x].begin()){
                flc--;
                st[x].erase(flc);
            }
            flc=st[x].lower_bound(i);
            if(flc!=st[x].end())
            st[x].erase(flc);
            st[x].insert({lft,rit});
            continue;
        }
        if(rit==a.second){
            if(flc==st[x].end())rit=a.second;
            else rit=(*flc).second;
            if(flc==st[x].begin())lft=0;
            else flc--,lft=(*flc).second;
            ans[x]+=cnt(rit-a.first+1);
            ans[x]+=cnt(a.first-lft-1);
            flc=st[x].lower_bound(i);
            if(flc!=st[x].end())
            st[x].erase(flc);
            st[x].insert({a.first,rit});
            continue;
        }
        if(lft==a.first){
            if(flc==st[x].end())rit=n+1;
            else rit=(*flc).first;
            if(flc==st[x].begin())lft=a.first;
            else flc--,lft=(*flc).first;
            ans[x]+=cnt(rit-a.second-1);
            ans[x]+=cnt(a.second-lft+1);
            flc=st[x].lower_bound(i);
            if(flc!=st[x].begin())
            flc--,st[x].erase(flc);
            st[x].insert({lft,a.second});
            continue;
        }
        if(flc==st[x].end())rit=n+1;
        else rit=(*flc).first;
        if(flc==st[x].begin())lft=0;
        else flc--,lft=(*flc).second;
        ans[x]+=cnt(rit-a.second-1);
        ans[x]+=cnt(a.first-lft-1);
        ans[x]+=cnt(a.second-a.first+1);
        st[x].insert(a);
    }
    st[y].clear();
    lf[find(y)]=find(x);
}
void dfs(int x,int fa){
    bool flg=1;
    for(int i=0;i<ve[x].size();i++){
        if(fa==ve[x][i].first)continue;
        flg=0;
        dfs(ve[x][i].first,x);
    }
    if(flg){
        lf[x]=x;
        ret[x]=ans[x]=cnt(x-1)+cnt(1)+cnt(n-x);
        st[x].insert({x,x});
        return;
    }
    st[x].insert({x,x});
    ans[x]=cnt(x-1)+cnt(1)+cnt(n-x);
    lf[x]=x;
    for(int i=0;i<ve[x].size();i++){
        if(fa==ve[x][i].first||find(ve[x][i].first)==find(x))continue;
        merge(find(x),ve[x][i].first);
    }
    ret[x]=ans[find(x)];
}
int FLC(int x,int fa,int w){
    int ans=0;
    for(int i=0;i<ve[x].size();i++){
        if(ve[x][i].first==fa)continue;
        ans=(ans+FLC(ve[x][i].first,x,ve[x][i].second))%mod;
    }
    ans=(ans+((cnt(n)-ret[x]%mod)%mod+mod)%mod*w%mod);
    return ans;
}
//「……爱丽洁，不要再这样了。」

// 然后我说了这句话。

// 我用仅仅一句话，道出我所见到的景象。

//「你的妹妹已经死了。」
```

---

大概是 2.19 14:00 开的题。

[AC 记录](https://www.luogu.com.cn/record/263529759)。

[![](https://cdn.luogu.com.cn/upload/image_hosting/6x2ccxlu.png)](https://www.luogu.com.cn/discuss/1251524)

写一天调三天后面忘了。
