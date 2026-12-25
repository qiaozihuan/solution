来点乱搞。

我们随机选一对点 $(u,v)$，然后对于所有点询问这个点是离 $u$ 更近还是离 $v$ 更近还是一样近，这样所有点就被我们划分成了三个连通块。

连通块之间的边，显然我们只需要直接问出每个连通块离其他连通块最近的点是哪个，然后把这三个（或者两个）点连起来就可以了。

连通块内部的边递归下去做。

次数不知道，提交上去最坏的情况只有 $9500$ 次询问，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<pair<int,int> >ans;
mt19937 rnd(chrono::system_clock().now().time_since_epoch().count());
int query(int a,int b,int c){
    cout<<"? "<<a<<' '<<b<<' '<<c<<endl;
    int res;
    cin>>res;
    return res;
}
void solve(vector<int>vec){
    if(vec.size()<=1)return;
    if(vec.size()==2){
        ans.push_back({vec[0],vec[1]});
        return;
    }
    int m=vec.size();
    int u=vec[rnd()%m],v=vec[rnd()%m];
    while(u==v)v=vec[rnd()%m];
    vector<int>vs[3];
    for(int x:vec)if(x!=u && x!=v){
        vs[query(x,u,v)].push_back(x);
    }
    vs[1].push_back(u);
    vs[2].push_back(v);
    solve(vs[0]),solve(vs[1]),solve(vs[2]);
    int tu=u,tv=v,t0;
    for(int x:vs[1])if(x!=u && query(v,tu,x)==2)tu=x;
    for(int x:vs[2])if(x!=v && query(u,tv,x)==2)tv=x;
    if(!vs[0].size())ans.push_back({tu,tv});
    else{
        t0=vs[0][0];
        for(int i=1;i<vs[0].size();i++)if(query(u,t0,vs[0][i])==2)t0=vs[0][i];
        ans.push_back({tu,t0});
        ans.push_back({t0,tv});
    }
}
int main(){
    int n;
    cin>>n;
    vector<int>vec;
    for(int i=1;i<=n;i++)vec.push_back(i);
    solve(vec);
    cout<<"!"<<endl;
    for(auto [u,v]:ans)cout<<u<<' '<<v<<endl;
    return 0;
}
```
