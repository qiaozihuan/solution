称 `solve(l,r,s,t)` 为将 $[l,r]$ 的所有数字从 $s$ 的顶端移动到 $t$ 的顶端并顺便排好序的过程。其中 $s$ 可以等于 $t$。考虑选取 $x,y$ 为异于 $s$ 的两堆，将 $[l,mid]$ 移动到 $x$，$[mid+1,r]$ 移动到 $y$，然后递归 `solve(l,mid,x,t)`，`solve(mid+1,r,y,t)`。

容易发现上述操作次数是严格 $n\log n$ 的。
```cpp
#include <bits/stdc++.h>
using namespace std;
int n,M;
vector<int> v[4];
vector<pair<int,int>> ans;
void moveBox(int a,int b){
    int x=v[a].back();
    v[a].pop_back();
    v[b].push_back(x);
    ans.push_back({a,b});
}
void solve(int l,int r,int s,int t){
    if(l==r){
        if(s!=t) moveBox(s,t);
        return;
    }
    int mid=(l+r)>>1;
    int x,y;
    if(s!=t){
        x=t;
        y=6-s-t;
    } 
	else{
        x=s%3+1;
        y=6-s-x;
    }
    // 将 [l,mid] 和 [mid+1,r] 分别分到 x,y
    for(int i=l;i<=r;++i){
        int u=v[s].back();
        v[s].pop_back();
        if(u<=mid) v[x].push_back(u);
        else v[y].push_back(u);
        ans.push_back({s,u<=mid?x:y});
    }
    solve(l,mid,x,t);
    solve(mid+1,r,y,t);
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>M;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        v[1].push_back(x);
    }
    solve(1,n,1,1);
    cout<<ans.size()<<"\n";
    for(auto [a, b] : ans) cout<<a<<" "<<b<<"\n";
    return 0;
}
```
