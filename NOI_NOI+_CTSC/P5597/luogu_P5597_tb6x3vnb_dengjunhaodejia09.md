这道题首先我先上来认为是对不断走左端点组成的链和右端点组成的链每次走另一个儿子，在求并判合法。但到了链的最后一个时会转弯，便是不好处理。


看了题解，发现是当每次操作的最后一个点已经是出去了，之后就都出去了。那我们枚举操作后的最后一点，那么上一个最后一点且不包含当前节点的子树的子树就要在一次操作中遍历到，那么取一个子树并即可。复杂度由于子树并单次最多每个节点并一次，所以是 $n$ 的平方的。


```cpp
#include <bits/stdc++.h>
using namespace std;
int l[3005],r[3005],dep[3005],cnta;
string ss;
vector<int> g[3005];
void dfs(int &id){
    id=++cnta;
    if(ss[id]=='1'){
        dfs(l[id]);
    }
    if(ss[id]=='2'){
        dfs(r[id]);
    }
    if(ss[id]=='3'){
        dfs(l[id]);
        dfs(r[id]);
    }
    if(l[id]){
        g[id].push_back(l[id]);
        g[l[id]].push_back(id);
    }
    if(r[id]){
        g[id].push_back(r[id]);
        g[r[id]].push_back(id);
    }
}
struct node{
    int L[3005],R[3005],rt=1;
    void merge(int idrt,int Rt,int rtt){
        if(Rt==rtt){
            return;
        }
        if(l[Rt]){
            if(L[idrt]==0){
                L[idrt]=++rt;
            }
            merge(L[idrt],l[Rt],rtt);
        }
        if(r[Rt]){
            if(R[idrt]==0){
                R[idrt]=++rt;
            }
            merge(R[idrt],r[Rt],rtt);
        }
    }
    void Clear(){
        for(int i=1;i<=rt;i++){
            L[i]=R[i]=0;
        }
        rt=1;
    }
    int Dfs(int cur){
        int sum=0;
        if(L[cur]){
            sum+=Dfs(L[cur])+2;
        }
        if(R[cur]){
            sum+=Dfs(R[cur])+2;
        }
        return sum;
    }
}AA;
vector<int> vec;
void bing(){
    int X=1,lst_X=1;
    while(1){
        for(int j=0;j<vec.size();j++){
            if(vec[j]==-1){
                X=l[X];
            }else{
                X=r[X];
            }
        }
        AA.merge(1,lst_X,X);
        lst_X=X;
        if(X==0){
            return;
        }
    }
}
int dfs_daan(int id){
    int Min=1e9;
    if(id!=1){
        AA.Clear();
        bing();
        int zx=vec.size();
        Min=min(Min,AA.Dfs(1)-zx);
    }
    if(l[id]){
        vec.push_back(-1);
        Min=min(Min,dfs_daan(l[id]));
        vec.pop_back();
    }
    if(r[id]){
        vec.push_back(1);
        Min=min(Min,dfs_daan(r[id]));
        vec.pop_back();
    }
    return Min;
}
int solve(){
    int rt=0;
    int Min=1e9;
    dfs(rt);
    return dfs_daan(rt);
}
int Ans=0;
int main(){
    cin>>ss;
    ss=" "+ss;
    int n=ss.size()-1;
    cout<<solve();
    return 0;
}
```
