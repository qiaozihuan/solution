我们可以造出一个自动机来判定一个 $10^{18}$ 以内的数不断执行 $x\gets f(x)$ 的结果。因为 $18$ 个 $0\sim9$ 的乘积种类并不多，初步造出一个自动机含 $36101$ 个节点。

然后可以跑一个 DFA 最小化，剩大约 $2239$ 个节点，这个稍加压缩就可以打表。这里节点可以分为 $10$ 类而不是只有接受和不接受，但也可以在跑最小化的开头分为 $10$ 个等价类。数位 DP 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int tr[100005][10],cnt,s=1,b[100005],num=9;
map<long long,int>id;
template<int m>void hopcroft(int tr[][m],int&cnt,int&s,int b[],int num){
  int type[cnt+5],sz[cnt+5],tb[cnt+5];
  bool tag[cnt+5];
  vector<int>e[cnt+5][m];
  vector<int>f[cnt+5],g[cnt+5];
  queue<int>q;
  for(int i=0;i<=cnt;i++)tag[i]=0;
  for(int i=1;i<=cnt;i++)for(int j=0;j<m;j++)e[tr[i][j]][j].push_back(i);
  for(int i=1;i<=cnt;i++)type[i]=tb[i]=b[i],f[b[i]].push_back(i);
  for(int i=0;i<=num;i++)sz[i]=f[i].size(),q.push(i);
  while(!q.empty()){
    int x=q.front();
    q.pop();
    vector<int>temp;
    for(int i=0;i<f[x].size();i++)if(type[f[x][i]]==x)temp.push_back(f[x][i]);
    f[x]=temp;
    for(int c=0;c<m;c++){
      vector<int>qy;
      for(int i=0;i<f[x].size();i++){
        for(int j=0;j<e[f[x][i]][c].size();j++){
          int u=e[f[x][i]][c][j];
          if(g[type[u]].empty())qy.push_back(type[u]);
          if(!tag[u])g[type[u]].push_back(u),tag[u]=1;
        }
      }
      for(int i=0;i<qy.size();i++){
        int y=qy[i];
        if(g[y].size()<sz[y]){
          num++;
          if(g[y].size()<=sz[y]/2){
            for(int j=0;j<g[y].size();j++)type[g[y][j]]=num;
            f[num]=g[y],sz[num]=g[y].size(),sz[y]-=sz[num];
          }
          else{
            vector<int>temp;
            for(int j=0;j<f[y].size();j++){
              if(type[f[y][j]]==y){
                if(tag[f[y][j]])temp.push_back(f[y][j]);
                else type[f[y][j]]=num,f[num].push_back(f[y][j]);
              }
            }
            f[y]=temp,sz[y]=f[y].size(),sz[num]=f[num].size();
          }
          q.push(num);
        }
        for(int j=0;j<g[y].size();j++)tag[g[y][j]]=0;
        g[y].clear();
      }
    }
  }
  for(int i=1;i<=cnt;i++)for(int j=0;j<m;j++)for(int k=0;k<e[i][j].size();k++)tr[type[e[i][j][k]]+1][j]=type[i]+1;
  cnt=num+1,s=type[s]+1;
  for(int i=1;i<=cnt;i++)b[i]=tb[f[i-1][0]];
}
int f(long long n){
  while(n>9){
    long long nxt=1;
    while(n)nxt*=n%10,n/=10;
    n=nxt;
  }
  return n;
}
int dfs(long long now,int dep){
  if(dep>18&&!id[now])return 1;
  if(id[now])return id[now];
  id[now]=++cnt,b[cnt]=f(now);
  int pos=id[now];
  for(int i=9;i>=0;i--)tr[pos][i]=dfs(now*i,dep+1);
  return id[now];
}
char encode(int x){
  return x<26?'A'+x:'a'+x-26;
}
int main(){
  dfs(1,0),hopcroft<10>(tr,cnt,s,b,num);
  cout<<s<<' '<<cnt<<'\n';
  for(int i=1;i<=cnt;i++)for(int j=2;j<=9;j++)cout<<encode(tr[i][j]%52),cout<<encode(tr[i][j]/52);
  cout<<'\n';
  for(int i=1;i<=cnt;i++)cout<<b[i];
  return 0;
}
```
```cpp
#include<bits/stdc++.h>
using namespace std;
const string tr="",b="";
const int s=2,s0=1;
int t,a[20],maxn;
long long temp;
vector<long long>f[20][2244];
map<long long,int>id;
int decode(char c){
  return c<='Z'?c-'A':c-'a'+26;
}
int get(int x,int c){
  return decode(tr[(x-1)*16+2*c-4])+52*decode(tr[(x-1)*16+2*c-3]);
}
vector<long long>dfs(int pos,int u,bool lim,bool f0){
  if(!pos){
    vector<long long>ans(10);
    return ans[b[u]-'0']=1,ans;
  }
  if(!lim&&!f0&&f[pos][u].size())return f[pos][u];
  vector<long long>ans(10);
  for(int i=0;i<=(lim?a[pos]:9);i++){
    vector<long long>temp=dfs(pos-1,(f0&&!i)||i==1?u:!i?s0:get(u,i),lim&&i==a[pos],f0&&!i);
    for(int j=0;j<=9;j++)ans[j]+=temp[j];
  }
  if(!lim&&!f0)f[pos][u]=ans;
  return ans;
}
int main(){
  cin>>t;
  while(t--){
    cin>>temp;
    while(temp)a[++maxn]=temp%10,temp/=10;
    vector<long long>ans=dfs(maxn,s,1,1);
    ans[1]--;
    for(int i=0;i<=9;i++)cout<<ans[i]<<(i==9?'\n':' ');
    maxn=0;
  }
  return 0;
}
```
