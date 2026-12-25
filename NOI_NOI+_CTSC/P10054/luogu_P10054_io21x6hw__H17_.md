## 前言

有个老哥表示不能用 `gp_hash_table`，必须使用 `unordered_map`，我表示不同意。

这激发了我写这个题的兴趣，不过这个题确实很难写，我代码实现参考了其他题解。

## 题目分析

容易发现两个公司选择的边都是按边权排序后的前缀。考虑枚举一边，双指针另一边。

问题在于如何判断当前的对数，这个需要容斥。联通的点对是容易求的，直接并查集的时候求出来就行。考虑怎么求同时两边都满足，这个条件等价于 $(u,v)$ 再两边都属于同一个并查集。这个可以用哈希表维护，修改直接启发式合并、分裂。

时间复杂度 $O(n\log n)$。

这里进行一个提醒，使用哈希表如果不手写哈希函数防止被卡的话可以认为这个哈希表复杂度是 $O(n)$ 而非 $O(1)$。`unordered_map` 能过而 `gp_hash_table` 不行的原因是因为数据没卡 `unordered_map` 的哈希方式，但是卡了 `gp_hash_table` 的。这里建议手写哈希函数。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=2e5+1,Inf=0x3f3f3f3f3f3f3f3f;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
struct Hsh{
	size_t operator()(array<int,2>a)const{
		static const size_t s1=rng(),s2=rng(),s3=rng();
        size_t x=a[0]*N+a[1];
		x+=s1,x=(x^(x>>33))*s2,x=(x^(x>>30))*s3;
		return x;
	}
};
int n,m1,m2,k,res1[N],res2[N],fa[N],siz[N],bkp[N],cur,ans=Inf;
array<int,2>a[N];
vector<array<int,3> >e1,e2;
vector<int>son[N],bk[N];
gp_hash_table<array<int,2>,int,Hsh>mp;
int findfa(int x){
    return fa[x]==x?x:findfa(fa[x]);
}
void calc(vector<array<int,3> >&e,int*res,int&m){
    int id=0;
    for(int i=1;i<=n;i++)
        fa[i]=i,siz[i]=1;
    sort(e.begin(),e.end(),[](array<int,3>x,array<int,3>y)->bool{
        return x[2]<y[2];
    });
    for(auto[u,v,w]:e){
        int a=findfa(u),b=findfa(v);
        if(a==b)
            continue;
        e[id]={u,v,w},u=a,v=b;
        if(siz[u]<siz[v])
            swap(u,v);
        res[id]=(id?res[id-1]:0)+siz[u]*siz[v];
        siz[fa[v]=u]+=siz[v],id++;
    }
    e.resize(m=id);
    return;
}
void undo(int x){
    for(auto p:bk[x]){
        cur-=(--mp[a[p]]);
        a[p][0]=bkp[x];
        cur+=(mp[a[p]]++);
    }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>m1>>m2>>k;
    if(!k){
        print("0");
        return"H17";
    }
    for(int i=1,u,v,w;i<=m1;i++){
        cin>>u>>v>>w;
        e1.push_back({u,v,w});
    }
    for(int i=1,u,v,w;i<=m2;i++){
        cin>>u>>v>>w;
        e2.push_back({u,v,w});
    }
    calc(e1,res1,m1),calc(e2,res2,m2);
    for(int i=0;i<m1;i++)
        if(res1[i]>=k)
            ans=min(ans,e1[i][2]);
    for(int i=0;i<m2;i++)
        if(res2[i]>=k)
            ans=min(ans,e2[i][2]);
    for(int i=1;i<=n;i++)
        fa[i]=i,son[i].clear(),son[i].push_back(i);
    for(int i=0;i<m1;i++){
        auto[u,v,w]=e1[i];
        u=fa[u],v=fa[v];
        if(son[u].size()<son[v].size())
            swap(u,v);
        bkp[i]=v;
        for(auto p:son[v]){
            son[u].push_back(p);
            bk[i].push_back(p);
            fa[p]=u;
        }
    }
    for(int i=1;i<=n;i++)
        mp[a[i]={fa[i],i}]++,fa[i]=i,son[i].clear(),son[i].push_back(i);
    for(int i=0,j=m1;i<m2&&j;i++){
        auto[u,v,w]=e2[i];
        u=fa[u],v=fa[v];
        if(son[u].size()<son[v].size())
            swap(u,v);
        for(auto p:son[v]){
            cur-=(--mp[a[p]]);
            a[p][1]=u;
            cur+=(mp[a[p]]++);
            son[u].push_back(p),fa[p]=u;
        }
        while(j&&res1[j-1]+res2[i]-cur>=k){
            ans=min(ans,e1[j-1][2]+e2[i][2]);
            undo(--j);
        }
    }
    print("{}",ans==Inf?-1:ans);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
