首先考虑如何判断是否存在合法排列：如果 $X$ 优于 $Y$ 就由 $X$ 向 $Y$ 连边，存在合法排列当且仅当从 $A$ 出发能到达所有糖果。证明考虑 dfs 树的后续遍历得到的排列，$A$ 一定是排列的最后一项，令 $X$ 为遍历到 $A$ 之前保留下的糖果，$X$ 一定是 $A$ 的子节点，否则 $X$ 和 $A$ 中间一定存在 $X$ 的父节点，$X$ 不可能被保留下来，而既然 $X$ 是 $A$ 的子节点，那最后保留下来的就一定是 $A$ 了。

计算字典序最小的合法排列只需要每次找到最小能加进当前序列末尾的数加进去即可。所以每次直接从小到大枚举每个数看加入过后是否存在合法排列即可，然后考虑如何 check 这个东西。

首先如果在这一段序列 $A$ 就一定被丢掉了肯定是不合法的，然后令这一段序列最后留下的糖果为 $B$，如果 $A=B$ 那 check 是简单的，把所有被丢弃的糖果扔掉再做一遍 dfs 判断能否遍历到剩下所有糖果即可。如果 $A\neq B$，那被丢弃的糖果还是应该被扔掉，但是考虑 $B$ 会有什么贡献：它可以踢掉紧挨着它后面的不优于它的糖果，但在后序遍历中一定要最先出现。所以可以把 $B$ 也扔掉跑 dfs，如果存在糖果既没被遍历到又优于 $B$，那这个序列才不合法。

枚举序列的时间复杂度为 $O(n^2)$，稠密图 dfs 的时间复杂度为 $O(n^2)$，所以总时间复杂度为 $O(Tn^4)$，虽然常数很小能过，但稠密图 dfs 可以使用 `bitset` 优化，总时间复杂度可以做到 $O(\frac{Tn^4}{w})$。

::::info[时间复杂度 $O(\frac{Tn^4}{w})$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105;
bitset<100> in,ina,bs[N];
char c;int n,A,B;vector<int> ans;
void dfs(int x){
    while(1){
        size_t y=(bs[x]&in)._Find_first();
        if(y>=size_t(n))  return void();
        else  in[y]=0,dfs(y);
    }
}
bool check(vector<int> v){
    in.reset(),B=-1;
    for(int i=0;i<n;i++)  in[i]=1;
    for(auto x:v){
        in[x]=0;
        if(B==-1){B=x;continue;}
        if(bs[x][B])  B=x;
    }
    if(A==B){
        for(int i=0;i<n;i++)
            if(in[i]&&A!=i&&!bs[A][i])
                return 0;
        return 1;
    }
    if(v.size()==n&&A!=B)  return 0;
    if(!in[A])  return 0;
    in[A]=0,dfs(A);
    if(B==-1)  return !in.count();
    return !(in&~bs[B]).count();
}
void solve(){
    cin>>n>>A,ina.reset(),ans.clear();
    for(int i=0;i<n;i++)
        for(int j=0;j<n;j++)
            cin>>c,bs[i][j]=(c=='Y');
    if(!check({}))
        return cout<<"IMPOSSIBLE\n",void();
    for(int i=0;i<n;i++){
        for(int j=0;j<n;j++){
            if(ina[j])  continue;
            ans.push_back(j),ina[j]=1;
            if(check(ans))  break;
            ans.pop_back(),ina[j]=0;
        }
    }
    for(int i=0;i<n;i++)
        cout<<ans[i]<<" \n"[i==n-1];
}
int main(){
    ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
    int t;cin>>t;for(int i=1;i<=t;i++)
    cout<<"Case #"<<i<<": ",solve();
}
```
::::
