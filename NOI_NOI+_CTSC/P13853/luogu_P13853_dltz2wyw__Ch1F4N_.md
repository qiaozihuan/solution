你发现 $16$ 和 $\log_2(n)$ 很接近，考虑先拆位，发现可以问出每个点邻域标号和，并且还剩下一次。

考虑把每个点度数问出来，然后不断剥叶子即可（可以用邻域标号和推断出叶子的父亲）。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 3e4+114;
int d[maxn];
int fa[maxn][15];
vector< pair<int,int> > E;
queue<int> q;
int n;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    cout<<"QUERY ";
    for(int i=1;i<=n;i++) cout<<1;
    cout<<endl;
    for(int i=1;i<=n;i++) cin>>d[i];
    for(int i=0;i<15;i++){
        cout<<"QUERY ";
        for(int j=1;j<=n;j++) cout<<(((1<<i)&j)?1:0);
        cout<<endl;
        for(int j=1;j<=n;j++) cin>>fa[j][i];
    }
    for(int i=1;i<=n;i++){
        if(d[i]==1) q.push(i);
    }
    while(q.size()>0){
        int u=q.front();
        q.pop();
        int v=0;
        for(int i=0;i<15;i++){
            if(fa[u][i]==1) v+=(1<<i);
        }
        if(v!=0){
            d[v]--;
            for(int i=0;i<15;i++){
                if((1<<i)&u) fa[v][i]--;
            }
            E.push_back({u,v});
            if(d[v]==1) q.push(v);
        }
    }
    cout<<"ANSWER"<<endl;
    for(pair<int,int> now:E) cout<<now.first<<" "<<now.second<<endl;
    return 0;   
}
```
