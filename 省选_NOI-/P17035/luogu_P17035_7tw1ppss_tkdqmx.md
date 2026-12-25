最初将所有点都放到 A 集合中，从任意一个点开始进行 DFS，一个点进入 DFS 栈时从 A 集合移除，出 DFS 栈时放入 B 集合，由 DFS 的性质可得进入 B 集合的点一定与 A 集合点不相邻，否则不会出 DFS 栈，当两个集合大小相同时，DFS 栈即为初始路径，两个集合为两个孩子分别打的洞。

::::info[时间复杂度 $O(c+t)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
int n,m,a,b,vis[N];
stack<int> st;vector<int> v[N];
void print(){
    cout<<st.size()<<" "<<a<<"\n";
    while(!st.empty())
        cout<<st.top()<<" ",st.pop();
    cout<<"\n";
    for(int i=1;i<=n;i++)
        if(vis[i]==0)  cout<<i<<" ";
    cout<<"\n";
    for(int i=1;i<=n;i++)
        if(vis[i]==2)  cout<<i<<" ";
    cout<<"\n",exit(0);
}
void dfs(int x){
    a--,vis[x]=1,st.push(x);
    if(a==b)  return print();
    for(auto y:v[x])  if(!vis[y])  dfs(y);
    b++,vis[x]=2,st.pop();
    if(a==b)  return print();
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>m,a=n;
    for(int i=1,x,y;i<=m;i++){
        cin>>x>>y;
        v[x].push_back(y),v[y].push_back(x);
    }
    dfs(1);
}
```
::::
