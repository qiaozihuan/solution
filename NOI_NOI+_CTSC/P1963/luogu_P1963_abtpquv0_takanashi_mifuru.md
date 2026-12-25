距离确定了之后，一个点把绝对值拆开只有两个点可以走，然后你发现把所谓“走一个点”的过程变成匹配排列的过程，那么这个问题的可行性判断就是有没有完美匹配了。

有完美匹配还要求字典序最小，实际上这是一个很厉害的贪心，就是我们倒过来枚举节点，尽量让前面的点匹配到 $match$ 更小的点，然后字典序就会更小。

当然这只是感性证明。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> ljb[20005];
bool vis[20005];
int match[20005];
int n;
int dis[10005];
int tot;
bool dfs(int cur){
   for(int i=0;i<ljb[cur].size();i++){
      int v=ljb[cur][i];
      if(vis[v])continue;
      vis[v]=true;
      if(!match[v]||dfs(match[v])){
         match[v]=cur;
         return true;
      }
   }
   return false;
}
struct node{
   int mat,id;
   bool friend operator < (const node &a,const node &b){
      return a.mat<b.mat;
   }
}T[20005];
int main(){
   scanf("%d",&n);
   for(int i=1;i<=n;i++){
      scanf("%d",&dis[i]);
      int v=i+dis[i];
      v=(v-1)%n+1;
      ljb[i].push_back(v+n);
      v=i-dis[i];
      v=(v+n-1)%n+1;
      ljb[i].push_back(v+n);
      if(ljb[i][0]>ljb[i][1]){
         swap(ljb[i][0],ljb[i][1]);
      }
   }
   for(int i=n;i>=1;i--){
      for(int j=n+1;j<=2*n;j++){
         vis[j]=false;
      }
      if(dfs(i)){
         tot++;
      }
   }
   if(tot<n){
      puts("No Answer");
      return 0;
   }
   else{
      for(int i=n+1;i<=2*n;i++){
         T[i].id=i;
         T[i].mat=match[i];
      }
      sort(T+n+1,T+n+1+n);
      for(int i=n+1;i<=2*n;i++){
         printf("%d ",T[i].id-n-1);
      }
   }
   return 0;
}
```
