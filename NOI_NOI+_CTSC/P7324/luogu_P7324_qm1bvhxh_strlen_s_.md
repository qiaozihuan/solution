我们发现这题每一列都是独立。

而且一旦确定了同一列中数的大小关系，那么我们就可以通过 dp 求出每个数最终出现在数列中的方案数，那么就可以直接询问这 $n$ 列了。

直接枚举大小关系是 $O(m!)$ 的，跑不了一点。再观察一下，假设现在要求第 $x$ 大最后在数列中出现，那么我们并不关心比 $x$ 大或小的那些数的大小关系。所以现在钦定 $\ge x$ 的数为 $1$，$< x$ 的数为 $0$，那么我们只需要求最后数列中 $1$ 出现的方案数，再差分一下就可以了。

于是我们枚举这 $m$ 个数的 $0/1$ 关系，然后把表达式树建出来，然后上面 dp 一下，就可以了。复杂度 $O(|E|2^m+nm^2)$。

```
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+10,M=(1<<10)+5,mod=1e9+7,inf=2e9,K=15;
struct node{
  char c;
  int f;
  vector<int>G;
}d[N];
int dp[M][N][2];
char c[N];
int A[K][N];
int n,m,len,ans;
int st[N],top;
void dfs(int u,int s){
  if(!d[u].G.size()){
    dp[s][u][(s>>d[u].f)&1]=1;
    return;
  }
  for(auto v:d[u].G){
    dfs(v,s);
    if(d[v].c=='('){dp[s][u][0]=dp[s][v][0],dp[s][u][1]=dp[s][v][1];continue;}
    int p[2];
    p[0]=dp[s][u][0],p[1]=dp[s][u][1];
    dp[s][u][0]=dp[s][u][1]=0;
    if(d[v].c!='>'){
      for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
          dp[s][u][min(i,j)]=(dp[s][u][min(i,j)]+1ll*p[i]*dp[s][v][j]%mod)%mod;
    }
    if(d[v].c!='<'){
      for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
          dp[s][u][max(i,j)]=(dp[s][u][max(i,j)]+1ll*p[i]*dp[s][v][j]%mod)%mod;
    }
  }
}
int calc(int x,int v){
  int s=0;
  for(int i=0;i<m;i++)s|=((A[i][x]>=v)<<i);
  return dp[s][0][1];
}
signed main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>m;
  for(int i=0;i<m;i++)
    for(int j=1;j<=n;j++)
      cin>>A[i][j];
  cin>>(c+1);len=strlen(c+1);c[0]='(';
  for(int i=1;i<=len;i++){
    if(c[i]=='?'||c[i]=='<'||c[i]=='>')continue;
    if(c[i]=='(')d[st[top]].G.push_back(i),st[++top]=i,d[i].c=c[i-1];
    else if(c[i]==')')top--;
    else d[i].c=c[i-1],d[i].f=c[i]-'0',d[st[top]].G.push_back(i);
  }
  for(int i=0;i<(1<<m);i++)dfs(0,i);
  for(int i=1;i<=n;i++){
    int p[K],val[K];
    for(int j=0;j<m;j++)p[j]=A[j][i];
    sort(p,p+m);
    int cnt=unique(p,p+m)-p;
    p[cnt++]=inf;
    for(int j=0;j<cnt;j++)val[j]=calc(i,p[j]);
    for(int j=0;j<cnt-1;j++)ans=(ans+1ll*(val[j]-val[j+1]+mod)*p[j]%mod)%mod;
  }
  cout<<ans;
  return 0;
}
```
